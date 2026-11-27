# Error Pages for TOS

Error Pages serves error response bodies in HTML, JSON, XML, and plain text for use with reverse proxies.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine. Open the TOS desktop shortcut or visit `http://NAS_IP:19165/404.html` to see the bundled Ghost theme.
2. To replace an upstream error body, direct the reverse proxy to `http://NAS_IP:19165/{status}.html` and configure the proxy to preserve the upstream HTTP status. As a response-body backend, Error Pages returns HTTP 200 by default. For a standalone backend that should send the rendered status directly, set `SEND_SAME_HTTP_CODE=true`.
3. Use `/503.json` for a structured response and `/healthz` to check service health. The package has no application data volume.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从桌面启动，或访问 `http://NAS_IP:19165/404.html` 预览。

用作反向代理的错误页后端时，可按状态码请求 `http://NAS_IP:19165/{status}.html`。应用默认返回 HTTP 200 和对应的错误正文，由反向代理向客户端保留原始状态码。需要让应用直接返回对应状态码时，设置 `SEND_SAME_HTTP_CODE=true`。

通过 `/503.json` 获取结构化错误响应，或通过 `/healthz` 检查服务健康。应用无需数据卷。

[Reverse proxy setup / 反向代理配置](https://github.com/tarampampam/error-pages/tree/v4.2.8/docs/guides) · [Upstream license / 上游许可证](https://github.com/tarampampam/error-pages/blob/v4.2.8/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
