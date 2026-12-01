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
modification times and validators. For each request, `respond` compares the
selected file's size and modification time with the hashed version. If either
changed, it hashes the file again and serves the new version under its original
name, while the fingerprinted name of the old version gets 404. The re-hash runs
in the handler, so keep `handler_bytes` above 8 KiB (the `std.http` default is
256 KiB).

The connection opens the file under the manifest's read-only grant and sends its
byte span through its existing output buffer. If the file changes between
`respond` and the send, the response is a 500 before any header is sent, so
every response's length and ETag describe the bytes it carries. A file rewritten
in place while its body is being sent ends the connection early. For a release,
keep the directory unchanged and build a manifest for a fresh directory.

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
ranges against RFC 9110 §14, in-place edits (new version under the original
name, 404 for the old fingerprint), strong validators and `If-None-Match`, and
the build-time memory budget with a non-root mount.

## License

MIT. See [LICENSE](LICENSE).
