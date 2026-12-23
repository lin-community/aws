# aws

纯 Lin 实现的 AWS 核心 SDK，提供 Signature Version 4（SigV4）签名器以及 SQS、DynamoDB、SES 客户端。

- 100% 纯 Lin（零 `std.ffi`、零 `@Extern`、零 `@Link`、零 `unsafe`）。
- 纯 Sans-IO 签名器与编解码层可在所有目标平台（含 `wasm32` / `js`）编译运行。
- 网络客户端（`SqsClient`、`DynamoClient`、`SesClient`）通过 `@file:When(BuildTarget.HAS_NET && BuildTarget.HAS_THREADS)` 隔离，底层复用 `grove.http`。
- 适配 [Lin](https://github.com/linlang-dev/lin) `>= 0.20.0`（基于 `0.20.2` 实测验证）。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/aws" = ">=0.1.0"
```

## 快速上手

### 纯 Sans-IO SigV4 签名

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

### SQS / DynamoDB / SES 客户端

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
	subject: "部署通知"
	textBody: "全部检查通过。"
})
```

## 公开 API 概览

- 错误类型：`AwsErrorKind { InvalidConfig; Auth; Http; Service; Parse; LimitExceeded }`、`AwsError { kind; code; message; statusCode }`
- 配置与数据结构：`AwsConfig`、`SigV4Request`、`SqsMessage`、`SqsSendResult`、`DynamoQueryResult`、`SesEmail`、`ParsedEndpoint`
- 纯 Sans-IO 签名与校验：`SignRequestV4`、`DeriveSigningKey`、`CanonicalizePath`、`CanonicalizeQuery`、`TrimAllHeaderValue`、`UriEncode`、`FormatAmzDate`、`Sha256HexString`、`Sha256HexBytes`、`ValidateConfig`、`ParseEndpointOverride`
- 纯编解码：`EncodeSqsSendMessageBody`、`EncodeSqsReceiveMessagesBody`、`EncodeSqsDeleteMessageBody`、`ParseSqsSendResponse`、`ParseSqsReceiveResponse`、`ParseAwsXmlError`、`BuildDynamoPutItemJson`、`BuildDynamoGetItemJson`、`BuildDynamoDeleteItemJson`、`BuildDynamoQueryJson`、`ParseDynamoGetItemResponse`、`ParseDynamoQueryResponse`、`ParseDynamoError`、`BuildSesSendEmailBody`、`ParseSesSendEmailResponse`
- 客户端：`SqsClient`（`New`、`SendMessage`、`ReceiveMessages`、`DeleteMessage`、`Close`）、`DynamoClient`（`New`、`PutItem`、`GetItem`、`DeleteItem`、`Query`、`Close`）、`SesClient`（`New`、`SendEmail`、`Close`）

## 安全设计

- 严拒空凭据，以及 `region`、`host`、`service`、`path`、`query`、`amzDate`、凭据与请求头中的 CRLF/NUL/ASCII 控制字符。
- 错误消息与日志严禁包含 `secretAccessKey` 或 `sessionToken`；SigV4 派生密钥在使用后立即通过 `crypto.Zeroize` 清零。
- `endpointOverride` 严格限定为合法 `http://` 或 `https://` 地址，禁止 userinfo（`@`）、查询串、片段、控制字符及越界端口。
- 在 HTTP 传输层与 XML/JSON 解析层双重强制 `maxResponseBytes` 上限；通过 `lin-community/xml` 默认禁用 DTD/XXE 实体展开。
- 默认禁用重定向（`followRedirects: false`）与非幂等 POST 重试（`maxRetries: 0`），避免凭据外泄与重复副作用。

## 性能基线（Performance Baselines）

在 Lin `0.20.2`（`aarch64-macos`）下通过 `lin bench . --samples 5 --time 200ms` 实测：

| 基准项 | 中位数 | 均值 | 字节/次 | 分配次数/次 |
| --- | ---: | ---: | ---: | ---: |
| `BenchSignRequestV4` | 281.2 us | 290.6 us | 6.7 KB | 113 |
| `BenchSqsEncodeSendBody` | 50.0 us | 59.4 us | 2.1 KB | 41 |
| `BenchDynamoBuildGetItem` | 31.2 us | 31.6 us | 3.6 KB | 27 |
| `BenchSesBuildSendEmail` | 86.3 us | 93.8 us | 4.9 KB | 76 |

## 已知限制（Known Limitations）

- 当前覆盖核心 SQS Query（`SendMessage`、`ReceiveMessages`、`DeleteMessage`）、DynamoDB JSON（`PutItem`、`GetItem`、`DeleteItem`、`Query`）及 SES v1 Query（`SendEmail`）；批处理接口、STS `AssumeRole` 与自动凭据链发现（`~/.aws/credentials`、IMDS）暂未内置。
- `SignRequestV4` 每次调用即时派生签名密钥，未内置进程级密钥缓存；高频签名场景可直接复用 `DeriveSigningKey`。
- HTTPS 传输依赖 `grove.http` 内置的纯 Lin TLS 1.3 协议栈（`lin-community/tls`）。
- 全部自动化测试仅连接本地环回 Mock HTTP 服务，零公网依赖。

## 本地验证

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
