# Paint Photo Impressionist

一个面向 AI 编码助手的照片转油画 Skill。它会先分析照片中的光线、色彩、空间结构、人物身份和表面节奏，再自动判断更适合采用 Claude Monet 或 Vincent van Gogh 的绘画机制，并生成三个可比较的油画候选版本。

这个项目强调可复用的绘画语言，而不是把某幅名画的标志性元素机械粘贴到所有照片上。

## 功能

- 自动判断照片更适合 Monet 还是 Van Gogh
- 支持 `faithful`、`interpretive` 和 `expressive` 三种转换强度
- 默认生成三个候选：主方案、主方案变化版和另一位画家的对照版
- 严格保留人物数量、身份、姿势、服装及关键空间关系
- 使用场景卡、提示词编译器和质量门进行结构化处理
- 避免文字、签名、水印、边框、著名画作构图复刻和无关标志性元素

## 项目结构

```text
paint-photo-impressionist/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── prompt-compiler.md
    └── style-routing.md
```

## 安装到 Codex

```bash
git clone https://github.com/cconcept/paint-photo-impressionist.git
cp -R paint-photo-impressionist ~/.codex/skills/
```

重新打开 Codex 后，通过 `$paint-photo-impressionist` 调用，并附上一张需要处理的照片。

示例：

```text
使用 $paint-photo-impressionist 自动判断这张照片更适合梵高还是莫奈，生成三个油画候选。
```

## 安装到 Claude Code

Claude Code 支持 Agent Skills 目录结构，可安装到个人目录：

```bash
git clone https://github.com/cconcept/paint-photo-impressionist.git
cp -R paint-photo-impressionist ~/.claude/skills/
```

工作流与提示词规则可以复用，但 `view_image` 和内置图像生成工具属于宿主环境能力。若其他模型或客户端使用不同的视觉分析、图像编辑或 MCP 工具，需要将相应调用映射到当地工具。

## 工作原理

1. 读取照片，建立内部 Scene Card。
2. 根据可见证据选择 Monet 或 Van Gogh，而不是根据流行度或名画相似度。
3. 锁定人物身份、姿势、构图、地平线和关键物体关系。
4. 按固定字段编译可执行的图像编辑提示词。
5. 分别生成三个候选并进行质量检查。
6. 检查人物漂移、错误物体、滤镜感、文字和风格机制是否准确。

详细规则见 [SKILL.md](SKILL.md)、[style-routing.md](references/style-routing.md) 和 [prompt-compiler.md](references/prompt-compiler.md)。

## 隐私

Skill 明确要求不要把用户照片添加到项目文件、外部浏览、另行上传或分享。照片只应进入用户明确授权的图像编辑流程。

## 许可

本项目允许下载和原样个人使用，但未经版权所有者书面许可，不允许修改、改编或再发布。完整条款见 [LICENSE](LICENSE)。这不是开源许可证。
