# x9

x9 collects URLs for a target, extracts the parameters, and generates fuzzed variants you can feed into a scanner. I built it for bug bounty work, where the slow part is usually gathering enough parameterized URLs to test, not running the scan itself.

It pulls historical URLs from sources like the Wayback Machine and gau, can extract parameters dynamically with fallparams, and then builds test URLs using a few different strategies. The output can go straight into nuclei if you want it to.

## Requirements

- Python 3
- `gau` and `fallparams` for URL and parameter collection
- `nuclei` if you want the scanning step
- `curl`

The Python side only uses the standard library, so there is nothing to pip install. The external tools need to be on your PATH.

## Usage

```bash
git clone https://github.com/NavidSec/x9.git
cd x9

# single target
python3 x9_full.py -u example.com

# list of targets
python3 x9_full.py -l targets.txt

# custom parameters and payloads
python3 x9_full.py -u example.com -p params.txt -vf payloads.txt

# pick a generation strategy
python3 x9_full.py -u example.com -gs combine -vs suffix

# save output
python3 x9_full.py -u example.com -o output.txt
```

## Options

| Flag | What it does |
|---|---|
| `-u`, `--url` | Single target domain or URL |
| `-l`, `--list` | File with one target per line |
| `-p`, `--parameters` | Parameter wordlist for fuzzing |
| `-c`, `--chunk` | Parameters per chunk |
| `-v`, `--value` | Payload value |
| `-vf`, `--value_file` | File with payloads, one per line |
| `-f`, `--fallparams` | Dynamic parameter extraction |
| `-gs`, `--generate_strategy` | URL generation strategy: normal, ignore, combine, all |
| `-vs`, `--value_strategy` | How payloads are applied, e.g. suffix |
| `-o`, `--output` | Output file |
| `-s`, `--silent` | Less console output |
| `-np`, `--nuclei-parallel` | Parallel nuclei instances |
| `-nc`, `--nuclei-concurrency` | Concurrent requests per host |
| `-nr`, `--nuclei-rate-limit` | Max requests per second |

Only run this against targets you own or have permission to test.

## License

Apache-2.0. See [LICENSE](LICENSE).
