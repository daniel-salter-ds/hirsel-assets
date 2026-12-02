# hirsel.ai/assets

Static HTTP assets served from a directory, with fingerprinted names, gzip
siblings, validators and byte ranges. The package is `hirsel.ai/assets@1`: pure
Hirsel, `authority: []`, and it depends on `std@1` only.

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
fails the build. For text, JavaScript, JSON, SVG and WebAssembly, place a gzip
file beside its original at build time (`gzip -nk style.css` produces
`style.css.gz`). That sibling serves as the gzip representation of the original
URL, which keeps compression off the request path and permits byte ranges over
the encoded representation.

## Serving

`respond` matches whole decoded segments and looks up the suffix relative to
`web`. A request outside the mount gets the same empty 404 as an unknown asset.
`std.http` rejects raw and percent-encoded dot segments before the handler runs.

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
hashed version is not seen. A gzip sibling is its own file, so after editing
`style.css` regenerate `style.css.gz`, or a client that accepts gzip keeps
getting the old sibling.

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
of the identity SHA-256 and uses `public, max-age=31536000, immutable`.
`Accept-Encoding` selects a representation. Each carries its own strong ETag and
`Vary: Accept-Encoding`. A matching `If-None-Match` gives 304.

GET accepts a single inclusive, open-ended, or suffix byte range. A 206 includes
the media type and `Content-Range` for the selected representation. An
unsatisfiable range gives 416 with `Content-Range: bytes */length`. A positive
suffix on an empty file gives an empty 200. Multiple ranges or a mismatched
`If-Range` give the full 200 response. HEAD reports the full representation
length and omits the body.

## Laws

`laws.hirsel` serves a scratch directory over loopback HTTP and checks byte
ranges against RFC 9110 §14, strong validators and `If-None-Match`, and the
build-time memory budget with a non-root mount. Edits before a request must
serve the current file under its SHA-256 ETag within a 4096-byte handler
budget. The old fingerprint must return 404. When the client grows or
rewrites a file after reading the head, any complete body must match the
version that head describes.

## License

MIT. See [LICENSE](LICENSE).
