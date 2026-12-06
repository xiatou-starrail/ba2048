# 白子2048 · BA2048

蔚蓝档案（Blue Archive）砂狼白子 / 阿拜多斯主题的 2048，用 **Vela JS 快应用** 写的小米手环 10 游戏。

- 包名：`cn.xiatou.ba2048`
- 版本：1.5.1（versionCode 8）
- 设计分辨率：212 × 520（手环 10 / 10 NFC / 陶瓷版同屏）
- 作者：XiaTou

> 版式与交互对齐 [B2048](https://github.com/CheongSzesuen/B2048)（小米手环 10 移植版「更好的 2048」），本项目为其白子主题的独立重写，未 fork 其代码。

## 下载

最新安装包见 [Releases](https://github.com/xiatou-starrail/ba2048/releases)，也可用已构建的 `白子2048_v1.5.1.rpk` 侧载：

1. 用 AstroBox / 表盘自定义工具连手环，导入 rpk 安装
2. 或用 AIoT-IDE 打开本工程，选「运行」直接调试安装

自签名包只适合个人侧载；升级版本时记得把 `manifest.json` 的 `versionCode` 加一。

## 功能

- 四方向滑动，同数合并、连击计分
- 撤销一步、重置二次确认（防误触清档）
- 最高分 / 最高方块双记录
- 每步自动存档，退出再进继续玩（`system.storage`）
- 合并 / 新生成方块用 folme 做缩放弹动（可关）
- 关于页沿用 B2048 版式：标题 + 2/0/4/8 方块拼图 + Developers + 改自说明 + 特别鸣谢，可滚动
- 死局自动结算，可一键重开
- 黑暗 / 浅色两套配色

## 目录

```
ba2048/
├── src/
│   ├── manifest.json          # 包名、图标、接口、designWidth 212
│   ├── app.ux                 # 应用生命周期
│   ├── pages/index/index.ux   # 全部界面 + 游戏逻辑（template / script / style）
│   └── common/                # 背景、图标、按钮、开关、鸣谢头像
├── tools/preview.py           # Chromium 渲染 212×520 预览图（不参与打包）
├── preview/                   # 各页面预览截图
├── design/                    # 立绘与关于页设计稿
├── sign/                      # 自签名证书（.gitignore 忽略，需自行生成）
├── aiot.config.js             # 发布签名配置
└── package.json
```

## 构建

```bash
npm install
npm run build      # 调试包 → dist/*.debug.*.rpk
npm run release    # 发布包 → dist/*.release.*.rpk（需 sign/ 下的证书）
```

`release` 必须先有证书，否则直接失败。生成一对自签名证书：

```bash
mkdir -p sign
openssl req -x509 -newkey rsa:2048 -keyout sign/private.pem \
  -out sign/certificate.pem -days 3650 -nodes -subj "/CN=XiaTou"
```

然后 `aiot.config.js` 指向它们：

```js
module.exports = {
  sign: { cert: './sign/certificate.pem', privateKey: './sign/private.pem' }
}
```

## 实现要点

**布局**
`config.designWidth = 212`，布局单位与手环物理像素 1:1，不需要换算。页面 212×520，中间 194px 为统一栅格：分数、棋盘、按钮都对齐这条中轴。

**棋盘**
4×4 不做 flex 换行（最后一列会多算一次间距），改成 16 个绝对定位格子：`left = 9 + col * (44 + 6)`，整体 194×194，格子 44px、间距 6px、圆角 13px。

**手势**
Vela 的 `swipe` **不冒泡**，只挂根节点时，手指落在格子或按钮上不会触发。所以根节点、棋盘、每个格子、分数区、按钮、遮罩上都挂了同一个处理函数，并在 `onSwipe` 里做「同方向 160ms 去重」，避免父子节点同时回调导致一次滑动走两步。

**游戏逻辑**
`collapse()` 把一条线向一端压缩合并，`slide()` 按方向把行列映射成四条线再写回，返回是否变化与本次得分。合并位置记录成格子下标，渲染后交给 folme 弹动。`isOver()` 同时检查空格与相邻同值。

**存档**
JSON 序列化后写入 `system.storage` 的 `ba2048_state`：棋盘、当前分、最高分、最高方块、上一步快照、三个开关。撤销只保留一步。

## 玩法页

极简版式：顶部居中返回胶囊（退出应用），下面两行分数「最高 / 当前」，只有标签与数值不加卡片底；棋盘直接铺在背景上；棋盘下方是「重置」「撤销」，再下面是圆形 `i` 进入关于页。

配色沿用白子主题的蓝：标签 `#7796b4`、数值 `#d8ecff`、胶囊底色 `rgba(95,182,245,0.16)`、空格子 `rgba(120,180,240,0.09)`。

## 关于页

大标题「白子 2048」+ 右侧 2/0/4/8 四个方块拼图，往下是 `Developers`（XiaTou）、`改自『更好的 2048』`、`特别鸣谢`（乐色桶、无源流沙、WaiJade），再是三个开关，最底部是版本行。

设置沿用 B2048 的分组（样式 / 机制），每项「一行文字 + 独占一行的开关图」：

- **黑暗模式**：默认开。关掉换成浅色底（`bg_light.png`，由深色背景压成浅蓝白水印），文字转深蓝，按钮换 `*_lt` 版
- **实验动画**：控制合并与生成方块时的缩放弹动（`folme.fromTo`）
- **更好的计分？**：开时两个分数显示分数，关时显示最高方块数（对应 B2048 的 `scoreMode`）

返回键放在滚动层之外并置顶 `z-index: 99`，滚动到底也能退出。

## 按钮与尺寸

返回、重置、撤销、`i` 与开关**直接用 B2048 仓库的原始按钮图**，不做二次绘制：

| 元素 | 图 | 显示尺寸 |
| --- | --- | --- |
| 返回 | `btn_back.png` | 102×72 |
| 重置 / 撤销 | `btn_reset.png` / `btn_undo.png` | 92×64 |
| 关于 | `btn_info.png` | 80×60 |
| 开关 | `sw_on.png` / `sw_off.png` | 66×46 |

浅色模式另有一套 `*_lt.png`：把原图半透明底压成实心 `#14202F` 并做圆角裁切，避免白底上看不清。

## 设备与分辨率

当前版本**只按 212×520 做 1:1 布局**，对应手环 10 / 10 NFC / Glimmer / 陶瓷版。

1.5.0 曾试过启动时读 `@system.device` 的 `windowWidth/windowHeight`、用根节点 `transform: scale` 等比缩放来兼顾手环 9（192×490）和手环 10 Pro（336×480），实测**打开即重启**——Vela 在启动阶段调用 `device.getInfo` 并在根节点上挂 transform 会崩，已在 1.5.1 整段回退。

若要继续做全系适配，方向是纯 CSS 的百分比 / `flex` 重排，而不是运行时缩放。

## 已知限制

- 只有方块缩放弹动，没有整行位移动画（逐格 `getBoundingClientRect` + folme 位移在小屏帧率不稳）
- 无音效与震动反馈
- 非 212×520 设备暂不适配

## 素材与许可

- 立绘、头像来自《蔚蓝档案》官方美术（© NEXON Games / Yostar），仅用于个人非商业的粉丝向作品，版权归原厂所有
- 玩法与版式参考 [B2048](https://github.com/CheongSzesuen/B2048)（GPL-3.0），鸣谢名单归原作者
- 代码以 **GPL-3.0** 发布，见 `LICENSE`
