---
name: campus-reconstruction
description: 从校园航片、LAS 点云或俯视图重建可编辑的 Blender 模型。用于校正双点云偏移、修复立面与拉伸贴图、导出离线三维交互页及 ZIP，或恢复校园漫游影片所需的几何与纹理缓存。
---

# 校园三维重建与离线交付

先看用户需要的成品和现有文件。本文以韶关学院大塘校区南区为例。命令从仓库根目录运行。下文省略路径的航测脚本在 `src/survey/` 内。链接指向仓库内的相关文件。

| 现有资料与目标 | 从哪里开始 |
| --- | --- |
| 已有网页，只需查看或分享 | 直接看下方“离线交付”。不安装依赖，不重建 |
| 只有截图或总图，需要手工沙盘 | 读[截图建模](references/satellite.md)，明确比例和估算范围 |
| 有带定位的航片和点云，需要实景模型 | 读[制作环境](references/prepare.md)。从下方第一个缺失的阶段恢复 |
| 有精细版模型，需要漫游影片 | 确认文末的交接文件，再用 [`$campus-rendering`](../campus-rendering/SKILL.md) |

## 从原始数据到精细版

按阶段执行。先核对上一阶段的输入、日志和结果。命令失败就查对应日志，修正后从失败处继续。只制作模型时，以下顺序可避开三部旧片的渲染。只有主点云时可在单云版结束。

```powershell
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $true
pwsh -NoProfile -File ./build.ps1 -ModelOnly
pwsh -NoProfile -File ./build-survey.ps1 -Mode Reconstruct
pwsh -NoProfile -File ./build-fusion.ps1 -Mode Clouds
pwsh -NoProfile -File ./build-fusion.ps1 -Mode Mesh
pwsh -NoProfile -File ./build-detail.ps1 -Mode All
```

### 1. 建立对照和单云模型

- `build-survey.ps1` 会让 `src/survey/compare.py` 打开 `outputs/sgu-datang/SGU-Datang.blend` 生成对照图。缺少它时先执行第一行构建命令。截图坐标只用于初版沙盘与对照。
- 读 配套工程的 `docs/survey.md` 的输入与误差。`src/survey/index_photos.py` 生成照片索引。检查 `archive/sgu-survey/flight/flight-report.json` 中的定位、相机方向和排除原因。索引与缓存图片按编号绑定。换批次时从空缓存重做，避免错误复用。
- `flight` 校正畸变，`adjust` 用同名地物微调相机方向，`stereo` 从相邻影像恢复高度。`laser` 汇总主云，`register` 先对齐平面，再修正高度。`surface` 保留可信高度，`texture` 和 `oblique` 处理俯拍与斜拍，`network` 与 `facades` 生成网格和立面。
- 本例影像原点为东经 113.661°、北纬 24.777°。局部坐标向东、向北、向上，单位为米。Z 为绝对高度减 90 米。平面图像坐标 `(u,v,h)` 到 Blender 的转换是 `(u−584,432−v,h)`。主云另有局部坐标。核查屋脊、路口和湖岸，网格间距与覆盖率无法说明测绘精度。
- 核对 `outputs/sgu-survey/` 中的 `SGU-Survey.blend`、`survey.json`、`model-check.json`、`SGU-Plan.png`。下一阶段还需 `archive/sgu-survey/` 内的相机、网格和影像缓存。

### 2. 校正第二份点云并融合

1. 按配套工程的 `docs/fusion.md`固定 `Ultimate.las`。先按文件头比例和偏移解码补充云。`align_scans.py` 对齐重叠结构，先估计平移和绕竖轴旋转，再拟合局部修正。先将矩阵左乘列向量 `[x,y,z,1]`。用**变换前的物理坐标 x、y** 查找网格，限制在边界内，双线性插值后叠加三轴修正。
2. `Clouds` 后读 `archive/sgu-fusion/align.json` 和 `merged.json`。比较未参与拟合区域的中位数和 P90，即 90% 的误差不超过的值。分别查看道路、竖直面和楼翼。历史结果中总体中位数从 0.401 米降到 0.162 米，局部楼翼的 P90 却从 1.256 米增至 1.486 米。对该处结合斜拍核实，避免按全局改善量推断局部精度。
3. `merge_las.py` 按主云在前、补充云在后的顺序写出 `SGU-Merged.las`。核对点数、属性和回读摘要。本批共 1,229,332,872 个点。高度网格筛掉的点仍保留在合并文件中。
4. `Mesh` 用合并高度和航片生成墙体及纹理图集。核查 `outputs/sgu-fusion/Comparison.jpg`、`texture-metrics.json` 和 `model-check.json`。需要全量复读时，确认合并 LAS 存在，再运行 `python src/survey/verify.py --fusion --model --full-scan`。

