# 三平台 PNG 表情目录

这份快照包含 694 个静态 PNG 和对应的原生短码。素材采集日期为 2026 年 12 月 2 日。

| 平台 | 条目数 | 来源 |
| --- | ---: | --- |
| 小红书 | 166 | [Redmoji 网页目录](https://edith.xiaohongshu.com/api/im/redmoji/detail) |
| B 站 | 424 | [公开评论表情包明细](https://api.bilibili.com/x/emote/package?business=reply&ids=1,2,3,4,5,6,7,8,9,10,12,13) |
| 微博 | 104 | [历史短码映射](https://greasyfork.org/en/scripts/435299-v2ex-emoticon/code) 与新浪 CDN 原图 |

B 站的 44 枚动图选用了平台提供的 PNG 封面。小红书的一张 WebP 解码后保存为 PNG，其余条目沿用平台原始 PNG。

## 使用目录

[manifest.json](manifest.json) 中的每个条目包含平台、原生短码和 `assetSha256`。用该哈希查询 `assets` 字典即可获得 PNG 路径、字节数和尺寸。查找短码时带上平台，因为不同平台可能共用同一个短码。

私有 OSS 可使用 `emoji/sha256/<SHA-256>.png` 作为对象键和 `image/png` 作为 Content-Type。文件服务登记后，用返回的 `file_id` 建立表情引用。

图片和表情相关权利归相应权利人。目录记录了采集来源和快照范围。
