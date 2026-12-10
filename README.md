# AWS Signature Version 4

`hirsel.ai/aws_sigv4` signs requests with caller-supplied keys, headers and
timestamps. It requires no ambient authority. Pass caller-owned functions
for `secret.derive_hmac_sha256`, `secret.share` and `secret.hmac_sha256` in
`KeyOps` to keep key custody in the caller's package. Add the signer with `hirsel add github:hirsel-lang/aws_sigv4`.

`aws_sigv4` signs Signature Version 4 requests, either with an
Authorization header or as a query-string presigned URL. Open one
sendable `Signer` per sealed access key, region and service. The root Secret
requires the `kdf` use. The key chain derives a `mac`-only signing key for
the UTC day. Opening during the first 15 minutes of a day also prepares the
previous day's key.

Call `refresh` with the current UTC time in Unix milliseconds to derive
the new day's key and release expired keys. Send each lane a fresh
`share_keys(signer)` snapshot after a change. The snapshot can sign
requests and carries no derivation authority.

Use `write_date` to format the timestamp for `x-amz-date`. Call
`authorize` with the same timestamp and the unadjusted wall clock reading.
Pass the AWS-encoded URI and query. Supply the headers to sign in
lowercase-name order with repeated fields combined. Include
`host` and `x-amz-date`. A temporary credential's session token is public
and must be included as `x-amz-security-token`.

The `Tls` and `Plaintext` payload modes use `UNSIGNED-PAYLOAD`. For S3,
send that value in `x-amz-content-sha256`. `Plaintext` also requires a
signed CRC32C or CRC64NVME checksum header. The `Sha256` mode signs a
supplied SHA-256 payload digest.

`authorize` writes the header value to a caller-provided buffer and uses
caller-provided scratch space for canonicalization. It returns `NoSpace`
if either buffer has insufficient capacity. `sign` accepts an already
prepared string to sign. Both operations reject a timestamp with no eligible
cached key. Sorted query pairs require no additional allocation.

`canonical_request` writes the bytes used by both signing modes and by
`verify`. Query pairs sort by encoded name and value. Header names are
lowercased, and horizontal whitespace in field values is trimmed and collapsed.

For header authentication, derive a key with `scope_signing_key` for the
expected date, region and service. Pass that key, the expected credential
scope, the request target, headers and body to `verify`, with the caller's
`secret.verify_hmac_sha256` function. Check freshness and service policy
for unsigned payloads at the call site.

`share_signer` gives another lane a signer with the same root, scope and
keys.

Access key IDs may contain ASCII letters, digits, underscores and hyphens.

## Presigned URLs

```hirsel
pub type UrlMethod: send = Get | Put
pub type Presign: send { method: UrlMethod, origin: String, uri: String, query: String,
    expires: u64, token: String, headers: List[std.http_client.Header] }
pub fn presign(keys: SigningKeys, mut out: Bytes, mut scratch: Bytes, timestamp_ms: u64,
    access_key: String, p: Presign) -> Result[(), Error]
```

`presign` lets a key holder hand a client a short-lived URL for one `GET`
or `PUT` of an object on any S3-compatible store. The client needs no keys.
It uses the explicit UTC timestamp to select the daily key and build the signing date.
Open the key cache with that same timestamp. It
writes the full URL into `out`:
`origin`, `uri`, `?`, then `X-Amz-Algorithm`, `X-Amz-Credential`,
`X-Amz-Date`, `X-Amz-Expires`, `X-Amz-Security-Token` when `token` is
non-empty, `X-Amz-SignedHeaders`, the caller's `query`, and finally
`X-Amz-Signature`. The payload hash is `UNSIGNED-PAYLOAD`. To bind the
upload to a checksum, sign the corresponding S3 checksum header.

- `origin` is `https://` or `http://` followed by the authority the client
  sends as `Host`, including a non-default port.
- `uri` is the encoded path, as for `authorize`.
- `query` holds extra parameters, such as `partNumber=1&uploadId=...` for
  one part of a multipart upload. They must already be sorted and encoded,
  and each name must start with a lowercase ASCII letter, so they sort after
  the `X-Amz-*` parameters. Pass `""` for none.
- `token` is a temporary credential's session token, or `""`. `presign`
  encodes it.
- `headers` contains additional public headers in lowercase and strict name order.
  Send their values with the request. The signer trims and collapses ASCII
  spaces and tabs, and adds `host` from `origin`. Omit `host` from the list.
- `expires` is the lifetime in seconds from `timestamp_ms`, in
  `1..=604800` (7 days). Any other value returns `InvalidExpiry` and is
  never clamped.

`presign` returns `KeyUnavailable` when no cached key covers
`timestamp_ms` and `InvalidRequest` for a bad access key, origin, path or
query. It returns `NoSpace` if `scratch` or `out` lacks capacity, and
allocates nothing. The URL can outlive the day's signing key: the store
checks it against `X-Amz-Date` and `X-Amz-Expires`.

```hirsel
fn download_url(keys: aws_sigv4.SigningKeys, now: u64, access_key: String) -> Result[Bytes,
    aws_sigv4.Error] {
    let p = aws_sigv4.Presign(method: Get, origin: "https://bucket.store.example",
        uri: "/reports/2026.csv", query: "", expires: 900, token: "", headers: [])
    let mut scratch: Bytes = list.with_capacity(512)
    let mut url: Bytes = list.with_capacity(1024)
    aws_sigv4.presign(keys, mut url, mut scratch, now, access_key, p)?
    // https://bucket.store.example/reports/2026.csv?X-Amz-Algorithm=AWS4-HMAC-SHA256
    // &X-Amz-Credential=...&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Signature=...
    Ok(url)
}
```
