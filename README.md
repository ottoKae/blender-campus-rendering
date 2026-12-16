# 校园三维重建与漫游

以韶关学院大塘校区南区为例，用航拍照片和两次激光扫描重建校园，制作可离线浏览的三维模型和一分钟漫游短片。

![韶关学院南区三维重建全景，左侧为湖区，中部为教学楼，下方为运动场，右侧为宿舍区](docs/campus-overview.jpg)

## 两套 Codex Skills

| 技能 | 工作流程 |
| --- | --- |
| [`$campus-reconstruction`](.agents/skills/campus-reconstruction/SKILL.md) | 用 Python 和 OpenCV 处理航片、校正点云偏移，在 Blender 中补建立体窗框、栏杆和空调外机，用 Three.js 生成离线交互页。 |
| [`$campus-rendering`](.agents/skills/campus-rendering/SKILL.md) | 从城市地图切入三维校园，用 Blender Cycles 渲染漫游镜头，GSAP 制作字幕动效，HyperFrames 剪辑合成，FFmpeg 转码并检查成片。 |

在 Codex 中打开仓库，即可按名称调用技能。

> 用 $campus-rendering 设计一段从校门进入、沿林荫道经过操场和教学楼、最后从湖畔升空的漫游镜头。

公开仓库提供技能说明和全景截图。复现示例需要配套的制作脚本与原始数据，详见[制作环境](.agents/skills/campus-reconstruction/references/prepare.md)。航片和点云未公开。
