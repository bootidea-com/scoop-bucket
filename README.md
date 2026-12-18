# Bootidea

```powershell
scoop bucket add bootidea https://github.com/bootidea-com/scoop-bucket
scoop install bootidea/bootidea-server
```

| 清单 | 装上的是 | 包 |
| --- | --- | --- |
| `bucket/bootidea-server.json` | `bootidea-server` | [bootidea-release](https://github.com/bootidea-com/bootidea-release) 的 `server-snapshot`：`bootidea-server-windows-amd64.exe` |

数据在 `%USERPROFILE%\.homeworld`。

```powershell
bootidea-server -addr 127.0.0.1:8787
```

浏览器打开 http://127.0.0.1:8787/ ，控制台在 http://127.0.0.1:8787/app/ 。

`server-snapshot` 上的 exe 被替换后，同步更新清单里的 `version` 和 `hash`。正式版 tag `v*` 发布后，把下载地址改到该 tag 上的 `bootidea-server-windows-amd64.exe`，`hash` 用同目录的 `.sha256`。
