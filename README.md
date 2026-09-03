# Angel Live 抖音收藏状态修复版

基于 [MoYuM/angellive-plugins](https://github.com/MoYuM/angellive-plugins) 的兼容修复源。
抖音插件 `1.0.2` 将房间列表、搜索和收藏刷新返回的 `liveState`
转换为 Angel Live `LiveModel` 识别的 `1`/`0`，修复开播收藏被归入“未知状态”并无法点入的问题。
同时将 tvOS 的 `playableLiveStates` 点入门槛修正为 `1`。
插件内部的播放判断、取流、登录和弹幕逻辑未改动。

## 修复源地址

```
https://ghfast.top/https://raw.githubusercontent.com/Z-GIYHUB/angellive-plugins-fix/main/plugins.json
```

有稳定代理时也可使用：

```
https://raw.githubusercontent.com/Z-GIYHUB/angellive-plugins-fix/main/plugins.json
```

## 上游说明

自建的 [AngelLive](https://github.com/pcccccc/AngelLive) 插件源，自用。

官方插件源 (`live-parse.vercel.app` / `pcccccc/LiveParse`) 已失效，这是按 AngelLive 插件协议
（沙盒 JS 插件，manifest.json + entry 脚本）自建的替代源。

## 使用方法

在 AngelLive App 的「插件源管理」里添加（`raw.githubusercontent.com` 国内直连基本不通，
用 `ghfast.top` 镜像前缀，和原项目 keys.json 用的是同一个套路）：

```
https://ghfast.top/https://raw.githubusercontent.com/Z-GIYHUB/angellive-plugins-fix/main/plugins.json
```

如果本机有稳定代理/VPN，也可以直接用无镜像前缀的原始地址：

```
https://raw.githubusercontent.com/Z-GIYHUB/angellive-plugins-fix/main/plugins.json
```

## 目录结构

- `plugins.json` — 插件索引
- `plugins/<pluginId>/` — 各插件源码（manifest.json + entry 脚本）
- `dist/<pluginId>-<version>.zip` — 打包产物，索引里的 zipURL 指向这里

## 验证

改动斗鱼取流逻辑后跑一遍，确认每个清晰度确实是不同的流（不传房间号就自动挑当前在播的）：

```
node scripts/verify-douyu-qualities.mjs [房间号...]
```

斗鱼 `getH5Play` 的 `iar` / `ive` 是服务端自适应码率开关，任一为 1 就无视请求里的 `rate`
自行降档，所有档位会拿到同一路 900k 流——界面能切、画质纹丝不动。这个脚本守的就是这条线。

抖音插件改动后跑一遍端到端（分类 → 列表 → 详情 → 取流校验 FLV 魔数 → 分享解析 → 搜索降级 → 弹幕收帧）：

```
node scripts/verify-douyin.mjs [web_rid]
```

## 已支持

- 斗鱼直播（分类 / 房间列表 / 搜索 / 播放 / 弹幕）
- 抖音直播（分类 / 房间列表 / 播放 / 弹幕 / 分享链接解析；关键词搜索需登录）

### 抖音要点

- 列表类接口必须带 `a_bogus` 签名（缺了返回空 body），弹幕 WebSocket 必须带 `webmssdk` 算出的 `signature`。
  两份签名脚本都是纯 JS，直接作为 `preloadScripts` 跑在插件沙盒里；弹幕帧是 protobuf + gzip，
  解压用 `pako_inflate.min.js`，protobuf 只手写解析弹幕需要的几个字段（`proto.js`）。
- 匿名访问只需一个 `ttwid` Cookie 就能拿全部画质（含蓝光/原画）；插件内置一枚固定值，失效会自动从首页 Set-Cookie 换新。
- `www.douyin.com` 的关键词搜索接口自 2025 年起要求登录态（`status_code 2483`）。插件声明了 `loginFlow`，
  登录后搜索可用；未登录时搜索框里直接输入房间号（web_rid）或粘贴直播间链接也能命中。
- 对外房间号一律用固定的 `web_rid`；每次开播都会变的 19 位 `room_id` 只在弹幕连接和分享链接反查（`reflow` 接口）里出现。
