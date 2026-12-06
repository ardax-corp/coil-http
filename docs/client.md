# Client API

## Client

```coil
use http::client::Client;

let c = Client::new();
c.get("http://example.com/")?;
c.post("http://example.com/", body_bytes)?;
c.no_pool();  // Connection: close, no reuse
c.close();    // drain the pool (close idle sockets)
```

`Client::new()` enables connection pooling with `Connection: keep-alive`. Responses are framed by `Content-Length` or chunked transfer encoding so the connection can be reused. Call `no_pool()` for one-shot requests (matches legacy `Connection: close` behavior).

`h2_get`, `h2_post`, and `h2_send` speak HTTP/2 on a session stored on this `Client`. Cleartext (`http://`) sends the connection preface (prior knowledge). `https://` offers ALPN `h2,http/1.1` and uses HTTP/2 only when the selected protocol is `h2`; any other selection, including empty, completes the same request as HTTP/1.1 on that connection. Repeated HTTP/2 calls to the same origin reuse that connection and open new stream ids. They do not use the HTTP/1.1 pool. `close()` drains the HTTP/1.1 pool and the HTTP/2 session. Response header fields are available from `header_get`. Trailing header fields from an HTTP/2 response are available from `trailer_get`.

`fn drop()` on `Client` (and on `HttpConn` / `ConnPool` / `Server`) runs at GC time, not at last use. Prefer `c.close()` / `close_conn` for deterministic shutdown; drop is a backstop if a client or pool becomes unreachable.

## Proxies, redirects, CAs and timeouts

```coil
c.proxy_from_env();          // HTTPS_PROXY / HTTP_PROXY / ALL_PROXY + NO_PROXY (needs --allow-env)
c.proxy("http://user:secret@proxy.example:3128")?;
c.ca_file("/etc/ssl/company-ca.pem");   // extra trusted roots, on top of the bundled ones
c.follow_redirects(10);      // default 0: a 3xx is returned as it is
c.connect_timeout(10000);    // TCP connect and TLS handshake, in ms
```

A proxy is used as a `CONNECT host:port` tunnel for both `http` and `https`, so TLS runs end to end through it. `NO_PROXY` entries are hosts, `.domain` or `domain` suffixes (subdomains included) or `*`. A refused tunnel fails with `HttpError::Proxy(status)` (407: credentials, 403: policy). Proxy credentials in the URL (`%`-escaped) are sent as `Proxy-Authorization: Basic`. `ca_file` takes a PEM file, such as the one `SSL_CERT_FILE` names behind a TLS-inspecting proxy.

Redirects: 301, 302, 303, 307 and 308 with a `Location`. A 303, or a 301 / 302 answering a POST, is fetched again as GET without a body; the others keep the method and body. `Authorization` and `Cookie` are dropped when the redirect leaves the origin. More than `n` hops, or `https` to `http`, fails with `HttpError::Redirect`.

## Streaming a response body

`open` sends a request and returns a `BodyStream` as soon as the header fields are in; `read(buf)` fills the front of `buf` with the next piece of the body (decoded from chunked encoding) and returns its length, 0 at the end. The connection belongs to the stream (never pooled): call `close`. It follows redirects like `send`.

```coil
use http::request::Request;
use http::stream::zeroed;

let req = Request::new();
req.method("GET");
req.url("https://example.com/big.tar.gz");
req.header("Range", "bytes=1048576-");   // a byte range: status 206
let body = c.open(req)?;
let total = body.content_length();         // -1 when chunked or unknown
let buf = zeroed(65536);
let n = body.read(buf)?;
while n > 0 {
    // buf[0..n] is the next piece: write it, hash it, count it
    n = body.read(buf)?;
}
body.close();
```

`body.status`, `body.header("name")` (any case) and `body.url` (after redirects) describe the response. A read waits for the socket and lets other tasks run, so several `open` streams in tasks download in parallel; wrap a read in `task::timeout` for a deadline.

## Request builder

```coil
use http::request::Request;

let req = Request::new();
req.method("PUT");
req.url("http://example.com/x");
req.header("X-Trace", "abc");
req.body(body);
c.send(req)?;
```

## Response

```coil
use http::response::{Response, parse_response, header_get};

let r = Response::ok();
r.status(201);
r.header("Content-Type", "text/plain");
r.body(to_bytes("hi"));
```

Parsed responses expose `status`, `body`, and `header_get(r, "Name")`.

## Errors

`HttpError` (derives `Show` and `Eq`):

| Variant | When |
|---|---|
| `BadUrl` | the URL (or method) does not parse or holds CR/LF |
| `InvalidHeader` | a request header name/value holds CR/LF, or a header line has no `:` |
| `UnsupportedScheme` | scheme is not `http`, `https`, `ws`, `wss` |
| `NotSupported` | HTTP/3 |
| `Protocol` | the peer broke HTTP/1.1, HTTP/2 or WebSocket framing |
| `Io(IoError)` | the socket failed; the `io` error is kept |
| `Tls(TlsError)` | the TLS layer failed (`Certificate`, `Handshake`, or `Io(IoError)`) |
| `Proxy(int)` | the proxy refused the CONNECT tunnel with this status |
| `Redirect` | too many redirects, or one from `https` to `http` |

```coil
use http::client::Client;
use http::url::HttpError;
use io::IoError;
use tls::error::TlsError;

fn status_or_zero(Client client, string url) -> int {
    return match client.get(url) {
        Result::Ok(r) => r.status,
        Result::Err(HttpError::Tls(TlsError::Certificate)) => 0,
        Result::Err(HttpError::Io(IoError::TimedOut)) => 0,
        Result::Err(e) => panic e.show(),
    };
}
```

WebSocket URLs (`ws://`, `wss://`) use `http::ws::ws_connect`, not `Client::get`. See [ws.md](ws.md).

HTTPS uses verified TLS (`webpki` roots via [coil-tls](https://github.com/ardax-corp/coil-tls)), and `Client` always verifies. For a local dev certificate, `h2_connect_tls(url, verify, ca_pem)` (`http::h2_session`) and `ws_connect_tls` take `verify: false` or a CA PEM; on your own stream, call `tls::client::enable` with a `ClientOpts`.
