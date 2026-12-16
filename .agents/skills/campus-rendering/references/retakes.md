# 《漫游韶关学院》局部重渲与剪辑

从仓库根目录运行 `build-journey.ps1`。工作目录是 `archive/sgu-journey`，输出目录是 `outputs/sgu-journey`。先核对材料来自同一轮制作。下表按实际改动选择执行范围。所有模式都依赖相应的制作资料。

| 改动 | 入口 | 注意事项 |
| --- | --- | --- |
| 改动场景生成代码、`poses()`、地图锚点或地形 | `-Mode All` | 从精细版重新生成地图、场景、基准图和帧，之后自动合成与验收 |
| 在已保存的影片工程内手调相机或材质 | `-Mode Movie` | 重新渲染全部三维帧，保留已有地图与基准图。若相机或光照变化，同步更新比较机位、基准图及 `shots.json` |
| 有完整帧，需要重编码、重做配乐或分镜 | `-Mode Edit` | 从帧重新编码，重写音乐、字幕与剪辑，保留 `city.mp4`。手调音乐或 HTML 先另存 |
| 只改 `journey_edit.py` 的文字与样式 | `-Mode Inspect`，审片后 `-Mode Finish` | Inspect 重建 HTML 与字体，运行检查和预览后返回。对照图还需 `baseline/` 与 `frames/` 中的 0511、0796、1197 三个 PNG |
| 直接修改已生成的 HTML | 先按下文检查，再 `-Mode Finish` | Finish 直接使用当前时间线，同时生成两个版本和验收结果。不要再执行 Inspect 覆盖手改 |
| 只复验已有完整制作结果 | `-Mode Verify` | 会重写图表和报告。还需原始帧、两版 Blender 文件、`film.log`、`shots.json`、地形、地图、音乐和浏览器检查记录等。仅有 MP4 时用仓库首页的播放检查 |

## 只改字幕时要保留什么

先找回同一轮制作的 `archive/sgu-journey/` 与 `outputs/sgu-journey/`，以及 `outputs/sgu-detail/SGU-Detail.blend`。Inspect 不渲染三维画面。Finish 会在合成后调用 `journey_verify.py`，复用原帧做完整验收。只有三组对照图时无法完成这一步。

- 预览依赖 `edit/assets/` 中的十段主视频、`dive.mp4` 和 `score.wav`，以及上表列出的基准图和对应帧。
- 完整验收还要读取 `frames/0097.png` 至 `1440.png`、`SGU-Journey.blend`、`film.log`、`shots.json`、`field/land.jpg`、`field/land.npz`、`map/widths.json`、`map/city-report.json`、`music-report.json`、`check.json` 和 `Comparison.jpg`。前一轮的报告不能代替本轮素材和检查。
- 例如修改“林荫大道”说明时，编辑 `src/survey/journey_edit.py` 的 `chapters` 中相应条目。运行 `pwsh -NoProfile -File ./build-journey.ps1 -Mode Inspect`。检查 18–24 秒内的字形、位置和进出时机。确认后运行 `pwsh -NoProfile -File ./build-journey.ps1 -Mode Finish`。地图底图上的文字由 `journey_map.py` 绘制，修改时另需重出地图。
- 如果只剩 MP4，原字幕已与画面合成。先查找可恢复的剪辑和素材，避免在旧字幕上重复叠字。根据任务说明可恢复的范围，区分视频播放检查和从原始帧复核。

## 只补一段

本例只适用于已保存新机位或模型的 `SGU-Journey.blend`。若改的是场景生成脚本，应先更新场景。先检查其他镜头能否看到同一物体。对影响全景、倒影或遮挡的改动，补渲所有受影响的区段。

```powershell
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $true
$b = $env:BLENDER
if (!$b) {
    $b = Join-Path $env:LOCALAPPDATA 'Programs/Blender Foundation/blender-5.2.5-windows-x64/blender.exe'
    if (!(Test-Path -LiteralPath $b)) { $b = (Get-Command blender.exe).Source }
}
$scene = './outputs/sgu-journey/SGU-Journey.blend'
& $b -b --factory-startup $scene --python-exit-code 1 -P ./src/survey/journey.py -- stills 433 511 576
```

查看 `archive/sgu-journey/proof` 中的小样。`stills` 读取保存的相机。`proof` 会重设相机并重写 `shots.json`。`camera` 和 `intro` 会补建几何并保存工程，不能用来只读预览。确认构图后执行以下命令。`film` 的参数依次为首帧、末帧和采样数，两端都包含。

```powershell
& $b -b --factory-startup $scene --python-exit-code 1 -P ./src/survey/journey.py -- film 433 576 5
pwsh -NoProfile -File ./build-journey.ps1 -Mode Edit
```

Edit 前确认 `frames/0097.png` 至 `1440.png` 齐全且分辨率一致。`journey_plates.py --draft` 会用占位素材替换转场。正式导出前恢复真实图像。`--intro` 除转场外还会编码街区镜头。

## 直接修改了 HyperFrames 工程

先保证字体子集覆盖新增汉字。切换到剪辑目录前先解析 CLI 的绝对路径。按顺序运行浏览器检查和抽图，避免多次并发读取大视频。若出现 `ERR_NO_BUFFER_SPACE`，先检查出错片段能否单独解码，再串行复检。

```powershell
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $true
$env:HYPERFRAMES_NO_TELEMETRY = '1'
$hf = (Resolve-Path -LiteralPath './node_modules/hyperframes/bin/hyperframes.mjs').Path
Push-Location -LiteralPath './archive/sgu-journey/edit'
try {
    node $hf check --json > ../check.json
    if (!(Get-Content -LiteralPath ../check.json -Raw | ConvertFrom-Json).ok) {
        throw '请检查 check.json 中的失败项'
    }
    node $hf snapshot --review --json > ../snapshot.json
    node $hf snapshot --range 4.22,6.45 --frames 12 --json > ../transition.json
} finally {
    Pop-Location
}
```

按 `snapshot.json` 的 `review.sheets` 和 `transition.json` 的 `outputDir` 查看实际画面。修改后重新检查。通过后运行 `pwsh -NoProfile -File ./build-journey.ps1 -Mode Finish`。需要预览时可在剪辑目录执行 `node $hf preview --background`，完成后仅停止本次启动的预览。

## 调整时长或路线

Blender 首帧为 `开始秒数 × 帧率 + 1`，末帧为 `结束秒数 × 帧率`。改时长会影响 `journey.py` 相机和帧范围、`journey_map.py` 的地图缩放、`journey_plates.py` 与 `tour_plates.py` 的帧段、`journey_edit.py` 的时长和切点、`journey_score.py` 的节拍、`journey_compare.mjs` 的对照帧、PowerShell 渲染范围、`journey_verify.py` 及其从 `tour_verify.py` 引入的常量。复用模块也服务原配音版。需要分离参数时在新版内处理，保留原版行为。重新建立对应的验收条件，不能只改变导出帧率。
