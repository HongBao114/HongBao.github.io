# 红包的文件分享站

网页是 `index.html`，它会自己扫仓库目录生成下载列表，**不用再手改 JSON**。

## 加文件（两种都行）

1. 网页上传：仓库页 → **Add file** → **Upload files** → 文件名前面加上 `files/`（比如 `files/新歌.mp3`）→ Commit changes。等 1 分钟左右网页上就有了。
2. 用命令行/客户端推到 `files/` 里，同样自动出现。

- 放在 `files/` 里的文件会自动列出，**子文件夹也支持**（列表里显示成 `子文件夹/文件名`）。
- 根目录里以前上传的老文件也会显示在「根目录」那一组，不用搬。
- 网站自己的文件（`index.html`、`README.md`、`CNAME`、`files.json`、以 `.` 开头的文件）不会出现在列表里。
- 网页右上角有「刷新」按钮；不想刷新就重新打开页面。

## 列表怎么来的

打开页面时，浏览器直接请求 GitHub 公开接口：

```
https://api.github.com/repos/HongBao114/HongBao.github.io/git/trees/main?recursive=1
```

一次请求拿到整棵目录树，所以新文件秒级可见，不需要构建、不需要 Actions。匿名访问 GitHub 接口有每小时 60 次的限额（按访客 IP 算，一个人正常浏览远远够）；万一被限流或接口波动，页面会自动退回读 `files.json` 缓存，并在顶部提示。

`files.json` 现在只是兜底缓存，不用维护；想让它更准可以偶尔手动更新，不更新也不影响正常显示。

## 域名

- 自定义域名：`bluedoor.publicvm.com`（由 `CNAME` 文件指定）
- 默认地址：<https://hongbao114.github.io/>
