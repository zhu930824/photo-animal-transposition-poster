# Photo Animal Transposition Poster

一个将旅行照片转译为“动物轮廓 × 原生纹理 × 现代拼贴”的 Codex skill。

它不会把照片简单裁进黑色剪影，而是先分析照片的结构、纹理、方向、色彩和情绪，再自动选择一个在形态上产生呼应的动物，让照片获得第二种阅读方式。

## 主要能力

- 自动分析照片中的主方向、空间层级、明暗骨架和关键纹理。
- 从多个候选动物中，按结构同韵、纹理适配、情绪一致、语义共鸣和辨识度进行选择。
- 生成白色、暖白或极浅灰留白背景的艺术海报。
- 使用少量切片、重复、错位、阶梯边缘和分帧叠片，保留摄影与图形设计之间的张力。
- 避免普通剪影、整图硬蒙版、贴纸感、写实动物插画和装饰过载。
- 默认同时输出：
  - 独立的动物视觉转译海报；
  - 原图在上、成品在下、上下各占 50% 的对照展示图。

## 视觉原则

生成的动物主体会比常规海报更克制、更小，动物与主要拼贴群通常只占画面约 28%–42%，四周保留宽松安全留白，并留出一块连续的大面积空白。

对照图的下半部分使用完整适配（contain）：尽量完整展示海报四边、内部留白和全部拼贴内容，不裁切海报；比例不匹配时使用与海报背景一致的暖白或极浅灰补边。

## 示例图

以下示例均为“上：原照片｜下：动物轮廓视觉转译海报”的对照展示。

### 川西花海 × 喜马拉雅兀鹫

![川西花海与喜马拉雅兀鹫上下对照](examples/sichuan-plateau-vulture-before-after.png)

### 格聂南线 × 雪豹

![格聂南线与雪豹上下对照](examples/genyen-snow-leopard-before-after.png)

### 武汉滨水 × 苍鹭

![武汉滨水与苍鹭上下对照](examples/wuhan-heron-before-after.png)

## 使用方式

在 Codex 中显式调用：

```text
使用 $photo-animal-transposition 分析我上传的照片，自动选择合适的动物轮廓并生成艺术转译海报。
```

建议同时说明：

- 是否需要独立海报和上下对照图；
- 是否指定某种动物；
- 是否需要文字、标题或特定画幅。

如果没有指定动物，skill 会自动选择，不要求用户先做动物决策。

## 输出规则

每张原照片默认生成一组对应文件：

1. 独立海报：动物轮廓与照片纹理完成视觉融合。
2. 上下对照图：上半部分为原图，下半部分为完整海报；中线位于画布正中，无标题、边框、分隔线、水印或额外装饰。

多张互不相关的照片会分别处理，不会擅自合并成一张合集。

## 文件结构

```text
photo-animal-transposition-poster/
├── SKILL.md
├── README.md
├── LICENSE
├── examples/
│   ├── sichuan-plateau-vulture-before-after.png
│   ├── genyen-snow-leopard-before-after.png
│   └── wuhan-heron-before-after.png
└── agents/
    └── openai.yaml
```

## 安装

将仓库克隆到 Codex 的 skills 目录，并确保文件夹名称为 `photo-animal-transposition`：

```bash
git clone https://github.com/zhu930824/photo-animal-transposition-poster.git photo-animal-transposition
```

也可以直接将仓库内容复制到：

```text
<CODEX_HOME>/skills/photo-animal-transposition/
```

其中 `<CODEX_HOME>` 是当前 Codex 环境的配置目录。

## 作者与社交媒体

作者：深海

- 小红书：[K同学](https://www.xiaohongshu.com/user/profile/5f83eaa5000000000100457b)
- 抖音：[Kismet](https://www.douyin.com/user/MS4wLjABAAAAlna6iIIWJPHlo_9m0O0xwXwMkRuFT5DhVd7aixyTSxc)
- X（Twitter）：[@mylittlecoka](https://x.com/mylittlecoka)
- 微信公众号：深海的AI手记

## 许可证

本项目采用 [Apache License 2.0](LICENSE) 授权。
