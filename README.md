# hirsel.ai/assets

`hirsel.ai/assets@1` serves static HTTP assets and SPA shells, and can build
responses for a site on a WebSocket listener. It depends only on `std@1` and
requests no ambient authority.

```hirsel
fn asset(req: std.http.Request, scratch: Region, mut out: std.http.Responder,
    files: assets.Manifest) -> Result[std.http.Outcome, std.http.HandlerError] waits {
    Ok(Reply(assets.respond(req, files)?))
}

// At startup:
let files = assets.from_dir(web, list.new())? // mount at /
std.router.add(mut routes, "GET", "/{path...}", std.router.raw(asset))?
// Pass `files` as the router state to std.http.serve.
```

## Building a manifest

`assets.from_dir(web, take mount)` takes a `Dir` rooted at the public files and
a `List[String]` of decoded URL path segments. For `/vm/assets/r1/`, pass the
three segments `vm`, `assets` and `r1`. A file named `x` directly in `web` then
serves at `/vm/assets/r1/x`. Pass `list.new()` to mount at `/`.

The builder walks subdirectories and assigns a media type by file extension,
ignoring ASCII case. Unknown extensions use `application/octet-stream`. A read
failure, symbolic link, or collision between an original and fingerprinted URL
fails the build. For text, JavaScript, JSON, SVG and WebAssembly, place optional
`.gz` and `.br` siblings beside the original at build time. The server negotiates
gzip, Brotli and identity on the original URL and serves byte ranges over the
selected representation.

### Bundler output

Bundlers such as Vite and webpack already put a content hash in their output
names, for example `_assets/runs-page-629J6j1S.js`. Since 1.2.0,
`assets.from_dir_with(web, take mount, take options)` lets the caller declare
such directories:

```hirsel
let mut options = assets.dir_options()
options.immutable_prefixes = [["_assets"]]
let files = assets.from_dir_with(web, list.new(), take options)?
```

Each prefix is a list of decoded segments relative to `web`, not to the URL, so
the mount is not repeated. A prefix matches whole segments: `_assets` covers
`_assets/x.js` and `_assets/deep/x.js` but not `_assetsfoo/x.js`. An empty
prefix covers every file, including `index.html`, so do not pass one for a
directory that holds HTML. `from_dir(web, mount)` is `from_dir_with` with
`dir_options()`, which declares no prefixes.

## Serving

`respond` matches whole decoded segments and looks up the suffix relative to
`web`. An exact path wins. Since 1.1.0, the mount root (with or without a final
slash) tries `index.html` then `200.html`. An unmatched extensionless route
tries `200.html` then `index.html`. The chosen shell uses `no-cache` and its
ordinary MIME type, ETag, and ranges. Paths outside the mount, unknown filenames
with extensions, and unknown dotfiles receive an empty 404. `std.http` rejects
raw and percent-encoded dot segments before the handler runs. A handler composing
other routes with `respond` can inspect the status with `std.http.response_status`.

The builder hashes each file in 8 KiB chunks and stores only paths, lengths,
modification times and validators. A version of a file is its size and its
modification time.

For each request, `respond` compares the selected file with the hashed version.
If its size or modification time changed, `respond` hashes the file again and
answers with the file's current bytes, length and ETag under its original name,
while the fingerprinted name of the old version gets 404. The hash reads the
file in 1 KiB blocks, so it fits a 4096-byte `handler_bytes` for a file of any
size. The manifest is not updated: a changed file is hashed on every request
for it. A name that no longer holds a regular file gets 404. Any other read
failure fails the handler, which `std.http` logs with the route and answers
with 500.

This check is the whole mechanism, so `hirsel dev` and other long-running
servers need no file watcher. Two limits follow from what a version is. An edit
that keeps the size and lands in the same file system timestamp tick as the
hashed version is not seen. Regenerate compressed siblings after editing the
original. Each sibling has its own validator and file version.

The connection opens the file under the manifest's read-only grant and sends its
byte span through its existing output buffer. `std.http` compares the open file
with the version the head describes:

- Before the head is sent. If the file changed between `respond` and the send,
  the response is a 500 and no part of the stale head is sent. The next request
  hashes the new version.
