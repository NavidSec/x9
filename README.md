
# 🛠 x9 - Advanced URL Parameter Fuzzer & Automation Tool

x9 is an advanced tool designed for automated URL collection, parameter extraction, fuzzed URL generation, and security scanning (such as XSS and other vulnerabilities).
It speeds up security testing with multiple strategies and parameter combinations, significantly improving accuracy.

---

## 🎯 Purpose

x9 is designed for penetration testing and web security, allowing you to:
- Automatically collect URLs.
- Extract target parameters.
- Generate fuzzed URLs.
- Automate security scans using tools like `fallparams` and `nuclei`.
- Simplify and accelerate security testing.

---

## 🚀 Key Features

- **Automatic URL gathering** from online sources (Wayback Machine, gau, etc.).
- **Dynamic parameter extraction** using fallparams.
- **Multiple URL generation strategies** (normal, ignore, combine, all).
- **Custom payloads and parameter lists**.
- **Parallel execution** for faster nuclei scans.
- **Silent mode** to reduce console output.
- **Filtering of non-fuzzable URLs and files** for improved efficiency.

---

## 📦 Installation & Requirements

x9 is written in Python 3 and requires several external tools.

### Requirements:
- `curl`
- `gau` (GetAllUrls)
- `fallparams` (for parameter extraction)
- `nuclei` (for vulnerability scanning)

### Installation:
```bash
git clone https://github.com/NavidSec/x9.git
cd x9
pip install -r requirements.txt
```

> Note: Ensure `gau`, `fallparams`, and `nuclei` are installed and in your system PATH.

---

## ⚙️ Usage

### Basic Run:
```bash
python3 x9/x9_full.py -u example.com
```

### Using a List of Domains:
```bash
python3 x9/x9_full.py -l targets.txt
```

### Specifying Parameters & Payloads:
```bash
python3 x9/x9_full.py -u example.com -p params.txt -vf payloads.txt
```

### Using a Specific Strategy:
```bash
python3 x9/x9_full.py -u example.com -gs combine -vs suffix
```

### Saving Output to File:
```bash
python3 x9/x9_full.py -u example.com -o output.txt
```

---

## 📌 Important Parameters

| Parameter       | Description |
|------------------|-------------|
| `-u`, `--url`   | Single target domain or URL |
| `-l`, `--list`  | File with list of domains/URLs |
| `-p`, `--parameters` | Parameter wordlist for fuzzing |
| `-c`, `--chunk` | Number of parameters per chunk |
| `-v`, `--value` | Payload values |
| `-f`, `--fallparams` | Enable dynamic parameter extraction |
| `-vf`, `--value_file` | File containing payloads |
| `-gs`, `--generate_strategy` | URL generation strategy |
| `-vs`, `--value_strategy` | Payload application method |
| `-o`, `--output` | Output file path |
| `-s`, `--silent` | Silent mode |
| `-np`, `--nuclei-parallel` | Number of parallel nuclei instances |
| `-nc`, `--nuclei-concurrency` | Concurrent requests per host |
| `-nr`, `--nuclei-rate-limit` | Max requests per second |

---

## 📚 Practical Example

```bash
python3 x9/x9_full.py     -u example.com     -p myparams.txt     -vf mypayloads.txt     -gs all     -vs suffix     -o fuzzed_urls.txt     -np 10     -nc 50     -nr 200
```
# 🤝 Contribution & Support

If this project is useful, give it a star ⭐ or contribute.
Submit Pull Requests or open Issues for ideas and suggestions.

---
