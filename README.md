# 🖥️ Win98Bench
 
A single-prompt benchmark that challenges small AI models to build a working **Windows 98–style browser OS** in one HTML file.
 
It's a good stress test for small and heavily quantized models because it checks several things at once: following a multi-part spec, writing HTML/CSS/JS that works together, and sticking with a long generation until it is complete.
 
---
 
## 📝 The Prompt
 
```text
Using html, css and js (all contents in one html file) generate a browser OS with windows 98 style and the following features 1.start menu 2.Ability to change wallpaper 3.about(about pc) 4.notes 5.calculator
```
 
---
 
## ⚙️ Test Settings
 
Use the same settings for every run so results can be compared.
 
| Setting | Value |
|---------|-------|
| Context size | 128k |
| KV cache quantization | Q8_0 |
| Speculative decoding | None |
| Thinking budget | Max |
| Sampling | Official recommended settings for each model |
 
---
 
## 📊 Live Results
 
Click a link to open the generated page and try it yourself.
 
### Inkling2 Mini
 
| Source | Quant | Size | Result |
|--------|-------|------|--------|
| unsloth | Q2_K_XL | 9.14 GB | [Open](https://win98bench.vercel.app/results/inkling2-unsloth-q2xl-max.html) |
| bartowski | IQ2_XXS | 10.3 GB | [Open](https://win98bench.vercel.app/results/inkling2-bartowski-iq2xxs-max.html) |
| unsloth | IQ3_XXS | 11.7 GB | [Open](https://win98bench.vercel.app/results/inkling2-unsloth-iq3xxs-max.html) |
| atomic | IQ3_XXS | 12.6 GB | [Open](https://win98bench.vercel.app/results/inkling2-atomic-iq3xxs-max.html) |
 
### Qwen4 35B-A3B
 
| Source | Quant | Size | Engram | Result |
|--------|-------|------|--------|--------|
| Qwencloud website | n/a (hosted) | n/a | n/a | [Open](https://win98bench.vercel.app/results/qwen4b35-qwencloud-max.html) |
| unsloth | IQ2_XS | 13 GB | IQ4_NL (11.5 GB) | [Open](https://win98bench.vercel.app/results/qwen4b35-unsloth-iq2xs-max.html) |
| unsloth | Q3_K_XL | 19.4 GB | IQ4_NL (11.5 GB) | [Open](https://win98bench.vercel.app/results/qwen4b35-unsloth-q3kxl-max.html) |
| unsloth | Q5_K_S | 25.9 GB | IQ4_NL (11.5 GB) | [Open](https://win98bench.vercel.app/results/qwen4b35-unsloth-q5ks-max.html) |
 
---
 
## 🤝 Share Your Results
 
Tried it on another model or quant? Share your results!
 
