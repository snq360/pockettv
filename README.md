# 随看电视

一个原生 Android 电视直播客户端（Kotlin + Media3），无账号、无后端、无广告。

## 这个仓库放什么

只放**更新清单** `update.json`。App 里的「公告与更新」会拉这份文件：

- `versionCode` / `versionName`：新版本号（大于本机才会提示更新）
- `apk`：下载页或 APK 直链
- `notes`：一句话更新说明
- `notice.title` / `notice.body`：公告正文，App 会缓存到本地，断网也能看

## 发版流程

1. 把签好名的 APK 传到本仓库的 Releases
2. 改 `update.json` 里的 `versionCode`、`versionName`、`size`、`notes`
3. 需要公告就改 `notice` 字段

App 会按 raw.githubusercontent → jsDelivr → ghfast 的顺序尝试，任一可用即生效。

## 关于线路

内置线路都经过实测：能拉到真实视频分片的才保留，明确 404/403/500 的直接删掉；
连接超时的那批保留为「待本机验证」，因为省级 CDN 常只对本省宽带放行——
这类地址是否可播，只能在用户自己的网络上判定，所以 App 里做了「全台体检」。
