# 电视直播源 · Belmo 备用镜像

家里电视（酷开 75P6H + OrionTV）直播源的备用站，主站是刷题 VPS 上的
`https://952121.xyz/live/combined-channels.m3u`。

## 为什么放 Belmo

- Belmo 免费档（Starter）永久免费、不用绑卡，1 个常开服务、永不休眠，带免费 SSL。
- 它是部署平台、没有 root/SSH，所以小白鼠机器人和认领雷达放不上去；但纯静态文件正好合适。
- 主站挂了时，把 Belmo 地址填进 OrionTV 就能接着看，不用等 VPS 恢复。

## 文件

- `index.html`：说明页，带直播源文件链接。
- `combined-channels.m3u`：727 条频道，约 160KB，2026-11-28 从主站同步。

## 部署（约 5 分钟）

1. 在 Belmo 官网用 GitHub 账号登录（不用绑卡）。
2. 把本仓库推到 GitHub，Belmo 里选这个仓库部署，框架选静态站。
3. 部署完会给一个 `https://<服务名>.onbelmo.io` 的地址。
4. 把 `https://<服务名>.onbelmo.io/combined-channels.m3u` 记下来，作为 OrionTV 的备用直播源。

## 同步更新

主站清单更新后，重新下载主站的 `combined-channels.m3u` 覆盖本文件，
推一次 GitHub，Belmo 会自动重新部署。
