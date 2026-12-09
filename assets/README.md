# 外部资源目录

页面启动时尝试读取 `assets/manifest.json`。**没有这个文件也能完整运行**：几何、贴图、环境光和音效都会退回内置的程序化/合成实现，只是不会去加载外部文件。

想接入外部资源：

```bash
cp assets/manifest.example.json assets/manifest.json
# 然后把模型 / 贴图 / HDRI / 音频放进对应子目录
node serve.mjs            # 用 http://127.0.0.1:5173/fa24-boxer.html 打开
```

外部贴图、GLB、HDR 通过 `fetch` 读取，`file://` 直开会被浏览器的同源策略拦住，所以需要走本地 http（`serve.mjs` 只是为了这一步）。

## 目录结构

```
assets/
├─ manifest.json           资源清单（由 manifest.example.json 复制而来）
├─ models/                 *.glb / *.gltf（+ .bin 与贴图）
├─ textures/               *.jpg / *.png / *.webp
├─ hdri/                   *.hdr / *.exr
└─ audio/                  *.wav / *.mp3 / *.ogg
```

## manifest 字段

### `hdri` / `environment`

```json
"hdri": "hdri/studio.hdr",
"environment": { "background": false, "exposure": 1.15 }
```

- `hdri`：等距柱状全景图，经 PMREM 生成 `scene.environment`。支持 `.hdr`（RGBELoader）与 `.exr`（EXRLoader）。
- `background: true` 时同时把 HDRI 设为场景背景；默认仍用内置渐变。
- `exposure`：覆盖 `renderer.toneMappingExposure`。

### `textures`：按材质键名覆盖贴图

键名必须是页面 `MAT` 对象里的材质名：

`cast` `castDark` `machined` `steel` `steelDark` `pistonTop` `pistonSkirt` `valveSteel`
`exhaust` `exhaustPlain` `plastic` `plasticGloss` `rubber` `orange` `bolt` `spring` `plate` `filter`

每个材质可以给任意通道：`map` `roughnessMap` `metalnessMap` `bumpMap` `normalMap` `aoMap` `emissiveMap`，
外加 `repeat: [u, v]`、`offset: [u, v]`、`normalScale: 0.6`。
颜色通道自动按 sRGB 解释，数据通道（粗糙度/法线/凹凸）按线性解释。

### `models`：按零件 id 替换模型

```json
"crank": { "url": "models/crank.glb", "fit": true }
```

| 字段 | 说明 |
| --- | --- |
| `url` | 相对 `assets/` 的路径 |
| `fit` | 默认 `true`：按最长边缩放到原程序化零件的包围盒，并把模型居中对齐到原位置 |
| `scale` | 指定后覆盖 `fit` 的缩放 |
| `position` | 模型在零件局部坐标里的偏移 `[x,y,z]`，给了就不再自动居中 |
| `rotation` | 欧拉角（弧度）`[x,y,z]` |

替换后，原程序化网格隐藏，新网格自动继承该零件的拾取、轮廓高亮、X 射线、系统着色、拆解位移与信息卡。零件命中新的模型后仍显示原来的规格文案。

可用的零件 id：

```
block  crank  maincaps  timing  timingCover  accessories  flywheel  damper  pan  airbox
piston1L piston3L piston2R piston4R          rod1L rod3L rod2R rod4R
cylindersL cylindersR  headL headR  valvetrainL valvetrainR
camLE camLI camRE camRI  plugsL plugsR  coverL coverR
intakeL intakeR  exhaustL exhaustR  mountL mountR
```

### `models.__engine`：整机替换

```json
"__engine": { "url": "models/fa24_full.glb", "scale": 1 }
```

载入后隐藏全部程序化零件。模型里节点的**名称**若等于上面的零件 id，会被接管成可拾取零件（沿用该零件的拆解方向与文案）。未被命中的节点仍然渲染，但不可单独拾取。

> 整机模式不会驱动内置的活塞/连杆运动学，适合静态展示或自带动画的模型。

### `audio`：音频采样

```json
"engineIdle": { "url": "audio/idle.wav", "refRpm": 900 }
```

| 键 | 用途 |
| --- | --- |
| `engineIdle` | 怠速循环，作为主引擎声；播放速率 = 当前转速 / `refRpm` |
| `engineLoad` | 负荷层循环，按负荷淡入叠加 |
| `ignition` | 点火单次音效 |
| `blowup` | 爆缸单次音效（缺失时回退到合成爆炸声） |

`refRpm`（默认 900）是该采样录制时的转速，决定变调基准；`gain` 为该采样的总增益。
引擎循环建议是无缝循环的 2–8 秒单声道/立体声，且采样开头不要有静音。

采样在首次点击"声音/点火"（用户手势）后才解码，符合浏览器自动播放策略。

## 已知限制

- 只支持 GLTF/GLB 的默认管线；未接 DRACO / meshopt 解压与 KTX2 纹理，压缩过的模型会加载失败。
- 整机替换模式下，内置的点火辉光、爆缸特效位置仍按程序化缸体坐标计算。
- 任一资源加载失败只影响该项，其余资源与程序化内容照常工作，控制台会打印失败原因。
