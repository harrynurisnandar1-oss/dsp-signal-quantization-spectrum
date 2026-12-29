# Pengolahan Kuantisasi Sinyal — Digital Signal Processing

> Making, combining, storing and analysing discrete-time signals in the frequency domain with NumPy and Matplotlib.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

**🇮🇩 Ringkasan:** Memisahkan sinyal lain yang tidak diperlukan dengan beberapa metode. Notebook ini membangkitkan dua sinyal sinus, menggabungkannya, menyimpannya ke file `.npz`, lalu menganalisis spektrum frekuensinya menggunakan transformasi (DFT/Z) untuk mengidentifikasi komponen sinyal.

---

## 📖 Overview

This project is a Digital Signal Processing (*Pengolahan Sinyal Digital*) exercise. It shows how to:

1. **Generate** two sampled sine signals at different frequencies and amplitudes.
2. **Combine** them into one composite signal.
3. **Store** the signals in a compressed NumPy archive (`.npz`) and load them again.
4. **Analyse** the composite signal in the frequency domain by computing its transform directly from the definition, which shows the separate frequency components that make up the signal.

## ⚙️ Signal Parameters

| Symbol  | Description                  | Value                  |
|---------|------------------------------|------------------------|
| `A`     | Base amplitude               | 1                      |
| `Fa`    | Analog (base) frequency      | 200 Hz                 |
| `Fs`    | Sampling frequency           | 3000 Hz                |
| `N`     | Number of samples            | `5 · Fs / Fa` = 75     |
| `tstep` | Sampling interval (time)     | `1 / Fs` ≈ 0.333 ms    |
| `fstep` | Frequency resolution         | `Fs / N` = 40 Hz       |

**Component signals**

- `sn1(t) = A · sin(2π · Fa · t)`: 200 Hz, amplitude 1
- `sn2(t) = 4A · sin(2π · 3Fa · t)`: 600 Hz, amplitude 4
- `snt(t) = sn1(t) + sn2(t)`: combined signal

## 🔄 Workflow

```
Generate sn1, sn2 ──► Combine (snt) ──► Plot in time domain
        │
        ▼
Save to sinyal_gabung.npz ──► Load back ──► Transform (DFT / Z) ──► Magnitude spectrum
```

| Step | Notebook section | Description |
|------|------------------|-------------|
| 1 | Imports | `numpy`, `matplotlib.pyplot`, `os` |
| 2 | Parameters | Amplitude, frequencies, sample count, time/frequency axes |
| 3 | Signal generation | Builds `sn1`, `sn2` and the combined `snt` |
| 4 | Time-domain plots | *Sinyal 1*, *Sinyal 2*, *Sinyal Tergabung* |
| 5 | Save | Writes `t`, `sn1`, `sn2`, `snt` to `sinyal_gabung.npz` |
| 6 | Load | Reads the combined signal back from the file |
| 7 | Transform | `X(f) = Σ x[n] · e^(−j2πf·t[n])` computed as a matrix product |
| 8 | Spectrum plot | Magnitude spectrum up to the Nyquist frequency (*Transformasi Z*) |

## 📁 Repository Structure

```
Pengolahan_Kuatisasi_Sinyal/
├── pengolahan_sinyal_digital.ipynb   # Main notebook: generation, storage & spectral analysis
├── sinyal_gabung.npz                 # Saved signals (t, sn1, sn2, snt)
├── requirements.txt                  # Python dependencies
├── LICENSE                           # MIT License
├── .gitignore
├── .gitattributes
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.11 (other recent 3.x versions should also work)
- pip

### Installation

```bash
git clone https://github.com/<your-username>/Pengolahan_Kuatisasi_Sinyal.git
cd Pengolahan_Kuatisasi_Sinyal

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### Run the notebook

```bash
jupyter notebook pengolahan_sinyal_digital.ipynb
```

> [!IMPORTANT]
> The notebook saves and loads the data file using a **hard-coded absolute Windows path** in the `save_path` variable:
>
> ```python
> save_path = 'D:\\kuliah\\smt 7\\Pengolahan Sinyal Digital\\UTS_SAMPLING\\Pengolahan_Kuatisasi_Sinyal'
> ```
>
> Before you run the notebook, change `save_path` to a folder on your machine (for example `'.'` to use the repository folder).

## 💾 Data File

`sinyal_gabung.npz` holds four arrays of 75 samples each:

| Key   | Description              |
|-------|--------------------------|
| `t`   | Time axis (seconds)      |
| `sn1` | Signal 1 (200 Hz)        |
| `sn2` | Signal 2 (600 Hz)        |
| `snt` | Combined signal          |

```python
import numpy as np

data = np.load("sinyal_gabung.npz")
t, snt = data["t"], data["snt"]
```

## 📊 Expected Results

- **Time domain:** the combined signal is a 600 Hz wave with a 200 Hz component added to it.
- **Frequency domain:** the magnitude spectrum shows two clear peaks:
  - **200 Hz**: from `sn1`
  - **600 Hz**: from `sn2`, about 4× higher, because its amplitude is 4×

Both frequencies are whole multiples of the 40 Hz resolution (`fstep`), so each peak falls exactly on one frequency bin and does not leak into the bins around it.

## 🛠️ Tech Stack

- [NumPy](https://numpy.org/): signal generation, transforms, `.npz` storage
- [Matplotlib](https://matplotlib.org/): plotting
- [Jupyter](https://jupyter.org/): interactive notebook

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## 👤 Author

Made as coursework for **Pengolahan Sinyal Digital** (Digital Signal Processing), Semester 7.
