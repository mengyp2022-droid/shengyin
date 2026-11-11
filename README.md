# 声音模型备份

本仓库备份三个 VoxCPM2 声音模型。大文件放在 **Releases**（每个声音一个），仓库里只放参考录音、配置、校验和说明。

| 声音 | Release | 内容 | 本机状态 |
| --- | --- | --- | --- |
| 男1（male_personal，原来的个人声音） | `male1` | 250 步、750 步 Q8 本地模型；250/500/750 步 LoRA | 本机保留在用 |
| 女1（female_yan，阎视频女声） | `female1` | 250 步、750 步 Q8 本地模型；250/750 步 LoRA | 本机保留在用 |
| 女2（female_2） | `female2` | 750 步 Q8 本地模型；250/750 步 LoRA | **本机已删除，只剩这里的备份** |

## 文件说明

每个 Q8 本地模型由两个文件组成，必须成对使用：

- `<声音>-<步数>-BaseLM-Q8_0.gguf`：原名 `VoxCPM2-BaseLM-Q8_0.gguf`
- `<声音>-<步数>-Acoustic-F16.gguf`：原名 `VoxCPM2-Acoustic-F16.gguf`（已带上该声音的适配，不能和别的声音混用）

`<声音>-lora-<步数>.safetensors` 是训练出来的 LoRA 适配器（原名 `lora_weights.safetensors`）。对应的 `lora_config.json`、`training_state.json` 在仓库的 `<声音>/lora/<步数>/` 目录里。用 LoRA 加 VoxCPM2 底模，可以重新合并、转换出 Q8 模型。

生成时要用的参考录音和文字在 `<声音>/reference/`。

`manifest.json` 记录每个文件的大小、SHA-256 和在本机原来的位置，`SHA256SUMS` 可以用来校验下载的文件。

## 下载与校验

```bash
gh repo clone mengyp2022-droid/shengyin && cd shengyin
gh release download female1 -D release
cd release && grep -F "$(ls)" ../SHA256SUMS | shasum -a 256 -c
```

把 `male1` 换成 `female1` 或 `female2`，就能下载对应的声音。

## 使用

运行时：[tc-mb/llama.cpp-omni](https://github.com/tc-mb/llama.cpp-omni)，提交 `873056743b74e1a4ce5dcf7290e2298428e214db`，可执行文件 `build/bin/voxcpm2-cli`。

```bash
voxcpm2-cli -t "要读的文字" -o out.wav \
  --prompt-wav female1/reference/参考音频.wav --prompt-text "<参考文本.json 里的 text>" \
  --seed 42 --timesteps 10 --cfg 2.0 --temperature 1.0 --steps 1500 \
  female1-250-BaseLM-Q8_0.gguf female1-250-Acoustic-F16.gguf
```

底模：[openbmb/VoxCPM2](https://huggingface.co/openbmb/VoxCPM2)，revision `32279effe8c19989596f05d353d1447f51d9e915`。上游许可见 `BASE_MODEL_LICENSE`（Apache-2.0）。

这些声音模型只用于本人授权的声音合成，请尊重声音主体的权益。
