# 其他制作版本

只在用户指定旧版、旧时长或旧工程时选用。先按[制作环境](../../campus-reconstruction/references/prepare.md)恢复所需依赖。旧的 19 秒影片还要读取 `edit/assets/campus.wav`。若缺少这条音乐，先从仓库根目录执行 `python src/music.py --check`。各版的 `Verify`、`Edit` 命令依赖对应版本的本地材料。仅有当前的四个交付文件时，回到[地图入校版](../SKILL.md)。

## 《漫游韶关学院》原配音版

在仓库根目录使用 `pwsh -NoProfile -File ./build-tour.ps1 -Mode Verify`。命令会把成片与本机 `archive/sgu-tour/frames` 下的 1,440 帧逐一比对，检查切镜、解说和音乐。查看 `outputs/sgu-tour/verification.json` 和 `Filmstrip.jpg`。

- 从精细版重建相机及全部成片用 `-Mode All`。在 Blender 中手调 `SGU-Tour.blend` 后用 `-Mode Movie` 保留机位。复用原帧时用 `-Mode Edit`。后两种模式也会重新制作解说、音乐、字幕和剪辑。
- 在 `src/survey/tour_edit.py` 修改中文解说和标题。音乐由 `tour_music.py` 生成。每段 144 帧，每秒 24 帧。检查多音字和镜头切点。片尾压缩为校名和地点，SRT 保存逐字解说。用 `archive/sgu-tour/edit` 预览。重建前另存手调的 HTML 文件。
- 除仓库的 Blender、FFmpeg 和 HyperFrames 外，还需 Python 3.12、NumPy、SciPy、fontTools 和本机的 Noto Serif SC、Noto Sans SC 可变字体。用 `python -m pip install --target archive/sgu-tour/voice/lib sherpa-onnx==2.0.4` 安装合成引擎。将 [Kokoro 中文模型](https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/kokoro-multi-lang-v1_1.tar.bz2) 解压到 `archive/sgu-tour/voice/model`，保留子目录 `kokoro-multi-lang-v1_1`。本机已有这些文件时直接复用。验收报告记录版本、输入和种子。

## 精细版静帧检查

用 `pwsh -NoProfile -File ./build-detail.ps1 -Mode Inspect` 导出精细版的网页、GLB 与静帧。先核对 `docs/detail.md` 中的缓存要求。对照双点云版与精细版的东侧庭院、窗框外机、直廊和内院栏杆。白模只在内存中关闭航片纹理，保留构件材质。两版相机参数分别写入 `before-poses.json` 和 `poses.json`。复核机位和光照后再判断图像差异。

## 双点云融合版

从 `docs/fusion.md` 选择 `build-fusion.ps1` 的模式。对 `outputs/sgu-fusion/SGU-Fusion.blend` 用 `-Mode Inspect` 输出静帧和同机位对照，用 `-Mode Movie` 从工程更新 456 帧和成片。复用融合版已有帧时用 `-Mode Edit`。单独调用 `build_scene.py` 或 `film.py` 时在参数末尾追加 `--fusion`，避免混入单点云版的镜头或字幕。三个建筑近景对应教学区东北楼、教学区南楼和东侧庭院。

## 单点云航测实景版

从仓库根目录读取 `docs/survey.md`、`build-survey.ps1`、`src/survey/build_scene.py` 和 `src/survey/film.py`。本版工程保存在 `outputs/sgu-survey/`。七段镜头共 456 帧，每秒 24 帧，时长 19 秒。

- 从现有工程渲染全部镜头并合成时，运行 `pwsh -File ./build-survey.ps1 -Mode Movie`。只修改文字或音乐时，在已有全部帧的前提下修改 `film.py`，再运行 `-Mode Edit`。剪辑位于 `archive/sgu-survey/edit/`，脚本会覆盖生成文件。
- 只补某一段时，确认 Blender 工程中的相机已经更新。实景版 `film` 的四个参数依次为每像素采样数、分辨率百分比、首帧和末帧。以下示例补渲片尾并用全套帧合成。

```powershell
blender -b --factory-startup ./outputs/sgu-survey/SGU-Survey.blend --python-exit-code 1 -P ./src/survey/build_scene.py -- film 5 100 385 456
pwsh -File ./build-survey.ps1 -Mode Edit
```

- 查看 `archive/sgu-survey/snapshot.json` 指向的拼图和输出目录中的 `Filmstrip.jpg`，核对字幕、定位点、切点和片尾底座边界。用 `pwsh -File ./build-survey.ps1 -Mode Verify` 复查已有交付文件，查看 `verification.json` 中的实际验收结果。

## 卫星截图沙盘版

先读仓库根目录的 `build.ps1`、`src/edit.py` 和 `src/campus.py`。确认用户要改的是模型、镜头、字幕、声音还是成片。以下命令从仓库根目录运行。韶关学院示例的输出目录为 `outputs/sgu-datang/`。

### 初版入口

| 目标 | 操作 |
| --- | --- |
| 从源码生成整套模型、帧、视频和验证工件 | `pwsh -File ./build.ps1`。这会重建场景并重新生成剪辑文件，先保留需要的手工编辑。 |
| 检查已有剪辑，暂不导出 | `pwsh -File ./build.ps1 -CheckEdit`。查看 `check.json`、`snapshot.json` 和 `preview-url.log` 中的本机地址。 |
| 使用已检查且未改动的剪辑导出 | `pwsh -File ./build.ps1 -AfterReview`。此入口跳过预览检查，依赖上一步的 `check.json`。 |
| 使用已有素材和时间线重新检查、合成 | `pwsh -File ./build.ps1 -FromEdit`。它不会根据新的模型自动更新镜头。 |
| 复查已有成片 | `pwsh -File ./build.ps1 -VerifyOnly`。依次检查离线查看器、HyperFrames、视频质量及交付物。要准备模型、图片、原始帧、分镜素材和成片。 |

