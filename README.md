# A Christmas Present

**Made By JesunsWu&Unaria**　·　约五分钟的第一人称互动短片　·　A five-minute interactive film

[![A Christmas Present · 平安夜，壁炉旁的圣诞树 / Christmas Eve by the fire](poster.jpg)](https://jesunswu.github.io/a-christmas-present/)

> To my dearest friend. Merry Christmas.  
> — Unaria

**[打开贺卡 · Open the card](https://jesunswu.github.io/a-christmas-present/)**　·　[离线观看 · Offline copy](https://github.com/jesunswu/a-christmas-present/releases/latest)　·　[浏览源码 · Read the code](Source.md)　·　[下载工程 · Download source](https://jesunswu.github.io/a-christmas-present/Source.zip)

## v5.5.0 · 伸手可及 · Within reach

[餐桌下 · Under the table](https://jesunswu.github.io/a-christmas-present/#under)　·　[肩后 · Found](https://jesunswu.github.io/a-christmas-present/#found)　·　[天花板 · Above](https://jesunswu.github.io/a-christmas-present/#ceiling)　·　[结尾（含惊吓） · Finale](https://jesunswu.github.io/a-christmas-present/#finale)　·　[抱起玩偶 · First lift](https://jesunswu.github.io/a-christmas-present/#lift)　·　[数数 · Counting](https://jesunswu.github.io/a-christmas-present/#count)　·　[上发条 · Winding the key](https://jesunswu.github.io/a-christmas-present/#winding)　·　[放上摇椅 · The rocking chair](https://jesunswu.github.io/a-christmas-present/#chair)　·　[前后对照 · Before and after](https://jesunswu.github.io/a-christmas-present/Hands.html)

手掌压上地板。桌子下面，有人也把手放在了地上。

拖动画面转头。灯熄灭后，点一下或按 F 打开手电，往你想照的方向看。

You put your hand flat on the floor. Under the table, someone does the same.

Drag to look around. After the lights go out, tap or press F to switch on the flashlight. Look where you want the beam to go.

点开片段后轻触贺卡即可从对应镜头开始。Select a scene, then tap the card to begin.

## 平安夜 · Christmas Eve

点击贺卡开始。按住拖动或单指滑动可以环顾房间，轻点物件试试看。松开手，镜头会继续带路。建议横屏观看，先调低音量。片中有突然靠近的画面和突发声响。

Click the card to begin. Drag or swipe to look around and tap objects to explore. Let go to follow the camera. Watch in landscape and start at a comfortable volume. Expect sudden close-ups and loud sounds.

| 操作 · Controls | 按键 · Keys |
| --- | --- |
| 上发条 · Wind the key | 按住拖动或轻点 · Drag or tap |
| 暂停与设置 · Pause and settings | `Esc` |
| 全屏 · Full screen | `Shift` + `F` |
| 静音 · Mute | `M` |
| 中文字幕 · Chinese captions | `C` |

**4K**　默认渲染长边 3840 像素，16∶9 时为 3840 × 2160。请使用支持 WebGL 2 的浏览器。若播放不流畅，在暂停菜单中把画质调至「标准」或「轻量」。字幕可选中文或英文。

**4K**　The default render size is 3840 pixels on the long edge, or 3840 × 2160 at 16∶9. Use a WebGL 2 browser. If playback stutters, pause and choose Standard (标准) or Low (轻量) under 画质. Select English under 字幕 for English captions.

## 离线与构建 · Offline and build

下载 `index.html` 原文件即可离线观看，画面与声音都在这一个文件里。要重新构建，请解压 `Source.zip`，用 Node.js 22 在工程目录执行以下命令。

Download the raw `index.html` and open it locally. It includes all visuals and audio. To rebuild, extract `Source.zip` and run these commands from the project folder with Node.js 22.

```sh
npm ci
npm run build
npm test
```

`dist/index.html`　·　v5.5.0　·　[Three.js · MIT](THREE-LICENSE.txt)

素材来源与授权说明见工程内的 `CREDITS.md`。The source archive includes asset credits and license notes in `CREDITS.md`.
