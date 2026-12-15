# beyerdynamic DT 900 PRO X — Clear EQ（最小相位平衡调音预设）

面向 **beyerdynamic DT 900 PRO X** 的保守型最小相位 EQ 预设，提供 **48 kHz 卷积脉冲（FIR WAV）** 与 **完整可复现参数 EQ（PEQ）** 两种使用方式。

本方案结合多套公开声学测量数据与跨曲风（古典交响、室内乐、流行）听感迭代构建，目标是在保留 DT 900 PRO X 原生自然中频与瞬态素质的前提下，改善深低频下潜、收敛低中频偏厚感，并温和修饰高频听感。

---

## 一、设计目标与调音取向

1. **补足深低频，但拒绝暖糊**：仅在 65 Hz 以下做低频搁架下潜补偿，同时在 180 Hz 附近轻微收紧低中频厚度，避免宽范围低频抬升造成声音粘腻或掩蔽细节。
2. **保留自然中频，克制处理凹陷**：保持原耳机自然的中频质地，仅在 1.75 kHz 与 3–4 kHz 做适度存在感与凹陷修补，不对 4 kHz 附近的结构性深谷做大幅硬拉。
3. **温和收敛高频峰，不牺牲泛音自然度**：适度削减 6–7 kHz 相对突出能量以降低齿音与久听疲劳，同时避免追踪不稳定、受佩戴影响较大的极高频细节。
4. **纯净无音染处理链**：古典与流行共用同一基础音色框架；不加入声场扩展、混响、交叉馈送（Crossfeed）或动态压缩等效果。
5. **严格的余量与等增益对比**：内置足够数字余量，并提供同基准直通脉冲文件，便于在同一播放路径下进行客观的等增益 A/B 对比。

---

## 二、版本说明与选择建议

| 版本 | 文件名 | 滤波器规模 | 听感特点与适用倾向 |
|---|---|---:|---|
| **v1.0** | `DT900PROX_Clear_v1.0_48k.wav` | 8 段 PEQ | **基准正式版**。整体温和、克制、耐听，低频扎实，高频收敛程度略高；适合流行、杂食以及偏爱柔和耐听高频的用户。 |
| **v1.1** | `DT900PROX_Clear_v1.1_48k.wav` | 9 段 PEQ | **高频泛音微调版**。在 v1.0 基础上结合古典乐试听反馈，仅新增 1 段 6.8 kHz (+0.90 dB, Q 1.05) 回调，适度恢复木管/长笛清亮度、弦乐光泽与厅堂空间感，低频与中频主体与 v1.0 保持一致。 |
| **AB Bypass** | `DT900PROX_Clear_AB_Bypass_48k.wav` | 单脉冲直通 | **等增益对照工具**。无任何频响染色，仅提供与 v1.0 / v1.1 相同的 `-5.600 dB` 参考增益，用于公平 A/B 试听。 |

> **使用提示**：各版本为独立完整预设，**择一加载即可，切勿叠加**。

---

## 三、完整可复现 PEQ 参数

如果你希望直接在 **Equalizer APO、Peace、Roon、Qudelix-5K、Poweramp** 等支持参数 EQ 的软件/硬件中使用，或以本方案为起点继续微调，可直接录入以下参数。

### 3.1 滤波器参数表（48 kHz，RBJ 标准双二阶定义）

> **注意**：下表中的低频/高频搁架滤波器（Low Shelf / High Shelf）均采用标准 **Q 值定义**（`Q = 0.707`，对应巴特沃斯平直过渡），请勿将其直接当作某些软件的斜率参数 `S` 或 `dB/oct` 输入。

| 序号 | 所属版本 | 类型 | 频率 Fc (Hz) | 增益 Gain (dB) | Q 值 | 调音作用 |
|---:|---|---|---:|---:|---:|---|
| 1 | v1.0 / v1.1 | Low Shelf (LSC) | 65 | +4.50 | 0.707 | 补足极低频下潜，避免波及中低频 |
| 2 | v1.0 / v1.1 | Peak (PK) | 180 | -1.70 | 0.80 | 适度去暖，清理低中频偏厚感 |
| 3 | v1.0 / v1.1 | Peak (PK) | 1750 | +0.45 | 1.15 | 轻微补足人声与乐器主体存在感 |
| 4 | v1.0 / v1.1 | Peak (PK) | 3200 | +1.20 | 1.40 | 温和改善上中频清晰度 |
| 5 | v1.0 / v1.1 | Peak (PK) | 3900 | +1.60 | 3.00 | 保守修补约 4 kHz 凹陷，不强行拉平 |
| 6 | v1.0 / v1.1 | Peak (PK) | 6300 | -0.40 | 1.80 | 细化 6 kHz 频段峰值控制 |
| 7 | v1.0 / v1.1 | Peak (PK) | 6400 | -3.00 | 1.80 | 适度收敛 6–7 kHz 相对突出能量 |
| 8 | v1.0 / v1.1 | High Shelf (HSC) | 10500 | +0.60 | 0.707 | 保持少量高频空气感与延伸 |
| 9 | **仅 v1.1** | Peak (PK) | 6800 | +0.90 | 1.05 | 宽带温和回调 5–9 kHz，恢复木管与弦乐泛音光泽 |