首次运行 `npm ci` 和 `python -m pip install -r requirements.txt`。确认 Node.js 版本至少为 22.19.0。若克隆后素材只有 Git LFS 大文件指针，先从已配置的远端运行 `git lfs pull`。确认 Blender、FFmpeg、FFprobe 和浏览器可用。可设置 `BLENDER` 与 `CHROME_PATH` 指向可执行文件。

若只拿到 `edit/` 和分镜素材，可用 `-CheckEdit` 预览。其余剪辑、导出和整体验证入口还要读取三维查看器、高清图和原始帧。

`src/campus.py` 与 `src/export.py` 由 Blender 内置 Python 执行。`src/music.py`、`src/edit.py` 和 `src/verify.py` 使用系统 Python。生成字幕时确保 Windows 字体目录或 `CAMPUS_FONT_DIR` 中有 `NotoSerifSC-VF.ttf` 和 `NotoSansSC-VF.ttf`。

### 统一镜头与时间线

- 在 `src/campus.py` 的 `shots` 中填写镜头名、帧数、起止机位、起止目标和起止焦距。用真实三维相机推近、侧移、绕行或拉远。看 `stills/` 中每段的首、中、尾帧，检查穿墙、树冠遮挡、地板边缘和地标是否清楚。
- Blender 帧从 1 开始，剪辑从 0 秒开始。首帧为 `开始秒数 × 帧率 + 1`，末帧为 `结束秒数 × 帧率`。本例为 1920 × 1080、24 帧每秒、24 秒，共 576 帧。七段时长依次为 4、3、3、4、3、3、4 秒。第二段占第 97 至 168 帧。
- 改时长时，同步更新 `campus.py` 中的总帧数、抽样位置和打印帧，`src/edit.py` 的 `places`、编码参数和主时间线，`src/music.py` 的节拍与总长，`build.ps1` 的渲染范围以及 `src/verify.py` 的验收值。样例每分钟 120 拍，每拍 12 帧。保留逐帧比对与切点检查。

### 渲染和补帧

复用已编辑的 `SGU-Datang.blend` 时，直接加载该工程。`proof` 重新出预览，`prints` 出高清图，`film` 渲染指定帧。`check` 和 `build` 会清空当前场景并从脚本建模。下例在 Blender 已加入 PATH 且工程存在时补第二段，其他安装方式按 `build.ps1` 解析 Blender 路径。

```powershell
$scene = './outputs/sgu-datang/SGU-Datang.blend'
blender -b --factory-startup $scene --python-exit-code 1 -P ./src/campus.py -- film 100 16 97 168
```

`film` 后四个参数依次是分辨率百分比、每像素采样数、首帧和末帧。帧区间两端都包含，渲染会覆盖对应 PNG。先检查 `ACTIVE DEVICE` 日志和连续帧耗时。显存不足时可改用 CPU，在末尾追加 `cpu`。只处理本次任务的作业。检查已写入帧是否完整，避免混用旧场景、草稿分辨率和正式帧。

### 合成与验收

若只改第二段标题，在 `src/edit.py` 的 `places` 中修改 `pond` 的第四项“西侧湖畔”。先保留 HTML 中的手工编辑，再运行 `python src/edit.py`。这会重写全部字幕和字体子集。无需重渲模型或视频帧。

若只改第二段音乐，先保留原 WAV。以每秒 48000 个采样帧计，仅替换第 4 秒至第 7 秒前的区间 `[192000, 336000)`。把淡入淡出放在该段内。检查总长、切点和响度。下列配乐命令会覆盖整条音轨。

1. 若需重新生成配乐，运行 `python src/music.py --check`。示例生成 48 kHz 立体声 `edit/assets/campus.wav`。配乐单独放入音轨，镜头视频静音。
2. 补帧后运行 `python src/edit.py --clips --clips-only` 更新七段视频并保留现有 HTML。若还需重建字幕和字体子集，运行 `python src/edit.py --clips`。只改生成器中的文字或样式可运行 `python src/edit.py`。`--draft` 会用静帧覆盖同名镜头，正式导出前恢复真实素材。
3. 让各段 GSAP 暂停时间线的注册键匹配 HyperFrames 的 `data-composition-id`。分镜内部从 0 秒计时。主时间线决定视频、字幕与音轨的开始位置。修改中文后核对字体子集是否包含新字。
4. 在 `-CheckEdit` 后按新生成的 `snapshot.json` 中 `review.sheets` 路径查看拼图。检查每段代表帧、切点两侧和窄屏下的地点文字、定位点、遮挡与对比度。若有改动重新检查，通过后用 `-AfterReview` 导出。
5. 核对 `SGU-Datang.mp4`、`filmstrip.png`、`film-qc.json` 与 `verification.json`。确认解码帧数、声音、停帧、黑帧和切点。样例在第 4、7、10、14、17、20 秒切换。综合响度应在 −19 至 −14 LUFS 之间，真实峰值应低于 −1 dBTP。逐帧比对使用无字幕区域，文字仍需目视检查。报告实际执行的命令、版本、输入和随机种子。缺失素材或验证失败时，注明受影响的镜头与未验证范围。
