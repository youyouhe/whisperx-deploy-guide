# 🚀 WhisperX 终极部署指南 (Ubuntu 20.04 / Linux 避坑版)

**适用环境**：Linux VPS / 本地服务器 (Ubuntu 20.04+)
**硬件要求**：NVIDIA 显卡 (建议显存 >= 4GB)
**核心策略**：强制锁定 PyTorch 2.5.1 和 Transformers 4.46.1，避开最新版本的兼容性灾难。

---

### 🛠 第一步：网络预处理 (VPS 必做)

如果你身在国外 VPS（如 AWS, GCP, DigitalOcean），为防止 DNS 解析失败或 IPv6 连接超时，请先执行：

```bash
# 1. 强制配置稳定的 DNS (Google & Cloudflare)
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null
echo "nameserver 1.1.1.1" | sudo tee -a /etc/resolv.conf > /dev/null

# 2. 临时禁用 IPv6 (防止 apt/pip 优先走 IPv6 导致卡死)
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
```

---

### 🐍 第二步：创建 Conda 环境 & 安装基础工具

```bash
# 1. 创建环境 (Python 3.10 兼容性最好)
conda create --name whisperx python=3.10 -y

# 2. 激活环境
conda activate whisperx

# 3. 安装 FFmpeg (音频处理必须) 和 unzip (解压用)
sudo apt update && sudo apt install ffmpeg unzip wget -y
```

---

### 📦 第三步：安装核心库 (关键步骤)

**请严格按照以下顺序执行，忽略过程中出现的红色"依赖冲突"警告。**

```bash
# 1. 安装 PyTorch 2.5.1 (关键！避开 2.6+ 的 Weights_only 报错)
pip install torch==2.5.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cu121

# 2. 安装 WhisperX 本体
pip install git+https://github.com/m-bain/whisperX.git

# 3. 降级 Transformers (关键！修复中文对齐时的 safetensors 报错)
pip install transformers==4.46.1
```

---

### 📚 第四步：手动安装 NLTK 数据包

程序自动下载通常会失败，我们直接手动下载并解压。

```bash
# 1. 创建 NLTK 数据目录
mkdir -p ~/nltk_data/tokenizers
cd ~/nltk_data/tokenizers

# 2. 下载并解压 punkt_tab (强制对齐必须)
wget https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/tokenizers/punkt_tab.zip
unzip -o punkt_tab.zip

# 3. 下载并解压 punkt (以防万一)
wget https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/tokenizers/punkt.zip
unzip -o punkt.zip

# 4. 回到主目录
cd ~
```

---

### 🔑 第五步：配置 Hugging Face 权限 (区分说话人必须)

如果要使用"区分谁在说话"的功能，必须完成鉴权：

1. **签署协议**：登录 Hugging Face 官网，分别访问以下两个链接并点击 **"Accept License"**：
   - https://huggingface.co/pyannote/segmentation-3.0
   - https://huggingface.co/pyannote/speaker-diarization-3.1

2. **获取 Token**：在 https://huggingface.co/settings/tokens 创建一个 `Read` 权限的 Token。

---

### 🏃‍♂️ 第六步：运行测试

这是经过验证最稳健的运行命令：

*   `<音频文件>`: 替换为你的文件名。
*   `<HF_TOKEN>`: 替换为你的 Hugging Face Token (以 `hf_` 开头)。

```bash
whisperx test.wav \
  --model large-v2 \
  --language zh \
  --diarize \
  --output_dir ./output \
  --compute_type int8 \
  --hf_token hf_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

---

### ❓ 常见问题速查

| 报错关键词 | 解决方案 |
| :--- | :--- |
| `UnpicklingError: Weights only load failed` | 你的 Torch 版本太新。**执行第三步的第1条命令降级。** |
| `ValueError: ... safetensors ...` | 你的 Transformers 版本太新。**执行第三步的第3条命令降级。** |
| `LookupError: Resource punkt_tab not found` | NLTK 没装好。**重新执行第四步。** |
| `ValueError: Requested float16 ...` | 显卡不支持半精度或在用 CPU。**命令中加 `--compute_type int8`。** |
| `Could not download ... pipeline` | Token 没填，或者**没在 HuggingFace 官网上点那两个 Accept 按钮。** |

---

**Happy Transcribing! 🎉**

---

中文版 | [English](README_en.md)
