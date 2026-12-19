# 口播配音 + BGM 混音（DashScope 复刻音色）

一段稿子 → 复刻音色的语音 → 和 BGM 混成 **−14 LUFS** 的成片。下面是这套素材的说明和完整接口用法，不依赖任何脚本，curl + ffmpeg 就能跑通。

## 一、仓库里有什么

`voice-bgm-demo/` 只放 BGM，现在有两条：

| 文件 | 规格 | 用途 | 直链 |
|---|---|---|---|
| `bgm-we-never-vibe-trimmed.mp3` | 147.80s · 44.1kHz 单声道 · 321kbps（含 512×512 封面） | **BGM**，《We Never（若如初见）Vibe 氛围版》·秋成，开头 2 秒已剪掉 | [bgm-we-never-vibe-trimmed.mp3](https://raw.githubusercontent.com/MuchenXu-7kh/image/main/voice-bgm-demo/bgm-we-never-vibe-trimmed.mp3) |
| `bgm-tides-of-time-trimmed.mp3` | 183.75s · 44.1kHz 单声道 · 192kbps | **BGM**，《Tides of Time》·TypeD（曲/编曲 TypeD），开头 1.43 秒静音已剪掉，尾部空白和录屏杂音已剪 | [bgm-tides-of-time-trimmed.mp3](https://raw.githubusercontent.com/MuchenXu-7kh/image/main/voice-bgm-demo/bgm-tides-of-time-trimmed.mp3) |

```bash
BASE=https://raw.githubusercontent.com/MuchenXu-7kh/image/main/voice-bgm-demo
curl -LO  $BASE/bgm-we-never-vibe-trimmed.mp3
curl -LO  $BASE/bgm-tides-of-time-trimmed.mp3
```

音色样本 `sample-voice-punv1.mp3`（26.25s · 44.1kHz 立体声 · 192kbps）和成品示例 `demo-vo-mg-1080x1920.mp4`（32.8s · 1080×1920 · 30fps · AAC 48kHz，实测 −14.2 LUFS / −1.1 dBFS）不属于 BGM，已从该目录移出，下文用法照旧。

> 本仓库只放素材，不含任何 API Key、token、voice_id 或账号信息。所有请求都从环境变量读 `DASHSCOPE_API_KEY`。

## 二、准备

- 阿里云百炼（DashScope）账号，开通语音合成
- 环境变量：`export DASHSCOPE_API_KEY=sk-xxxx`
- 工具：`curl`、`base64`、`ffmpeg`（带 `ebur128`、`alimiter`）
- 音色复刻属于**本人授权**场景：用别人的声音要先拿到书面同意

接口 Base：`https://dashscope.aliyuncs.com/api/v1`，鉴权头 `Authorization: Bearer $DASHSCOPE_API_KEY`。

## 三、三步跑通

### 第 1 步：入库音色（一次性，约 0.01 元/次）

把样本音频转成 base64 塞进 `url` 字段，`target_model` 决定这个音色绑在哪个模型上——**换模型必须重新入库**。

```bash
B64=$(base64 -w0 sample-voice-punv1.mp3)

curl -s https://dashscope.aliyuncs.com/api/v1/services/audio/tts/customization \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
        "model": "voice-enrollment",
        "input": {
          "action": "create_voice",
          "target_model": "qwen-audio-3.0-tts-flash",
          "prefix": "punv1",
          "url": "data:audio/mpeg;base64,'"$B64"'"
        }
      }'
```

返回里 `output.voice` 就是 voice_id，形如 `qwen-audio-3.0-tts-flash-punv1-<32位hash>`，存下来后面合成用。
`prefix` 自己起，只用来在控制台里区分音色。

### 第 2 步：合成语音

```bash
curl -s https://dashscope.aliyuncs.com/api/v1/services/audio/tts/SpeechSynthesizer \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
        "model": "qwen-audio-3.0-tts-flash",
        "input": {
          "text": "很多人口播做了三个月，播放量还卡在五百。问题不在设备，在开口的前三秒。",
          "voice": "qwen-audio-3.0-tts-flash-punv1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
          "language_type": "Chinese"
        },
        "parameters": {"format": "mp3", "sample_rate": 24000}
      }'
```

返回 `output.audio.url` 是一个 **http** 链接，下载前把协议换成 `https://`，否则部分网络环境直接 403：

```bash
URL=$(... | python3 -c "import sys,json;print(json.load(sys.stdin)['output']['audio']['url'].replace('http://','https://',1))")
curl -sL "$URL" -o vo.mp3
```

要点：

- 音色是**口语播报**腔，语速约 5.3 字/秒，比新闻腔快；要压语速就靠加标点断句，或分段合成再拼。
- `sample_rate` 给 24000 就够；要更高保真给 48000。
- 长稿建议按 80–120 字切段分别合成，再按段拼接，失败重试成本低。

### 第 3 步：混音（BGM 从头放，无侧链、无 loudnorm）

```bash
DUR=$(ffprobe -v error -show_entries format=duration -of csv=p=0 video.mp4)

ffmpeg -y -i video.mp4 -i vo.mp3 -i bgm-we-never-vibe-trimmed.mp3 \
  -filter_complex "\
[1:a]aresample=48000,aformat=channel_layouts=stereo,apad=whole_dur=${DUR}[vo];\
[2:a]atrim=0:${DUR},volume=0.45,afade=t=out:st=$(echo "$DUR-1.6"|bc):d=1.6[bg];\
[vo][bg]amix=inputs=2:duration=longest:normalize=0,volume=0.96,alimiter=limit=0.94[a]" \
  -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k -shortest out.mp4
```

参数含义（想微调就动这三个）：

| 参数 | 默认 | 说明 |
|---|---|---|
| BGM 音量 | `volume=0.45` | 口播清楚、BGM 有存在感的平衡点；人声偏吵就降到 0.35 |
| BGM 收尾淡出 | `afade d=1.6` | 结尾 1.6s 线性淡出，避免硬切 |
| 总线余量 | `volume=0.96` → `alimiter=limit=0.94` | 先留 4% 余量再限幅，峰值稳定在 −1 dBFS 左右 |

## 四、交付前必查

```bash
ffmpeg -i out.mp4 -filter_complex ebur128=peak=true -f null - 2>&1 | grep -E "I:|Peak:"
```

- 综合响度 `I` 落在 **−13.5 ~ −14.5 LUFS**（短视频平台的标准值）
- 真峰 `Peak` **≤ −1 dBFS**

不达标就只动 `volume=0.96` 这一档，别加 `loudnorm`（见下）。

## 五、踩过的坑

| 现象 | 原因 | 解法 |
|---|---|---|
| `Model not exist.` | 老的 `qwen3-tts-vc-*` / `qwen-tts-vc` 系列已于 2026-10-10 下线 | 换 `qwen-audio-3.0-tts-flash` 并重新入库音色 |
| 换了模型音色就报错 | 音色与 `target_model` 绑死 | 用新模型重新走第 1 步 |
| BGM 几乎听不见 | 用了 `sidechaincompress`，把 BGM 压到 −32 LUFS | 别用侧链，固定 `volume=0.45` |
| 混完听着"忽大忽小" | `loudnorm` 在做逐段增益 | 全程不用 `loudnorm`，只用 `alimiter` 保峰 |
| 成片比视频短 | VO 比片子短，`duration=first` 截断 | VO 先 `apad=whole_dur=<时长>`，混音用 `duration=longest` |
| 峰值顶到 0 dBFS | 限幅前没留余量 | 先 `volume=0.96` 再 `alimiter=limit=0.94` |
| 音色发闷、发平 | 复刻音色的固有特征 | 断句、加停顿标点；重要段落分段重合成 |

## 六、授权与使用

- `sample-voice-punv1.mp3` 是真人录音，音色复刻需**声音本人同意**；只做自有账号内容。
- `bgm-we-never-vibe-trimmed.mp3`、`bgm-tides-of-time-trimmed.mp3` 均为自行录屏剪辑的素材，公开传播/商用前请自行确认版权归属。
- 仓库里只有素材和说明，没有任何密钥、音色 ID 或账号信息。

## 七、可直接复制的提示词

> 你是口播配音执行助手。用 DashScope 的 `qwen-audio-3.0-tts-flash` 做声音复刻与合成：
> ① 先用音色样本 `sample-voice-punv1.mp3`（26.25s/44.1kHz 立体声）走 `POST /services/audio/tts/customization`，`action=create_voice`、`target_model=qwen-audio-3.0-tts-flash`，拿到 voice_id；
> ② 再调 `POST /services/audio/tts/SpeechSynthesizer`，`input.text` 放稿子、`input.voice` 放 voice_id、`format=mp3`、`sample_rate=24000`，返回的 http 音频链接改成 https 再下载；
> ③ 最后用 ffmpeg 从两条 BGM 里任选一条（`bgm-we-never-vibe-trimmed.mp3` 147.8s / `bgm-tides-of-time-trimmed.mp3` 183.75s，均已剪掉开头空白）以 `volume=0.45` 铺底、结尾 1.6s 淡出，口播 `apad=whole_dur=<成片时长>`，`amix=duration=longest:normalize=0`，总线 `volume=0.96` + `alimiter=limit=0.94`；
> ④ 交付前用 `ffmpeg -filter_complex ebur128` 校验，综合响度 −14±0.5 LUFS、真峰 ≤ −1 dBFS。
> 约束：不要用 sidechaincompress，不要用 loudnorm，密钥只从环境变量 `DASHSCOPE_API_KEY` 读取，不要写进任何文件或命令历史。
