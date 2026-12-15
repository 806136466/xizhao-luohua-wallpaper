# 夕照落花 · 动态壁纸主题（Sucrose Wallpaper Engine）

影之刃零风格的同人动态壁纸：夕阳逆光、双人对望、中间枯树、前景芦苇与水面碎金。
在 1080p 视频背景之上叠了一层鼠标交互花瓣——鼠标划过桌面会带起落英纷飞。

![预览](https://img.shields.io/badge/Sucrose-Type%202%20Web-6DA544) ![分辨率](https://img.shields.io/badge/1920x1080-16%3A9-brightgreen) ![许可](https://img.shields.io/badge/license-MIT-blue)

## 效果

- **视频背景**：定镜拍摄（无推近、无位移），只有芦苇起伏、衣袂裙摆轻扬、水面碎光流动、薄雾缓移。
- **鼠标落花**：指针经过时持续生成花瓣，配合环境飘落，有风场、重力与旋转，飘出画面自动回收。
- **无缝循环**：成片 5 秒，首尾 0.6 秒做过交叉淡化，循环处没有跳帧接缝。

## 安装

1. 先安装 **Sucrose Wallpaper Engine**（免费开源）：Microsoft Store 搜索安装，或从 GitHub Releases 下载。
2. 下载本仓库里的 `夕照落花_分享版.zip`，解压备用。
3. **完全退出 Sucrose**：右下角托盘图标右键 → 退出（Exit）。
4. 按 `Win + R`，输入下面这行并回车：
   ```
   %APPDATA%\Sucrose\Library
   ```
5. 在这个目录里新建一个文件夹，名字用英文，例如 `xizhao_luohua`。
6. 把压缩包里的**全部文件**解压进这个文件夹。文件要直接放在 `xizhao_luohua` 下，不要再套一层；放好后文件夹里应该能直接看到 `SucroseInfo.json`。
7. 重新打开 Sucrose，壁纸库里会出现「夕照落花」，点一下即可应用。
8. 回到桌面，移动鼠标就能看到花瓣飘落。

> 也可以手动把仓库里的 `index_video.html`、`breeze_h264.mp4`、`breeze_vp9.webm`、`bg.jpg`、`SucroseInfo.json`、`Thumbnail.jpg`、`Preview.gif` 逐个放进同一个文件夹，效果相同。

## 目录结构

```
xizhao_luohua/
├── SucroseInfo.json    主题元信息（Type=2 Web，Source=index_video.html）
├── index_video.html    壁纸页面：video 背景 + canvas 花瓣层
├── breeze_h264.mp4     主视频，1920×1080 / 24fps / H.264
├── breeze_vp9.webm     备用视频，VP9 编码（H.264 不被支持时回退）
├── bg.jpg              静态底图，1920×1080
├── Thumbnail.jpg       库里显示的缩略图
└── Preview.gif         库里显示的预览动图
```

## 自定义

| 想改什么 | 怎么改 |
| --- | --- |
| 花瓣数量 / 大小 / 颜色 / 风向 | 编辑 `index_video.html` 里花瓣部分的参数 |
| 换成自己的视频 | 用同名文件替换 `breeze_h264.mp4` 和 `breeze_vp9.webm`（建议 16:9、H.264/yuv420p） |
| 换静态底图 | 替换 `bg.jpg`，同时替换 `Thumbnail.jpg` |
| 改标题 / 描述 / 标签 | 编辑 `SucroseInfo.json` 的 `Title`、`Description`、`Tags` |

## 兼容性与注意事项

- 需要 **Sucrose ≥ 26.11.22.0**。
- 主题类型为 **Web（Type=2）**，依赖 CEF 内核；纯视频主题（Type=3）没有页面结构，无法叠加花瓣层。
- 当壁纸窗口被其他窗口**完全遮挡**时，引擎会暂停动画与定时器，这是引擎的省电行为，回到桌面即恢复。
- 花瓣是页面内的 canvas 图层，**跟随主题**，不会出现在其他主题上。

## 技术说明

- 页面结构：`<video muted autoplay loop playsinline>` 全屏 `object-fit: cover` 铺底 → 暗角层 → 透明 `<canvas>` 绘制花瓣。
- 花瓣交互：监听 `pointermove` / `mousemove` 生成粒子，`requestAnimationFrame` 驱动，另加 80 ms `setInterval` 兜底，避免被遮挡节流后完全不刷新。
- 视频编码链：生成片（HEVC 720p）→ ffmpeg `lanczos` 放大到 1080p + 轻微 `unsharp` → H.264 / yuv420p；另转一份 VP9 webm 作兜底。
- 循环处理：尾部 0.6 s 与头部 0.6 s 做 `blend` 线性混合后拼接，输出仍是 5 秒但首尾画面一致。

## 许可

代码与页面（`index_video.html`、`SucroseInfo.json`）以 **MIT** 许可发布，详见 `LICENSE`。
图像与视频素材为本项目自制，可随本仓库一并分发。

## 声明

本作品为古风武侠题材的同人创作，与《影之刃零》《黑神话：悟空》等游戏官方无任何关联，也未使用其官方素材。
