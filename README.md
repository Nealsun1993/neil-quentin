# Neil Quentin

> A Codex skill for high-chroma pulp-print poster reconstruction.

把普通照片重构为 2:3 竖幅旧刊物电影海报：用单一高饱和色铺满背景，把人物、建筑或物件压成硬边高反差形状，再加入金黄色粗重大标题、密集的小字场景描述与旧纸印刷磨损。它不是一层滤镜，而是一套先读图、再选择主体处理档位、最后编译成可执行生图提示词的工作流。

## 效果对比

左侧是原始建筑照片，右侧是 `neil-quentin` 重构结果。示例展示了城市建筑轮廓压缩、钴蓝平面背景、金黄标题和旧刊物印刷磨损；公开示例不包含可识别的人物肖像。

<p align="center">
  <img src="examples/01-architecture-before.jpg" width="46%" alt="城市建筑原始照片">
  <img src="examples/01-architecture-after.png" width="46%" alt="Neil Quentin 城市建筑海报重构结果">
</p>

## 特点

- **三至四色封顶**：一个高饱和背景色，加金黄、近黑与米白；不靠第五种强调色制造气氛。
- **按人脸选择档位**：需要辨认的人脸保留实拍特征；建筑、设备与无须辨识的主体压成二至三阶硬边形状。
- **背景真正平面化**：墙面、天空、道路或靶场空间被统一色场吞没，只保留支撑构图的结构。
- **金黄粗字系统**：标题采用粗重、压缩、全大写字形，占画面高度约 8%–15%。
- **场景型 credit**：底部用真实英文句子描述地点、动作、光线与材质；文字直接印在连续背景上，不加底板、描边或阴影。
- **旧纸印刷质感**：全画面颗粒、边缘磨损、折痕、油墨不匀与轻微套印错位缺一不可。
- **有界纠错**：首轮后只允许一次针对最大失败项的定向修正，避免不断重写导致人物和构图漂移。

## 安装

将仓库克隆到 Codex 的 skills 目录：

```bash
git clone https://github.com/Nealsun1993/neil-quentin.git \
  ~/.codex/skills/neil-quentin
```

也可以下载 ZIP，解压后把整个目录放到：

```text
~/.codex/skills/neil-quentin
```

重新打开 Codex 会话后即可调用。

## 使用

在 Codex 中附上一张照片，然后直接调用：

```text
使用 $neil-quentin 把这张建筑照片重构成 2:3 旧刊物海报，保留主要楼体轮廓和空间关系。
```

也可以指定标题、背景颜色或画面策略：

```text
使用 $neil-quentin 处理这张图。标题用 NIGHT SHIFT，背景用钴蓝，建筑压成两至三阶硬边结构。
```

没有指定标题时，skill 会创作一至三个词的原创短语；不会使用真实电影片名、演员、导演或制片厂名称。

## 目录结构

```text
neil-quentin/
├── SKILL.md                       # 核心决策、提示词编译与验收门
├── agents/openai.yaml             # Codex 中的显示信息与默认调用语句
├── examples/
│   ├── 01-architecture-before.jpg # 无人物肖像的建筑原始示例
│   └── 01-architecture-after.png  # Skill 重构结果
├── LICENSE                        # MIT 许可证
└── README.md                      # 安装、使用与案例说明
```

`examples/` 只用于公开展示，不参与 skill 运行。

## 限制

- 生成模型仍可能误排小字、改变次要设备或简化服装细节；skill 通过一次定向修正控制这些偏差，但不保证逐像素复刻。
- 需要辨认的人脸会优先保真，但为了满足三至四色限制，肤色和阴影会被压缩。
- 宽银幕嵌入与斜切嵌入需要精确几何时，建议先按目标比例生成，再在图像编辑器中完成边带合成。
- 本仓库只提供 Codex skill，不包含图像生成模型、服务额度或第三方 API。

## License

[MIT](LICENSE) © 2026 Nealsun1993
