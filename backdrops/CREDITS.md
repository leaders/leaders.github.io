# 远景照片来源与许可

四张远景底板均来自 Pexels，适用 **Pexels License**：可免费使用、可修改、可用于商业项目，无需署名（但不得暗示原作者为产品背书，也不得把照片原样转售）。

| 文件 | 画面 | 来源 | 许可 | 处理 |
|---|---|---|---|---|
| eaves.jpg | 黄昏湖面与两岸山脊的倒影 | Pexels 检索页 `cat.pexels.com/search/end of hike/?page=4`（"Tranquil landscape of mountains reflecting on a lake at sunset"） | Pexels License | 裁掉底部 6%，缩到 1600px，q74 |
| creek.jpg | 河谷与远处雾山、秋林 | `https://pexels.com/photo/river-and-autumn-forest-14735228/` | Pexels License | 裁到上 68%，缩到 1600px，q74 |
| ridge.jpg | 云海之上的雪岭 | Pexels 检索页 `pexels.com/search/california skyline/`（"Captivating aerial view of snow-capped mountains above a sea of clouds at sunrise"） | Pexels License | 原图比例，缩到 1600px，q74 |
| bamboo.jpg | 雾中的森林山坡 | `https://pexels.com/photo/12018786/` | Pexels License | 裁掉底部 15%，缩到 1600px，q74 |

换图只替换同名文件即可，代码不用改。新图需要改 `src/world/backdrop.ts` 里的 `HORIZON`（地平线在画面里偏低多少）与 `PHOTO_HEIGHT`（露出多少）。