- Before the last block of the body is sent. A sent head cannot be taken back,
  so if the file changed during the send, the connection ends short of the
  declared `Content-Length`. HTTP/1.1 makes that an incomplete message (RFC 9112
  §8), which clients reject instead of using.

So a complete 200 or 206 always carries the bytes its length and ETag describe.
For a release, keep the directory unchanged and build a manifest for a fresh
directory. Whole and ranged embedded responses borrow the same shared bytes
through `std.http.response_slice` without copying the payload.

## Caching and ranges

The original path uses `no-cache`. The alias includes the first eight hex digits
of the identity SHA-256 and uses `public, max-age=31536000, immutable`. The
original path of a file under a declared immutable prefix also uses
`public, max-age=31536000, immutable`, with the same ETags, 304s, codings and
ranges as any other file. SPA shells chosen by fallback always use `no-cache`.

A declared name promises the bytes hashed at startup. While the original and
each of its `.gz` and `.br` siblings keep the hashed version, every
representation is immutable. Once any of them changes, every representation of
that name uses `no-cache`. The original name serves the file's current bytes
under their own ETag, as for any other file. The fingerprinted alias keeps its
own rule and gets 404 for a changed representation. A response is never
immutable for bytes the name did not promise. Caches that already hold the old
bytes keep them for a year, so give new content a new name, as bundlers do.

`Accept-Encoding` selects a representation. Each carries its own strong ETag and
`Vary: Accept-Encoding`. A matching `If-None-Match` gives 304. Asset
representations include `X-Content-Type-Options: nosniff`.

GET accepts a single inclusive, open-ended, or suffix byte range. A 206 includes
the media type and `Content-Range` for the selected representation. An
unsatisfiable range gives 416 with `Content-Range: bytes */length`. A positive
suffix on an empty file gives an empty 200. Multiple ranges or a mismatched
`If-Range` give the full 200 response. HEAD reports the full representation
length and omits the body.

## Live sites on a WebSocket listener

Construct a `Site` with a `Dir` for the stable parent, a relative `path` to the
public directory, a `find` callback, and `sdk` set to enable the SDK mount.
The callback accepts raw path bytes, with the query and fragment removed, and
returns a `SiteAsset(name, content_type)` for a file relative to the public
directory. Use an empty path or `.` for the parent itself. A final slash on the
directory is optional. Files resolve against the parent on each request, so
replacing the public directory takes effect on the next request.

Before an upgrade, route ordinary site requests to
`respond_site(method, target, site, report)`. The optional stderr grant receives
diagnostics for selection or file lookup errors. Only GET and HEAD select files.
Site replies carry `Cache-Control: no-store` and
`X-Content-Type-Options: nosniff`. For a fixed body such as a readiness reply,
`static_response(ready, content_type, take body)` builds a 200 or 503 with the
same headers. A caller can pass either response to
`std.http.write_stream_response`, with body suppression enabled for HEAD. The
connection handles framing and streams file spans through its own buffer.

With `sdk: true`, a path the callback leaves unclaimed can select a file under
`/sdk/<package>/`. The file must be a JavaScript or WebAssembly module, or named
`manifest.json` or `modules.json`, and it must be listed in that package's
`modules.json`. The inventory may be at most 64 KiB. An oversized or malformed
inventory produces 500. Unlisted and invalid paths produce 404.

## Laws

`laws.hirsel` serves a scratch directory over loopback HTTP and checks byte
ranges against RFC 9110 §14, strong validators and `If-None-Match`, and the
build-time memory budget with a non-root mount. Edits before a request must
serve the current file under its SHA-256 ETag within a 4096-byte handler
budget. The old fingerprint must return 404. The immutable prefix laws check
the declared cache directive under a mount for GET, HEAD, a range, the gzip
sibling and a 304, whole-segment matching, and that an edit to a declared file
or its original makes every representation revalidate. When the client grows or
rewrites a file after reading the head, any complete body must match the
version that head describes. The SPA law checks both shell orders, mount
boundaries, status inspection, and conditional requests. The site laws exercise
the pre-upgrade HTTP writer over loopback, including HEAD, directory replacement,
and SDK inventory enforcement.

## License

MIT. See [LICENSE](LICENSE).
