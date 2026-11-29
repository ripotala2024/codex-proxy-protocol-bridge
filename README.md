# Codex Proxy Protocol Bridge

独立的 Codex Proxy Middleware 插件，用于在 `codex-proxy-rs` v3.56.0 及后续版本中恢复跨原生协议的请求转换能力。

插件通过官方 `gateway-plugin-sdk` 的 HTTP Middleware 边界接入宿主，不修改宿主的路由、租约、认证、重试、计费和上游执行职责。协议转换核心从 v3.55 的 `gateway-protocol` 转换模块提取到本项目的 `backend/bridge-core`，插件负责 HTTP 入口、宿主回调和流事件编排。

## 支持范围

- `POST /v1/messages` → GenAI 上游 → Messages 响应
- `POST /v1/responses` → GenAI 上游 → Responses 响应
- JSON 和 SSE 返回形态
- 文本内容、思考载荷、usage、Messages 工具调用和 Responses function call
- `Authorization`、`x-api-key`、`x-goog-api-key` 认证入口，认证交给宿主 `verify_client`

原生 GenAI 端点不会被插件拦截。当前 SSE 事件会在插件内转换并聚合后交付，尚未实现逐事件实时转发。`previous_response_id` 暂不跨协议续接，带该字段的请求会被拒绝。多候选 GenAI 输出遵循转换核心的单候选约束。

## 目录结构

```text
plugin.json          插件身份、兼容宿主版本和 Middleware 声明
backend/              Rust 插件进程
backend/bridge-core/  协议转换核心及其独立测试
package.sh            构建并调用宿主 cpr-plugin 打包
rust-toolchain.toml   固定 Rust 工具链
```

## 开发与验证

需要 Rust 1.99.1 或更高版本，以及可访问当前宿主 fork 的 Git 依赖。

```bash
cargo fmt --manifest-path backend/Cargo.toml --check
cargo test --locked --manifest-path backend/Cargo.toml
cargo clippy --locked --manifest-path backend/Cargo.toml --all-targets -- -D warnings
```

## 构建安装包

先从与目标宿主匹配的提交安装 `cpr-plugin`：

```bash
cargo install --locked \
  --git https://github.com/ripotala2024/codex-proxy-rs.git \
  --rev 8acf376091ab71774acab54440c25750c119bb69 \
  codex-proxy-plugin-cli --root .tools
```

然后构建并打包：

```bash
PLUGIN_CLI="$PWD/.tools/bin/cpr-plugin" bash ./package.sh x86_64-unknown-linux-gnu
```

安装包和校验文件会写入 `dist/`。支持 `x86_64-unknown-linux-gnu`、`aarch64-unknown-linux-gnu` 和 `aarch64-apple-darwin`。也可以通过 `PLUGIN_CLI` 指定已有的打包工具。

## 跟随宿主更新

插件通过 `backend/Cargo.toml` 中固定的 `gateway-plugin-sdk` Git revision 与宿主 SDK 对齐。宿主发布新的插件合同或 SDK 版本时，更新该 revision、`backend/Cargo.lock` 和 `plugin.json` 的 `engines` 约束，然后执行上述格式化、测试、Clippy 和打包验证。

插件包安装仍由宿主的插件管理页完成。插件以 `trustedProcess` 运行，安装前应确认来源和完整权限。

## 许可证

Apache License 2.0，详见 [LICENSE](LICENSE)。
