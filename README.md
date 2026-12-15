# 游戏封面

这里集中维护 [OptiScalerNR 社区](https://github.com/pangyuworld/nr-config-share) 使用的游戏封面。论坛的首页、游戏库、搜索结果和游戏详情共用这批图片。

[封面目录](covers/) 使用游戏 ID 作为文件名，保留 JPG、WebP 或 PNG 格式。[资源清单](covers/manifest.json) 记录游戏名称、文件名、来源页面、原图地址、尺寸、文件大小和 SHA-256 校验值。

## 更新封面

1. 将图片放入 `covers/`，沿用游戏 ID。替换同一款游戏的图片时尽量保留文件名。
2. 同步更新清单中的来源、尺寸、字节数和 SHA-256。可用 `shasum -a 256 covers/文件名` 核对。
3. 在论坛的 `data.js` 中核对 `cover` 字段。本地预览时，将两个仓库放在同一父目录下。

封面版权归各自权利人所有。各图片的来源见资源清单。
