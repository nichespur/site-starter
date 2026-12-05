# 网站占位项目

这个仓库是 NicheSpur 为你创建的占位网站。`public/` 目录里的文件会被部署到你自己的 Cloudflare 账号。

- 提交到 `main` 分支会自动部署到正式网址。部署前 NicheSpur 会检查这次提交是否可以上线。
- 新建 Pull Request 会自动生成预览网址，并在 PR 里评论。**预览网址是公开的**，任何知道链接的人都能访问，请不要在预览中放置敏感内容。
- 不需要自己配置 Cloudflare 密钥，NicheSpur 已经为你写入仓库的 Secrets。
- 部署工作流从仓库变量 `NICHESPUR_URL`（Settings → Secrets and variables → Actions → Variables）读取 NicheSpur 的地址，这个变量也由 NicheSpur 在创建网站时写入。变量为空时部署会直接失败，不会跳过上线检查，请不要删除它。
