# GC Minimal Zine Poster

[English](README.md) · **简体中文** · [日本語](README.ja.md)

一个 Codex 技能，可将主题、句子、物件、情绪、文章构想、照片或内容简报转化为安静的极简 zine 风格编辑海报提示词，并生成光栅图像。

可调用的技能名称为 `gc-minimal-zine-poster-v0-1`。

## 视觉方向

该技能会把每个请求编排成一张留白简洁的竖版纸张海报，包含：

- 3:5 比例的旧纸画布
- 70%–90% 的负空间
- 一个小型、可具象化的主体或视觉组合
- 衬线、打字机或等宽字体
- 一个清晰可见的高饱和度色彩锚点
- 复印、孔版印刷、半色调、凸版印刷或扫描纸张瑕疵
- 安静的日韩独立 zine 或极简编辑风格氛围

该技能会避免商业广告布局、光亮样机、电影感光照、3D 渲染、霓虹效果、密集剪贴簿和大段整洁文字。

## 示例

| Night Door | Yellow Step |
| --- | --- |
| ![Night Door](examples/night-door.jpeg) | ![Yellow Step](examples/yellow-step.jpeg) |

| Shore Pause | Pause Map |
| --- | --- |
| ![Shore Pause](examples/shore-pause.jpeg) | ![Pause Map](examples/pause-map.jpeg) |

| Typhoon Memory | Moon Tide |
| --- | --- |
| ![Typhoon Memory](examples/typhoon-memory.jpeg) | ![Moon Tide](examples/moon-tide.jpeg) |

## 安装

将公开仓库直接克隆到 Codex 技能目录：

```bash
git clone https://github.com/LiamGvchi/gc-minimal-zine-poster.git \
  ~/.codex/skills/gc-minimal-zine-poster-v0-1
```

如果技能没有立即出现，请重启 Codex。

## 使用方法

按名称调用技能并提供主题或简报：

```text
用 $gc-minimal-zine-poster-v0-1 做一张关于雨天旧书店的海报
```

也可以提供句子、文章构想、物件、情绪或参考图片。

## 输出

对于每个生成请求，该技能会返回：

1. 生成的光栅海报图像
2. 最终图像生成提示词
3. 选定的变化方案和简短的诠释说明

工作流使用标准模式，并默认生成图像。只有用户明确要求仅输出提示词时，才会停在提示词阶段。

## 仓库结构

- `SKILL.md`：完整的 Codex 技能说明
- `README.md`：公开概览与安装说明
- `LICENSE`：MIT 许可证
- `examples/`：精选的已生成海报

该仓库发布一个独立技能。另一个私有仓库可能集中备份多个本地技能，但此处有意排除了私有备份自动化和无关技能。

## 许可证

MIT。参见 `LICENSE`。