> **精度说明**：按上述参数在 48 kHz 下级联计算所得的相对幅频曲线，与对应卷积 WAV 成品在 20 Hz–20 kHz 范围内的最大误差小于 `0.0005 dB`。

### 3.2 Equalizer APO 可直接复制配置

以下配置采用 Equalizer APO 原生 `LSC` / `HSC`（Q 值定义搁架）与 `PK` 语法，未归一化级联的最大频响增益约为 `+4.43 dB`（位于极低频段）。下面默认采用与卷积 WAV 接近的 `-5.7 dB` 余量（日常最低安全余量约 `-4.5 dB`；如需与 `AB_Bypass` 卷积文件做严格 1 kHz 等增益对照，可精确设为 `-5.73 dB`（v1.0）或 `-5.74 dB`（v1.1））。

**Clear v1.0（Equalizer APO PEQ）：**
```text
Preamp: -5.7 dB
Filter 1: ON LSC Fc 65 Hz Gain 4.50 dB Q 0.707
Filter 2: ON PK Fc 180 Hz Gain -1.70 dB Q 0.80
Filter 3: ON PK Fc 1750 Hz Gain 0.45 dB Q 1.15
Filter 4: ON PK Fc 3200 Hz Gain 1.20 dB Q 1.40
Filter 5: ON PK Fc 3900 Hz Gain 1.60 dB Q 3.00
Filter 6: ON PK Fc 6300 Hz Gain -0.40 dB Q 1.80
Filter 7: ON PK Fc 6400 Hz Gain -3.00 dB Q 1.80
Filter 8: ON HSC Fc 10500 Hz Gain 0.60 dB Q 0.707
```

**Clear v1.1（Equalizer APO PEQ）：**
```text
Preamp: -5.7 dB
Filter 1: ON LSC Fc 65 Hz Gain 4.50 dB Q 0.707
Filter 2: ON PK Fc 180 Hz Gain -1.70 dB Q 0.80
Filter 3: ON PK Fc 1750 Hz Gain 0.45 dB Q 1.15
Filter 4: ON PK Fc 3200 Hz Gain 1.20 dB Q 1.40
Filter 5: ON PK Fc 3900 Hz Gain 1.60 dB Q 3.00
Filter 6: ON PK Fc 6300 Hz Gain -0.40 dB Q 1.80
Filter 7: ON PK Fc 6400 Hz Gain -3.00 dB Q 1.80
Filter 8: ON HSC Fc 10500 Hz Gain 0.60 dB Q 0.707
Filter 9: ON PK Fc 6800 Hz Gain 0.90 dB Q 1.05
```

---

## 四、卷积文件（FIR WAV）技术规格与数字频响

### 4.1 工程规格与校验值

所有发布版 WAV 均采用统一规格：**48000 Hz / 双声道（左右一致） / 24-bit PCM / 16384 taps / 最小相位**，统一对齐至 **`-5.600 dB @ 1 kHz`** 的日常实用余量基准。主脉冲位于第 0 个采样点，有效非零尾长约 47 ms（索引 2267），无人工预延迟与预振铃。

| 版本 | 文件名 | 1 kHz 增益 (dB) | 最大频响增益 (dB) | L1 离散峰值上界 (dBFS) | SHA-256 |
|---|---|---:|---:|---:|---|
| **v1.0** | `DT900PROX_Clear_v1.0_48k.wav` | -5.600 | -1.228 | +1.662 | `02f02fe685eedf152e5fe4e2eacadd2028b1624f90761f90dd1644b31dee695f` |
| **v1.1** | `DT900PROX_Clear_v1.1_48k.wav` | -5.600 | -1.243 | +1.473 | `46d1c17f4f3ea59e863491d666f8edf3693e166050aa2fa2129010fa0371b40d` |
| **Bypass** | `DT900PROX_Clear_AB_Bypass_48k.wav` | -5.600 | -5.600 | -5.600 | `7152160037fbc10ee8ebde6091a7de075a97ba5d35b229f88f9290596cc1334e` |

