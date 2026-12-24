# A Christmas Present

**Made By JesunsWu&Unaria**　·　约五分钟的第一人称互动短片　·　A five-minute interactive film

[![A Christmas Present · 平安夜，壁炉旁的圣诞树 / Christmas Eve by the fire](poster.jpg)](https://jesunswu.github.io/a-christmas-present/)

> To my dearest friend. Merry Christmas.  
> — Unaria

**[打开贺卡 · Open the card](https://jesunswu.github.io/a-christmas-present/)**　·　[离线观看 · Offline copy](https://github.com/jesunswu/a-christmas-present/releases/latest)　·　[浏览源码 · Read the code](Source.md)　·　[下载工程 · Download source](https://jesunswu.github.io/a-christmas-present/Source.zip)

## v5.6.0 · 玻璃眼睛 · Glass eyes

[餐桌下 · Under the table](https://jesunswu.github.io/a-christmas-present/#under)　·　[肩后 · Found](https://jesunswu.github.io/a-christmas-present/#found)　·　[天花板 · Above](https://jesunswu.github.io/a-christmas-present/#ceiling)　·　[结尾（含惊吓） · Finale](https://jesunswu.github.io/a-christmas-present/#finale)　·　[抱起玩偶 · First lift](https://jesunswu.github.io/a-christmas-present/#lift)　·　[数数 · Counting](https://jesunswu.github.io/a-christmas-present/#count)　·　[上发条 · Winding the key](https://jesunswu.github.io/a-christmas-present/#winding)　·　[放上摇椅 · The rocking chair](https://jesunswu.github.io/a-christmas-present/#chair)　·　[前后对照 · Before and after](https://jesunswu.github.io/a-christmas-present/Hands.html)

把她从礼盒里抱起来。左眼和右眼先后睁开。等你拧完发条，再把她转过来，她已经在看你了。

[抱起埃莉诺 · First lift](https://jesunswu.github.io/a-christmas-present/?v=5.6.0#lift)　·　[12 组新旧画面与局部特写 · Compare 12 shots](https://jesunswu.github.io/a-christmas-present/Hands.html?v=5.6.0)

5.6 重新雕刻了埃莉诺的瓷脸与双手，细化了玻璃眼、金色卷发、绒面发饰、袖口和小熊。近看自己的手，能看清握住发条时手背的变化，以及指甲下的月牙。

拖动画面转头。灯熄灭后，点一下或按 F 打开手电，往你想照的方向看。

Lift Eleanor out of her box. One eye opens just before the other. By the time you turn her back around, she’s already looking at you.

Version 5.6 brings a resculpted porcelain face, fitted eyelids, glass eyes, layered curls and velvet bows. Look for the mended ear on her bear and the tendons moving in your hand as you turn the brass key.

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

`dist/index.html`　·　v5.6.0　·　[Three.js · MIT](THREE-LICENSE.txt)

素材来源与授权说明见工程内的 `CREDITS.md`。The source archive includes asset credits and license notes in `CREDITS.md`.