### 3. 拆分立面构件，修复纹理

- 阅读配套工程的 `docs/detail.md`。保留 `outputs/sgu-fusion/SGU-Fusion.blend` 和 `archive/sgu-fusion/` 的 `sources.json`、网格、高度场及图集。按立面图块左上角记录像素框和原照片编号。图块顺序、裁切或照片改变时重新标注，不能只改哈希让检查通过。
- `conditioners.py`、`railings.py`、`windows.py` 定位外机、栏杆与窗框。`detail_bake.py` 补齐外机背后的原图，防止出现双影。`detail_geometry.py` 将图块位置换算为墙面坐标，按法向放置独立网格。集合 05 至 07 保留逐件编辑能力，导出时合并副本。本批参照数为 1,515 组窗框、530 段栏杆、525 台外机。
- `detail_surface.py` 处理树冠、檐口和连廊。高处平面保留正射纹理，陡面按三角面真实尺寸展开纹理坐标。平滑树冠时锁定边界和共享顶点。按面积比较两个方向纹理采样密度之比超过 2 的区域。结合白模和实景图检查遮挡、开间重复、接缝和阴影。
- 查看 `outputs/sgu-detail/Comparison.jpg`、`Geometry.jpg`、`surface-repair.json`、`geometry-check.json`、`viewer-check.json` 和 `verification.json`。确认机位与光照可比。所有数量和误差只针对本批数据。更换校园时重新标定原点、激光范围、裁切线、控制点、湖面、图块和检查基准。

## 局部更新

单云与融合版的 `-Mode Model` 从完整缓存重建场景，可能覆盖手工编辑。融合与精细版的 `-Mode Inspect` 从已保存的场景重新导出 GLB、网页和静帧，仍需相应缓存及对照模型。`build-detail.ps1 -Mode Verify` 依赖完整制作文件。单云与融合版的 `Verify` 还会检查各自的旧视频。只剩交付文件时不要运行这些命令。

## 离线交付

1. `outputs/sgu-detail/SGU-Detail.html` 已内嵌 Three.js、静态三维模型和七张纹理。断网后在桌面浏览器直接打开，检查 12 个机位、左键旋转、右键平移、滚轮缩放、俯视、白模和复位。第 11 个机位看窗框外机，第 12 个看连廊。
2. 制作环境中用 `node src/survey/viewer.mjs --dir=outputs/sgu-detail --check --cpu` 从同目录 GLB 和 `views.json` 重新打包并检查。只检查生成的网页时改用 `--verify-only --cpu`，仍需 GLB 和机位文件。根目录的 `viewer.mjs` 仅对应初版。
3. `build-detail.ps1` 不更新 ZIP。转发已有包前核对包内 HTML 与独立文件的 SHA-256。重新打包时把当前网页和 `00-打开说明.txt` 放在根层。将本次 `viewer-overview.png`、`viewer-view-1.png` 到 `viewer-view-11.png`、`viewer-plan.png` 和 `viewer-clay.png` 依次转为 14 张 JPG，放入 `备用图片/`。生成 `SGU-Detail-Offline.zip` 后解压复查，避免混入旧版截图。

## 交给视频制作

保留 `outputs/sgu-detail/SGU-Detail.blend`、`archive/sgu-detail/network.npz` 和 `archive/sgu-detail/zones.npz`。这三项用于建立影片场景。网页和 ZIP 可单独分享。记录实拍覆盖范围、估算的构件深度和缺测区域。需要继续制作时，按 [`$campus-rendering`](../campus-rendering/SKILL.md) 执行。清理缓存应作为单独任务处理。