> **关于内置增益说明**：卷积文件在全频最大提升处（20 Hz）仍保留了超过 `1.2 dB` 的稳态数字余量，兼顾了现代高响度母带的防削波（及 Windows 音频引擎内置限幅器规避）与普通 PC 直推听古典大动态时的可用推力。日常播放**无需再手动叠加额外 Preamp**；如偶遇极度爆响的重低音电子乐，在 Equalizer APO 中临时加 `-1 dB` Preamp 即可。

### 4.2 实测数字频响对照表（以 1 kHz 归一化，单位：dB）

下表展示的是**滤波器自身的数字频响修正量**（262144 点 FFT，48 kHz），而非校准后的声学实测曲线。

| 频率 (Hz) | Clear v1.0 | Clear v1.1 | 差值 (v1.1 - v1.0) |
|---:|---:|---:|---:|
| 20 | +4.30 | +4.28 | -0.02 |
| 30 | +4.10 | +4.08 | -0.02 |
| 50 | +2.98 | +2.96 | -0.02 |
| 80 | +0.71 | +0.69 | -0.02 |
| 100 | -0.28 | -0.29 | -0.02 |
| 150 | -1.53 | -1.54 | -0.02 |
| 200 | -1.72 | -1.74 | -0.02 |
| 300 | -1.08 | -1.10 | -0.01 |
| 500 | -0.44 | -0.45 | -0.01 |
| 800 | -0.14 | -0.15 | -0.01 |
| 1000 | 0.00 | 0.00 | 0.00 |
| 1500 | +0.39 | +0.41 | +0.02 |
| 2000 | +0.64 | +0.69 | +0.05 |
| 3000 | +1.32 | +1.47 | +0.15 |
| 3500 | +1.72 | +1.95 | +0.23 |
| 4000 | +1.61 | +1.94 | +0.33 |
| 4500 | +0.26 | +0.70 | +0.44 |
| 5000 | -0.93 | -0.36 | +0.57 |
| 6300 | -3.10 | -2.24 | +0.86 |
| 6800 | -2.97 | -2.08 | +0.89 |
| 8000 | -1.62 | -0.86 | +0.76 |
| 10000 | -0.43 | -0.01 | +0.42 |
| 12000 | +0.04 | +0.25 | +0.22 |
| 16000 | +0.38 | +0.43 | +0.05 |
| 20000 | +0.46 | +0.46 | 0.00 |

---

## 五、部署与等增益 A/B 试听建议

### 5.1 使用卷积 WAV（Equalizer APO / foobar2000 等）
1. **匹配采样率**：卷积文件为 **48 kHz**，建议在 Windows 声音设备属性中将默认格式设为 48 kHz（或确认所用卷积器具备可靠的重采样处理）。
2. **关闭自动归一化**：在 foobar2000 Convolver 等插件中关闭“自动电平调整（Auto level adjust）”，以免覆盖文件内置的统一增益与余量。
3. **单一路径，避免重复校准**：不要同时开启多个 EQ 文件，也不要与官方 HEADPHONE LAB、Sonarworks 等校准插件串联。
4. **如需其他采样率**：若系统固定运行在 44.1 kHz / 96 kHz 等采样率，建议直接采用第三节的 PEQ 参数，或在目标采样率下按相同参数重新生成脉冲，不要简单修改 WAV 采样率头信息。

### 5.2 公平的等增益 A/B 对比方式
直接开启/关闭整个 EQ 会引入约 5.6 dB 的响度跳变，极易造成“声音越大越好听”的听觉错觉。推荐做法：
- 在 Equalizer APO 或播放器卷积器中，保持处理链始终启用，仅在 **`DT900PROX_Clear_AB_Bypass_48k.wav`** 与 **`v1.0` / `v1.1`** 之间切换；
- 试听重点可关注：大编制的低频下潜与清晰度、大提琴/人声中低频是否偏厚、长笛/弦乐高音区是否自然且不刺耳、以及长时间聆听的舒适度。

---

## 六、进阶参考：结合官方 HEADPHONE LAB 出厂个体数据的思路（可选）

beyerdynamic 官方的 **HEADPHONE LAB** 插件支持为部分型号（包含 DT 900 PRO X）按序列号拉取出厂生产实测数据（Factory Calibration）。如果你希望获取本机的出厂校准数据并尝试与 Clear 系列结合，可参考以下步骤与原则：

