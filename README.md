# 今晚看什么

免费看华语新闻和电视剧的入口页。点一下频道，就会打开 YouTube 或对应的网站。

## 文件

- `index.html`：整个网站
- `images/`：照片
- `music.mp3`：背景音乐（原创，由程序生成，可以自由使用）
- `manifest.webmanifest` 和图标：让网站可以放到手机主屏幕

## 放上网

1. 在 GitHub 打开你的仓库，选 Add file，再选 Upload files。Vercel 会从这里读取文件。
2. 把这个文件夹**里面的全部东西**拖进去，包括 `images` 文件夹。`index.html` 必须在最外层，不然 Vercel 会显示 404。
3. 按 Commit changes。如果仓库已经连接 Vercel，网站会自动更新。
4. 第一次用 Vercel：选 Add New，再选 Project，导入这个仓库。Framework 选 Other，直接 Deploy。

## 修改内容

打开 `index.html`，最上面有一段「在这里修改内容」。

- `CHANNELS`：频道海报
- `APPS`：下面的 App 和网站
- `NEWS`：新闻时间（马来西亚时间）

换照片：把新照片放进 `images`，再改 `photo` 的文件名。
换音乐：用你的 MP3 取代 `music.mp3`，文件名保持一样。

## 照片来源

照片来自 Unsplash，依 Unsplash License 可免费使用，已调整颜色和裁剪。

- 戏院：https://unsplash.com/photos/TFRezw7pQwI
- 布幕：https://unsplash.com/photos/WW1jsInXgwM
- 吉隆坡夜景：https://unsplash.com/photos/ZbO9yay_BqI
- 咖啡和报纸：https://unsplash.com/photos/5WN6hlX2ZP0
- 汉服：https://unsplash.com/photos/Wy9IAp20LL4
- 河上小船：https://unsplash.com/photos/G4Or4ftO84I
- 雨夜街道：https://unsplash.com/photos/00yDgACVeMA
- 夜晚的塔：https://unsplash.com/photos/iPLmdSUcAQg
- 麦克风：https://unsplash.com/photos/Gi6-m_t_W-E
