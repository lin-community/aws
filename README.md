# aws

Pure-Lin AWS core SDK with Signature Version 4 (SigV4) signing and SQS, DynamoDB, and SES clients.

- 100% pure Lin (zero `std.ffi`, zero `@Extern`, zero `@Link`, zero `unsafe`).
- Sans-IO signing and codecs work on every build target (including `wasm32` / `js`).
- HTTP clients (`SqsClient`, `DynamoClient`, `SesClient`) sit behind `@file:When(BuildTarget.HAS_NET && BuildTarget.HAS_THREADS)` on top of `grove.http`.
- Built for [Lin](https://github.com/linlang-dev/lin) `>= 0.20.0` (verified on `0.20.2`).

## Installation

Add `lin-community/aws` to `lin.toml`:

```toml
[dependencies]
"lin-community/aws" = ">=0.1.0"
```

## Quick Start

### Pure Sans-IO SigV4 Signing

```lin
import aws

let cfg = aws.AwsConfig{
	region: "us-east-1"
	accessKeyId: "AKIDEXAMPLE"
	secretAccessKey: "wJalrXUtnFEMI/K7MDENG+bPxRfiCYEXAMPLEKEY"
}
let hdrs: Map[String, String] = [:]
hdrs.Set("Content-Type", "application/x-www-form-urlencoded; charset=utf-8")
hdrs.Set("Host", "iam.amazonaws.com")
hdrs.Set("X-Amz-Date", "20150830T123600Z")

let body = "Action=ListUsers&Version=2010-05-08"
let signed = try aws.SignRequestV4(cfg, aws.SigV4Request{
	method: "POST"
	service: "iam"
	region: "us-east-1"
	host: "iam.amazonaws.com"
	path: "/"
	query: ""
	headers: hdrs
	bodyHashHex: aws.Sha256HexString(body)
	amzDate: "20150830T123600Z"
})
let authHeader = signed.GetOr("Authorization", "")
```

### SQS, DynamoDB, and SES Clients

```lin
import aws

let cfg = aws.AwsConfig{
	region: "us-east-1"
	accessKeyId: "AKIDEXAMPLE"
	secretAccessKey: "SECRETKEY"
	endpointOverride: "http://127.0.0.1:4566"
}

let sqs = try aws.SqsClient.New(cfg)
defer {
	sqs.Close()
}
let sent = try sqs.SendMessage("http://127.0.0.1:4566/123/demo", "hello", 0)
let msgs = try sqs.ReceiveMessages("http://127.0.0.1:4566/123/demo", 5, 0)
if msgs.Len() > 0 {
	try sqs.DeleteMessage("http://127.0.0.1:4566/123/demo", msgs[0].receiptHandle)
}

let ddb = try aws.DynamoClient.New(cfg)
defer {
	ddb.Close()
}
try ddb.PutItem("Users", "{\"pk\":{\"S\":\"u1\"},\"name\":{\"S\":\"Lin\"}}")
let item = try ddb.GetItem("Users", "{\"pk\":{\"S\":\"u1\"}}", true)
let page = try ddb.Query("Users", "pk = :pk", "{\":pk\":{\"S\":\"u1\"}}", 10)
try ddb.DeleteItem("Users", "{\"pk\":{\"S\":\"u1\"}}")

let ses = try aws.SesClient.New(cfg)
defer {
	ses.Close()
}
let msgId = try ses.SendEmail(aws.SesEmail{
	source: "noreply@example.com"
	toAddresses: ["dev@example.com"]
	subject: "Deploy Notice"
	textBody: "All checks green."
})
```

## Public API Overview

- Errors: `AwsErrorKind { InvalidConfig; Auth; Http; Service; Parse; LimitExceeded }`, `AwsError { kind; code; message; statusCode }`
- Config & Types: `AwsConfig`, `SigV4Request`, `SqsMessage`, `SqsSendResult`, `DynamoQueryResult`, `SesEmail`, `ParsedEndpoint`
- Pure Sans-IO helpers: `SignRequestV4`, `DeriveSigningKey`, `CanonicalizePath`, `CanonicalizeQuery`, `TrimAllHeaderValue`, `UriEncode`, `FormatAmzDate`, `Sha256HexString`, `Sha256HexBytes`, `ValidateConfig`, `ParseEndpointOverride`
- Pure codecs: `EncodeSqsSendMessageBody`, `EncodeSqsReceiveMessagesBody`, `EncodeSqsDeleteMessageBody`, `ParseSqsSendResponse`, `ParseSqsReceiveResponse`, `ParseAwsXmlError`, `BuildDynamoPutItemJson`, `BuildDynamoGetItemJson`, `BuildDynamoDeleteItemJson`, `BuildDynamoQueryJson`, `ParseDynamoGetItemResponse`, `ParseDynamoQueryResponse`, `ParseDynamoError`, `BuildSesSendEmailBody`, `ParseSesSendEmailResponse`
- Clients: `SqsClient` (`New`, `SendMessage`, `ReceiveMessages`, `DeleteMessage`, `Close`), `DynamoClient` (`New`, `PutItem`, `GetItem`, `DeleteItem`, `Query`, `Close`), `SesClient` (`New`, `SendEmail`, `Close`)

## Security Design

- Rejects empty credentials, CRLF/NUL/ASCII control bytes in `region`, `host`, `service`, `path`, `query`, `amzDate`, credentials, and header names/values.
- Never includes `secretAccessKey` or `sessionToken` in error messages or logs; intermediate SigV4 derived keys are zeroized via `crypto.Zeroize`.
- Restricts `endpointOverride` to valid `http://` or `https://` URLs with no userinfo (`@`), query string, fragment, control bytes, or out-of-range port.
- Enforces `maxResponseBytes` in both `grove.http` and XML/JSON response parsers; disables XML DTD/XXE expansion via `lin-community/xml`.
- Disables HTTP redirects (`followRedirects: false`) and automatic POST retries (`maxRetries: 0`) to prevent credential leakage and duplicate side effects.

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on Lin `0.20.2` (`aarch64-macos`):

| Benchmark | Median | Mean | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchSignRequestV4` | 281.2 us | 290.6 us | 6.7 KB | 113 |
| `BenchSqsEncodeSendBody` | 50.0 us | 59.4 us | 2.1 KB | 41 |
| `BenchDynamoBuildGetItem` | 31.2 us | 31.6 us | 3.6 KB | 27 |
| `BenchSesBuildSendEmail` | 86.3 us | 93.8 us | 4.9 KB | 76 |

## Known Limitations

- Covers core SQS Query (`SendMessage`, `ReceiveMessages`, `DeleteMessage`), DynamoDB JSON (`PutItem`, `GetItem`, `DeleteItem`, `Query`), and SES v1 Query (`SendEmail`); batch APIs, STS AssumeRole, and automatic credential chain discovery (`~/.aws/credentials`, IMDS) are not yet included.
- `SignRequestV4` derives the signing key per request without an in-memory key cache; callers performing high-rate signing can reuse pure `DeriveSigningKey` directly.
- HTTPS connections rely on `grove.http`'s pure-Lin TLS 1.3 implementation (`lin-community/tls`).
- Automated tests run entirely against local loopback mock HTTP servers with zero public internet dependency.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