### 6.1 如何获取本机出厂校准文件（`HEADPHONE LAB.cfg`）
1. **下载与安装**：从拜亚动力官网下载免费的 **beyerdynamic HEADPHONE LAB** 并安装。注意它属于 **DAW 音频插件（VST3 / AU / AAX）**，目前没有独立客户端，安装后不会在桌面生成快捷方式（Windows 下 VST3 默认路径为 `C:\Program Files\Common Files\VST3\beyerdynamic\Headphone Lab.vst3`）。
2. **通过宿主加载**：使用任意支持 VST3 的宿主软件打开该插件（例如体积小巧的便携版 **REAPER**、免费开源的 **Audacity**、各类常见 DAW，或安装了 VST3 插件组件的 **foobar2000**）。
3. **联网拉取单机数据**：在插件左侧点击 `Select a Headphone` → `Add New Headphone`，选择 `DT 900 PRO X`，输入耳机**右侧（R）头梁内侧**标注的 6 位序列号，联网拉取完成后即可关闭宿主。
4. **定位本地缓存文件**：拉取成功后，插件会自动将数据写入本地配置文件供离线使用：
   - **Windows 默认路径**：`%APPDATA%\Beyerdynamic\HEADPHONE LAB.cfg`（在资源管理器地址栏直接输入 `%APPDATA%\Beyerdynamic` 回车即可直达，对应 `C:\Users\<用户名>\AppData\Roaming\Beyerdynamic\HEADPHONE LAB.cfg`）。
   - 该文件为 XML 封装 JSON，内部包含完整校准系数（`leftCoeffs` / `rightCoeffs`）与单机个体匹配系数（`leftRawCoeffs` / `rightRawCoeffs`、`leftDeviation` / `rightDeviation`），采用 JUCE `MemoryBlock` 自定义 Base64 格式存储。
   - **离线提取工具**：双击打开同目录下的 [`HEADPHONE_LAB_CFG_Extractor.html`](HEADPHONE_LAB_CFG_Extractor.html)（纯本地浏览器运行，零联网上传），将自己的 `HEADPHONE LAB.cfg` 拖入页面即可直接查看频响曲线，并一键导出 `.csv`、Equalizer APO `.txt`（支持仅左右声道匹配 / 仅个体对齐 / 完整校准）或 48 kHz 立体声 FIR `.wav`。

### 6.2 数据处理与结合原则
1. **不要直接串联官方完整校准**：官方完整校准同时包含“型号标准样机→官方监听目标（Studio Sound Profile）”与“单机个体→标准样机”两部分；将其直接与 Clear 叠加会造成双份目标曲线重复修正。
2. **分离个体偏差**：在幅频域中，将完整校准与单机个体匹配数据分离后，可单独获得你这副耳机相对于官方参考样机（Golden Sample）的**共有偏差**与**左右声道差分**。
3. **两种保守的应用方式**：
   - **仅做左右声道匹配**：保持 Clear 通用版的双声道平均频响不变，仅在有效频段（如 120 Hz–5 kHz 全权重，两端渐弱、12 kHz 以上归零）叠加左右声道差分，用于优化结像与左右平衡；
   - **保守部分共有修正**：若个体在低中频/中频相对参考样机存在明显偏离，可按频率给予保守的部分权重叠加，避免与原有调音产生过度去暖或声底变薄。
4. **隐私提示**：`HEADPHONE LAB.cfg` 及基于单机数据生成的个体化滤波器均包含序列号或仅对应特定单台耳机，**请仅限个人本地使用，切勿作为通用预设公开上传或分发**。

---

## 七、参考资料与适用说明

### 参考测量与技术文档
- [AutoEq / oratory1990 — Beyerdynamic DT 900 Pro X](https://github.com/jaakkopasanen/AutoEq/tree/master/results/oratory1990/over-ear/Beyerdynamic%20DT%20900%20Pro%20X)
- [RTINGS — Beyerdynamic DT 900 PRO X Review](https://www.rtings.com/headphones/reviews/beyerdynamic/dt-900-pro-x)
- [DIY-Audio-Heaven — DT 900 PRO X Measurements](https://diyaudioheaven.wordpress.com/measurements/brands-a-i/dt-900-pro-x/)
- [Sonarworks — DT 900 PRO X Studio Headphone Review](https://www.sonarworks.com/blog/reviews/beyerdynamic-dt-900-pro-x-studio-headphone-review)
- [Headphones.com EQ Repository (DT 900 PRO X 讨论)](https://forum.headphones.com/t/headphones-com-eq-repository-request-thread/23552?page=8)
- [beyerdynamic HEADPHONE LAB 官方说明](https://global.beyerdynamic.com/headphone-lab)
- [Equalizer APO Configuration Reference](https://sourceforge.net/p/equalizerapo/wiki/Configuration%20reference/)

### 适用说明
- 本项目为非官方的个人调音存档，不代表厂商监听标准，也并非某单一测量平台目标曲线的严格反演。
- 耳机实际听感会受到单元个体公差、耳罩压缩老化程度、头型佩戴贴合度以及个人听觉偏好的影响；推荐以 `v1.0` 或 `v1.1` 作为基准起点，结合第三节的 PEQ 参数按个人听感做 0.5–1.5 dB 级微调。
