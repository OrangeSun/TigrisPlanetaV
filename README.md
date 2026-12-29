# 虎卫五 · 官方网站（横屏分屏版）
https://orangesun.github.io/TigrisPlanetaV
纯静态单页站点，零依赖、零构建，可直接托管在 GitHub Pages。

- 五个横屏分镜：首页 / 世界观 / 剧情节选 / 玩法 / 下载
- 中 / 英 / 日三语，按浏览器语言自动选择，可手动切换
- 全站只使用一张图片：`assets/img/start1.webp`（由 `start1.jpg` 压缩而来，38 KB）

## 目录

```
html/
├── index.html              页面骨架（文案已内嵌中文，便于无 JS 时阅读）
├── assets/
│   ├── css/style.css       全部样式；顶部 :root 为配色变量
│   ├── js/content.js       ★ 文案与链接总配置（改这里）
│   ├── js/main.js          分屏、语言、截图位、下载、音乐逻辑
│   ├── audio/bgm.mp3       背景音乐（128 kbps，44 秒循环）
│   └── img/
│       ├── start1.webp     全站背景
│       └── start1-og.jpg   社交分享缩略图
├── .nojekyll
└── README.md
```

## 本地预览 / 部署

本地直接双击 `index.html` 即可。若需本地服务器：

```bash
cd html
python -m http.server 8000
```

部署 GitHub Pages：

1. 新建仓库，把本目录**内容**推到仓库根目录（`index.html` 必须在根）。
2. Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。
3. 约 1–2 分钟后访问 `https://<用户名>.github.io/<仓库名>/`。
4. 自定义域名：在 Pages 里填 Custom domain，并按提示配置 DNS。

> 绑定域名后，请把 `index.html` 里的 `og:image` 改成完整网址，否则社交平台抓不到分享图。

## 一、改文案

所有文案集中在 `assets/js/content.js`，结构是：

```js
window.COPY = {
  zh: { hero: { title: '虎卫五', ... }, ... },
  en: { ... },
  ja: { ... }
};
```

改哪一句，就在对应语言、对应路径下改。例如首页标语：

```js
zh.hero.tagline   // 中文
en.hero.tagline   // 英文
ja.hero.tagline   // 日文
```

规则：

- **三种语言都要改**。某个键缺失时会自动回退到中文，不会显示空白。
- 文案里的换行由浏览器自动折行，不需要写 `<br>`。
- 改完刷新页面即可生效，无需构建。

## 二、填夸克网盘链接

打开 `assets/js/content.js`，第一段：

```js
window.SITE = {
  download: {
    quark: ''      // ← 把夸克分享链接粘贴到这里
  },
  ...
};
```

- 留空：页面显示「链接即将开放」，按钮点击只弹提示，不会跳转。
- 填入后：按钮自动变为可点击，并在新标签页打开。
- 建议连同提取码一起放在分享链接里，或在 `download.note` 文案里说明。

## 三、放游戏截图（玩法模块）

在 `assets/js/content.js` 中：

```js
screenshots: [
  {
    src: 'assets/img/shot-01.webp',
    alt: '中央大厅，控制台前的对峙',
    caption: { zh: '中央大厅', en: 'Central hall', ja: '中央ホール' }
  }
]
```

- 为空数组 `[]` 时显示 4 个占位框。
- 图片自动 `loading="lazy"` 懒加载，只有滚动到附近才会下载。
- 建议 16:9、宽度 1600px 左右，WebP 格式。
- `caption` 也可以直接写字符串，三种语言共用。

## 四、放 LOGO

```js
logo: ''    // 例：'assets/img/logo.svg'
```

留空时首页显示一个虚线占位框；填入路径后自动替换为图片，高度固定 56px。

## 五、背景音乐

- 文件：`assets/audio/bgm.mp3`（128 kbps，44 秒，683 KB，循环播放）。
- 来源：`D:\workbuddy_use\music\cm_bgm_01_menu_mastered.wav`，转码命令：

```bash
ffmpeg -i cm_bgm_01_menu_mastered.wav -vn -c:a libmp3lame -b:a 128k -ar 44100 -ac 2 bgm.mp3
```

- 播放策略：浏览器禁止自动播放，因此音乐在**首次点击内容预警的「我已了解，继续」时开始**。这一下点击同时充当用户手势。
- 开关：右上角音符按钮。关闭后写入 `localStorage`（键名 `tgv-bgm`），下次访问不再自动播放。
- 音量固定 0.42；如需调整，改 `main.js` 里 `bgm.volume` 的数值。
- `preload="none"`：不占用首屏流量，点确认后才开始下载。
- 替换曲目：用同名文件覆盖 `bgm.mp3` 即可，建议 128 kbps、单文件 1 MB 以内。

## 六、内容预警与声明

按 `v1.3/声明（页尾，鼠标悬停弹出）.md` 落地，分三处：

1. **内容预警弹窗**：每次打开网站都会出现，必须点击「我已了解，继续」才能进入；弹窗右上角可切换语言。文字对应 `COPY.*.warning.t1 – t4`。
2. **页尾「声明」**：桌面悬停展开，触摸屏点按展开；内容为 Godot 引擎、AI 辅助说明。
3. **页尾「版权声明」**：同上；内容为著作权归属与二创授权范围。

修改文字：`content.js` → `COPY.zh / en / ja` 下的 `warning` 与 `legal` 两组，键名与页面一一对应。

若要调整弹窗策略（例如改成「每台设备只提示一次」），在 `main.js` 的「内容预警」段落里，把进入时的 `setBehindInert(true)` 与关闭回调改为按 `localStorage` 判断即可。

## 七、语言逻辑

1. 读取浏览器首选语言（`navigator.languages[0]`）。
2. 是 `zh` / `en` / `ja` 就用对应语言；其他语言一律用中文。
3. 用户手动切换后写入 `localStorage`（键名 `tgv-lang`），下次访问优先使用。
4. 切换按钮在页面右上角（移动端同位置），内容预警弹窗内另有独立切换。

## 八、操作方式

| 操作 | 效果 |
|---|---|
| 鼠标滚轮 / 触控板上下 | 切换分镜 |
| `←` `→` `↑` `↓` `PageUp` `PageDown` | 切换分镜 |
| `Home` / `End` | 跳到首屏 / 末屏 |
| 手机上左右滑动 | 切换分镜 |
| 点击底部短线 | 跳到对应分镜 |
| 玩法页截图条 | 拖拽、横向滚动、左右按钮 |

## 九、当前占位项

| 位置 | 现状 | 需要 |
|---|---|---|
| 夸克网盘 | 空 | 分享链接 |
| LOGO | 虚线框 | 图片路径 |
| 玩法截图 | 4 个占位框 | 截图文件 |
| 版本信息 | `v0.1 Demo · Windows · 免费试玩` | 确认版本号与平台 |
| 游戏名 | 依《专业术语翻译对照表》：虎卫五 / Tigris Planeta V / 虎衛伍 | 如需调整请告知 |

## 十、说明

- 全站不引用任何外部字体、CDN 或统计脚本，国内访问不受影响。
- 首屏实际下载约 210 KB（HTML + CSS + JS + 背景图）；背景音乐 683 KB 在点击确认后才开始加载。
- 背景图已从 2560×1440 压到 1920×1080、38 KB，首屏预加载；其余图片均为懒加载。
- 若后续加入截图，单张建议控制在 200 KB 以内，避免影响首屏之后的加载。
