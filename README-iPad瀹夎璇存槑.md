# 全龄拼图工坊 — iPad PWA 版

## 文件
- `index.html`：游戏本体
- `manifest.webmanifest`：主屏幕 App 名称、图标和显示方式
- `sw.js`：离线缓存 Service Worker
- `icons/`：主屏幕图标

## 重要：先部署到 HTTPS
PWA 的 Service Worker 不能从 iPad「文件」App 的 `file://` 地址注册。必须将整个文件夹内容放到 HTTPS 静态网站，或在开发电脑 localhost 环境运行。

## 推荐部署：GitHub Pages
1. 在 GitHub 建立一个新的 repository（例如 `puzzle-workshop`）。
2. 将本文件夹里面的所有内容上传到 repository 根目录。确保 `index.html`、`manifest.webmanifest`、`sw.js` 和 `icons` 在同一层级。
3. 打开 repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 选择 **Deploy from a branch**，Branch 选择 `main`，Folder 选择 `/ (root)`，保存。
5. 等待 GitHub Pages 发布，打开显示的 HTTPS 网站地址。网址通常类似 `https://你的用户名.github.io/puzzle-workshop/`。
6. 先保持联网打开一次，等待页面载入并完成离线缓存。

## iPadOS 26 添加到主屏幕
1. 在 iPad 用 Safari 打开 HTTPS 网站。
2. 点 Safari 的「分享」按钮（方框向上箭头）。
3. 选择「添加到主屏幕」。
4. 名称可保留「拼图工坊」，确认添加。
5. 从主屏幕图标启动，页面会以独立窗口方式运行。
6. 首次启动并成功缓存后，可开启飞行模式再测试离线运行。

## 测试清单
- 横屏/竖屏切换后拼图画布尺寸正确
- 菜单可以上下滚动
- 手指拖动图块、双击旋转
- 从照片图库选图
- 音乐需用户主动点击开启（Safari 音频限制）
- 导出图片：优先尝试系统分享；若分享不支持则回退到下载
- 飞行模式下重新启动，确认游戏仍可打开

## 注意
- 本版已通过 JavaScript 语法检查和 manifest JSON 格式检查；尚未在实体 iPad 上进行设备实测。
- Service Worker 只缓存应用本身，不会自动备份用户照片。
- 照片/成绩保存在浏览器本机存储中。清除 Safari 网站数据或更换设备可能导致资料丢失；请保留原始照片。
- 更新游戏文件后，修改 `sw.js` 中 `CACHE_NAME`（例如 `puzzle-workshop-v2`）再重新部署，以更新缓存。
