# 在 Windows 上恢复制作环境

只观看 HTML 或 MP4 时跳过本页。以下操作在含 `build*.ps1`、`src` 和 `package-lock.json` 的仓库根目录运行。使用 PowerShell 7.4 或更新版。先看 `git status --short` 和实际文件。未提交的脚本和 Git 忽略的航测数据不会随普通克隆出现。不要用重置工作区来恢复依赖。

## 识别输入

- 本例截图在 `data/sgu-datang/input.png`。航片在 `data/韶关学院数据/RGB_M3E` 与 `Multispectral_M3M`。`index_photos.py` 读取两处的 JPG。多光谱单波段 TIF 不参与外观贴图。
- `data/韶关学院数据/LiDAR` 下保留主云 `Ultimate.las` 和补充云 `pointcloud_full_resolution_relative_Registration(1)_Registration.las`。`align_scans.py` 取首个 `*Registration.las`，`merge_las.py` 指定文件名。先确认两处选中同一份补充云。
- 完整合并会额外写入约 36.88 GB。本版本在写入前要求剩余字节数大于 `总点数 × 30 + 2^30`。另留照片缓存、模型、渲染帧和合成临时文件的空间。
- 原始数据保持只读。各阶段会更新 `archive/` 缓存和 `outputs/` 同名文件。重做前保留当前交付物和手工编辑。使用独立制作副本时要包含最新脚本，重新核实原始数据路径。若文件只是 Git LFS 指针，按仓库的远端配置取回对应对象。

## 基础工具

使用 Python 3.12、Node.js 22.19 或更新版、npm、FFmpeg、FFprobe、Chrome 或 Edge。本项目使用 Blender 5.2.5 LTS。脚本先取 `BLENDER`，再找本机安装位置和 PATH。`CHROME_PATH` 可指定浏览器。`npm ci` 会重建本地依赖目录，只在需要恢复时运行。检查 `node --version`，本机 HyperFrames 也随附了 Node.js。

```powershell
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $true
$env:PYTHONUTF8 = '1'
$env:HYPERFRAMES_NO_TELEMETRY = '1'
$nodeBin = Join-Path $env:LOCALAPPDATA 'Programs/HyperFrames/node_modules/node-win-x64/bin'
$env:PATH = "$nodeBin;$env:LOCALAPPDATA\Microsoft\WinGet\Links;$env:PATH"
Get-Command python,node,npm,ffmpeg,ffprobe
python --version
node --version
if (!(Test-Path -LiteralPath './.venv/Scripts/python.exe')) {
    python -m venv .venv
}
$env:PATH = "$(Resolve-Path -LiteralPath './.venv/Scripts');$env:PATH"
python -m pip install -r src/survey/requirements.txt
$npmCli = Join-Path (Split-Path -LiteralPath (Get-Command npm).Source) 'node_modules/npm/bin/npm-cli.js'
if (Test-Path -LiteralPath $npmCli) {
    node $npmCli ci
} else {
    npm ci
}
```

Windows 的 `npm.ps1` 可能优先使用同目录下的旧版 Node.js。上面的命令优先让当前 Node.js 启动 npm。先确认用于创建环境的 `python` 是 3.12。上面的依赖文件已包含根目录的 `requirements.txt`。只做截图沙盘时可仅装根目录那一份。检查版本后再安装。后续示例复用同一个 PowerShell 会话。另开会话要重新设置 PATH 和失败即停的选项，尤其是 `build-journey.ps1` 和 `build-tour.ps1`，它们不自动启用虚拟环境。`bpy` 和 `mathutils` 由 Blender 内置 Python 提供。

## 制作视频时再准备

地图入校版须安装地图解码和下载依赖。使用新环境时让 pip 同时安装 protobuf 等依赖。旧版可跳过第一行。`-ModelOnly` 只创建模型。GSAP 剪辑脚本还会读取根目录的 `edit/assets/gsap.min.js`。

```powershell
python -m pip install requests mapbox-vector-tile==2.3.0 pyclipper==1.4.0
$assets = Join-Path $PWD 'edit/assets'
[void][IO.Directory]::CreateDirectory($assets)
$gsap = Join-Path $assets 'gsap.min.js'
if (!(Test-Path -LiteralPath $gsap)) {
    Copy-Item -LiteralPath './node_modules/gsap/dist/gsap.min.js' -Destination $gsap
}
```

- `journey_map.py` 直接从 `%WINDIR%\Fonts` 读取 `NotoSerifSC-VF.ttf`、`NotoSansSC-VF.ttf` 和 `bahnschrift.ttf`。`journey_street.py` 从同一目录加载 `simkai.ttf`。
- `journey_edit.py` 使用两套 Noto 和 `STXINGKA.TTF`。`CAMPUS_FONT_DIR` 可改变这三套字幕字体的位置。改文字后要重新生成字体子集。点云对照图也需可用的中文字体。
- 地图首次生成会下载 OpenFreeMap 路网与 Mapzen 高程数据。若使用缓存，检查 `archive/sgu-journey/map` 中的瓦片、`planet.json` 和 `dem.hgt.gz` 与本次地理范围匹配。保留署名和来源。最终 MP4 和离线 HTML 播放时无需访问这些服务。
