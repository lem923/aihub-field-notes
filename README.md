# AIHub Field Notes

一个以中文写作为主、保留英文技术术语的静态个人站点。内容分为 AIHub Lab、法律 × AI 与 Notes 三个栏目。

## 本地写作与预览

安装 Hugo Extended（macOS 可使用 `brew install hugo`）后：

```bash
cd /Users/hecong/AIHub/proxy-config/aihub-field-notes
hugo server -D
```

浏览器访问 `http://127.0.0.1:1313/`。文章放在 `content/` 下，以 Markdown 编写；新建文章可使用：

```bash
hugo new content/aihub-lab/my-post.md
```

## 生产构建

```bash
hugo --gc --minify
```

构建产物在 `public/`，该目录不纳入 Git。部署前请在 `hugo.toml` 中把 `baseURL` 改为正式 HTTPS 域名。

## Caddy 静态托管示例

下面配置只适用于有独立 443 监听权的站点主机，或已经完成 L4 TLS/SNI 分流的环境；**不能直接应用到当前 Bandwagon 主机**，因为该主机的 443 已由运行中的 sing-box 占用。

```caddyfile
blog.example.com {
    root * /var/www/aihub-field-notes
    encode zstd gzip
    file_server
}
```

常规发布过程：在本地构建并检查 `public/`，通过 Git 或 `rsync` 将产物传到站点目录，再执行 `caddy validate` 后 reload Caddy。当前项目尚未配置域名、DNS、远程目录或任何线上自动部署。

## 当前上线建议

优先选择 GitHub Pages、Cloudflare Pages 或单独的轻量主机/独立 IP。若未来要与现有 Reality 服务共用同一 IP 的 443，需要先明确并验证 L4 ClientHello/SNI 分流设计，备份 sing-box 配置，并安排一次可回滚的维护窗口；这不是本仓库的默认部署步骤。
