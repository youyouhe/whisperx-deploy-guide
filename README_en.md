# 🚀 Ultimate WhisperX Deployment Guide (Ubuntu 20.04 / Linux Pitfall-Free)

**Environment**: Linux VPS / Local Server (Ubuntu 20.04+)
**Hardware**: NVIDIA GPU (4GB+ VRAM recommended)
**Core Strategy**: Pin PyTorch 2.5.1 and Transformers 4.46.1 to avoid compatibility disasters.

---

### 🛠 Step 1: Network Preconfiguration (VPS Essential)

If you're using an overseas VPS (AWS, GCP, DigitalOcean, etc.), execute these commands to prevent DNS resolution failures and IPv6 connection timeouts:

```bash
# 1. Configure stable DNS (Google & Cloudflare)
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null
echo "nameserver 1.1.1.1" | sudo tee -a /etc/resolv.conf > /dev/null

# 2. Temporarily disable IPv6 (prevents apt/pip from preferring IPv6 and hanging)
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
```

---

### 🐍 Step 2: Create Conda Environment & Install Basic Tools

```bash
# 1. Create environment (Python 3.10 has best compatibility)
conda create --name whisperx python=3.10 -y

# 2. Activate environment
conda activate whisperx

# 3. Install FFmpeg (required for audio processing) and unzip (for extraction)
sudo apt update && sudo apt install ffmpeg unzip wget -y
```

---

### 📦 Step 3: Install Core Libraries (CRITICAL)

**Execute in strict order. Ignore any red "dependency conflict" warnings.**

```bash
# 1. Install PyTorch 2.5.1 (Critical! Avoid Weights_only errors in 2.6+)
pip install torch==2.5.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cu121

# 2. Install WhisperX
pip install git+https://github.com/m-bain/whisperX.git

# 3. Downgrade Transformers (Critical! Fix safetensors error in Chinese alignment)
pip install transformers==4.46.1
```

---

### 📚 Step 4: Manual NLTK Data Installation

Automatic downloads usually fail. Download and extract manually:

```bash
# 1. Create NLTK data directory
mkdir -p ~/nltk_data/tokenizers
cd ~/nltk_data/tokenizers

# 2. Download and extract punkt_tab (required for forced alignment)
wget https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/tokenizers/punkt_tab.zip
unzip -o punkt_tab.zip

# 3. Download and extract punkt (just in case)
wget https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/tokenizers/punkt.zip
unzip -o punkt.zip

# 4. Return to home directory
cd ~
```

---

### 🔑 Step 5: Configure HuggingFace Access (Required for Speaker Diarization)

To use "speaker diarization" (distinguishing who is speaking), you must complete authentication:

1. **Accept Licenses**: Log in to HuggingFace and click **"Accept License"** at:
   - https://huggingface.co/pyannote/segmentation-3.0
   - https://huggingface.co/pyannote/speaker-diarization-3.1

2. **Get Token**: Create a `Read` permission token at https://huggingface.co/settings/tokens

---

### 🏃‍♂️ Step 6: Run Test

This is the proven stable command:

*   `<audio_file>`: Replace with your filename
*   `<HF_TOKEN>`: Replace with your HuggingFace Token (starts with `hf_`)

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

### ❓ Troubleshooting Quick Reference

| Error Keyword | Solution |
| :--- | :--- |
| `UnpicklingError: Weights only load failed` | Your Torch version is too new. **Re-run Step 3.1 to downgrade.** |
| `ValueError: ... safetensors ...` | Your Transformers version is too new. **Re-run Step 3.3 to downgrade.** |
| `LookupError: Resource punkt_tab not found` | NLTK not installed correctly. **Re-run Step 4.** |
| `ValueError: Requested float16 ...` | GPU doesn't support half precision or using CPU. **Add `--compute_type int8` to command.** |
| `Could not download ... pipeline` | Token not provided, or **you didn't click "Accept" on HuggingFace.** |

---

**Happy Transcribing! 🎉**

---

[中文版](README.md) | English
