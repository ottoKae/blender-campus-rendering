---
name: campus-rendering
description: 把校园三维模型制作成漫游视频。用于设计二维城市地图到三维校园的转场、规划入校路线、用 Blender Cycles 渲染与补帧、用 GSAP 和 HyperFrames 合成字幕和音乐，或检查已有 MP4 的播放。
---

# 校园漫游视频制作

先确认用户要播放、改片还是从头制作。以下是《漫游韶关学院》地图入校版的参数。新片按用户指定的校名、时长、声音和交付规格调整。以下命令在仓库根目录运行。制作前保留需要继续使用的成片和手动修改。

## 按现有材料选择入口

- **只有 MP4，需要观看或发送**。打开 `outputs/sgu-journey/SGU-Journey-Share.mp4`。高清原版为 `SGU-Journey.mp4`。两者均可单独播放。用浏览器从开头、中间和接近片尾处播放。将文件路径代入 `ffmpeg -v error -xerror -nostdin -i "文件路径" -map 0:v:0 -map 0:a:0 -f null -` 可完整解码音视频，确认退出码为 0。缺少制作缓存时不运行 `-Mode Verify`。
- **只有交付文件，需要重制**。先用 [`$campus-reconstruction`](../campus-reconstruction/SKILL.md) 从原始资料恢复精细版。HTML 内嵌的静态模型没有影片相机、植被分类和剪辑时间线。若用户只要求剪短成片或转码，可直接用现有 MP4。
- **有工程或分镜素材**。按[局部重渲与剪辑](references/retakes.md)选择最小的更新范围。检查本轮改动影响的所有机位。
- **指定原配音版、19 秒实景片或 24 秒截图沙盘**。读[旧版流程](references/legacy.md)。各版的入口和补帧参数不同。

## 准备场景

按[制作环境](../campus-reconstruction/references/prepare.md)恢复 Python 环境、Node 依赖、GSAP、地图解码包和字体。确认 `outputs/sgu-detail/SGU-Detail.blend` 与 `archive/sgu-detail/` 中的 `network.npz`、`zones.npz` 对应同一次重建。默认片名为《漫游韶关学院》，保留中文字幕、原创配乐和环境声，无口播。

影片使用独立的 `SGU-Journey.blend`。保留精细版原件。以下文件均在 `src/survey/`。

| 画面问题 | 修改位置和复核方法 |
| --- | --- |
| 进门后道路像一堵墙 | 在 `journey_street.py` 按路面高程压低误连到树冠的三角面。`finish_avenue()` 补步道、侧石和灌木，保留支路开口。检查车道边缘、斑马线和树根 |
| 运动场、停车区缺少体积 | 用 `journey_field.py` 对齐跑道和球场。`journey_parking.py` 沿车位放置有车窗和轮胎的车体。斜拍检查轮胎接地与原图重影 |
| 湖边空白、测区外断层 | `journey_street.py` 处理水位、反射和微波纹。`journey_land.py` 烘焙周边高程与道路，`journey_hills.py` 生成远景。检查岸线、地平线及远裁剪面 |

入口位置参照航片边缘。岗亭、题字墙、部分植被、车身、草坪和场线为示意。远山高度差放大至 1.32 倍。说明这些取舍。影片场景的补建不会自动进入离线交互页。

## 镜头与转场

在 `journey.py` 的 `poses()` 设定每段相机位置、目标和焦距。用近处路灯与树木、中间的道路、远处的楼群形成视差。保留建筑转角和地面让人看出体积。检查每段首、中、尾帧以及过门和绕树时的净空。

| 时间 | 帧号，包含首尾 | 动作 |
| --- | --- | --- |
| 0–6 秒 | 1–144 | 韶关市二维地图沿金线推近校园，最后两秒叠入三维俯拍 |
| 6–12 秒 | 145–288 | 由垂直俯视转为斜视，降低高度，出现片名 |
| 12–18 秒 | 289–432 | 看清校名墙，从抬起的栏杆旁进入 |
| 18–24 秒 | 433–576 | 沿林荫大道前进，树梢与两侧建筑产生视差 |
| 24–30 秒 | 577–720 | 横向掠过篮球场 |
| 30–36 秒 | 721–864 | 斜向环绕跑道，交代草坪与宿舍位置 |
| 36–42 秒 | 865–1008 | 沿停车区和教学街区返回 |
| 42–48 秒 | 1009–1152 | 从红砖立面抬升，露出内院 |
| 48–54 秒 | 1153–1296 | 从湖心岛望向岸边场馆 |
| 54–60 秒 | 1297–1440 | 后退升高，校名落在左上角，保留整个南区 |

1. `journey_map.py` 用路网、水系与高程绘制地图。地图金线表示定位。保留 OpenFreeMap、OpenMapTiles、OpenStreetMap 贡献者和地形数据署名。更换城市时重算瓦片范围、原点、比例、地形和测区轮廓。
2. 第 97 至 144 帧两层共用平面锚点 `(480,515)` 和 `archive/sgu-journey/map/widths.json`。`preroll()` 用 `widths[帧号−1]` 定位俯拍。`journey_plates.py` 把这 48 帧编码为 `dive.mp4`，从 4 秒开始叠在 `city.mp4` 上。48 帧计入全片时长一次。
3. `journey_edit.py` 的 `locator()` 从 `surface.py` 取测区轮廓。4.62 秒开始让金色光环和三维遮罩同步扩张，持续 1.25 秒。6 秒进入下一段时继续下降。核对主路方向、跑道位置和边界，避免闪白、缩放突变或横跳。
4. `journey_score.py` 以每分钟 80 拍合成 48 kHz 立体声，5.917 秒附近的鼓点衔接全景。镜头源视频静音，只用 `score.wav`。`journey_edit.py` 的 `chapters` 管理中文标题与地点说明。GSAP 使用暂停时间线，注册键匹配 `data-composition-id`，由 HyperFrames 统一推进。字幕避开校名墙、运动场和湖心岛。

## 渲染、合成和交付

从精细版全新制作时运行下列命令。它会覆盖同名成片、剪辑、帧和报告。

```powershell
pwsh -NoProfile -File ./build-journey.ps1 -Mode All
```

- Cycles 渲染第 97 至 1440 帧，共 1,344 张 PNG。参考设置为 1920 × 1080、每秒 24 帧、每像素 5 次采样、种子 612，启用降噪。检查 `archive/sgu-journey/film.log` 中的设备与实际帧号，确认使用 OptiX 或 CPU 回退。HyperFrames 合成后，FFmpeg 从高清版生成小于 100 MB 的 H.264 分享版并保留 AAC 音轨。
- 查看 `archive/sgu-journey/check.json` 和 `snapshot.json` 所指的节拍图、接缝图和 360 像素宽预览。另看 4–6 秒、18–24 秒、54–60 秒。对照 `outputs/sgu-journey/Comparison.jpg` 的林荫道、操场和湖岸。发现局部静止警告时对照连续帧，区分固定字幕和背景停帧。
- 查看 `Filmstrip.jpg`、`verification.json` 和 `share-verify.json`。两版均为 60 秒、1,440 帧。核对地图交接、12 至 54 秒每 6 秒的剪接、每段与原始配乐的同步。综合响度在 −19 至 −14 LUFS，真峰值低于 −1 dBTP。两版音频摘要相同，全帧结构相似度超过 0.96。
- 在浏览器打开最终文件，检查开头、跳转和结尾。说明实际验证范围、示意内容和未解决的问题。只给出用户需要的交付物，保留原始数据。清理工作与制作分开执行。
