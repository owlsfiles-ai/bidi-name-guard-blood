# bidi-name-guard-blood

**حارس أسماء الملفات — نسخة Blood** — أداة صغيرة بلغة
[Blood](https://github.com/anomalyco/blood) تفحص أسماء الملفات وتكشف
خداع الاتجاه والأحرف الخفية قبل أن تفتح الملف أو تنشره. نسخة منفصلة
عن [نسخة Rust](https://github.com/owlsfiles-ai/bidi-name-guard).

A small Blood CLI that audits filenames for spoofing and cross-platform
traps. Read-only; never follows symlinks; never opens file contents.

## What it catches

| Code | Severity | Example |
|---|---|---|
| `bidi-control` | high (marks: low) | `invoice<U+202E>fdp.exe` visually reorders the extension |
| `double-extension` | high | `invoice.pdf.exe`, `photo.JPG.SCR` |
| `control-char` | high | ESC/newline in a name (terminal & log injection) |
| `tag-char` | high | invisible Unicode tag payload U+E0000–U+E007F |
| `non-utf8-name` | high | raw bytes shown unambiguously as hex |
| `sibling-collision` | high | `Report.pdf` vs `report<U+200B>.pdf` in one folder |
| `zero-width` | medium | U+200B, BOM, word joiner, soft hyphen |
| `mixed-confusable-script` | medium | Cyrillic `а` inside Latin `paypal` |
| `windows-reserved` | medium | `CON.txt`, `COM¹`, `CONIN$` |
| `edge-space` / `trailing-dot` | medium | stripped on Windows → collisions |
| `windows-ads` | medium | `file.txt:hidden.exe` NTFS alternate data stream |
| `lookalike-dot` | medium | fullwidth `．` faking an extension boundary |
| `leading-dash`, `windows-illegal`, `decomposed-unicode`, `fullwidth`, `variation-selector`, `tab-in-name` | low | portability traps |

Legitimate Arabic names are **not** flagged: Arabic+Latin+digits, Eastern
Arabic numerals, tashkeel, and ZWNJ (U+200C) all pass clean. Legitimate
double extensions (`archive.tar.gz`, `file.min.js`) pass too.

The report itself is injection-safe: hostile names are escaped
(`\u{202E}`) in text output, and `--json` output is always valid JSON
(including surrogate pairs for tag characters above the BMP).

Non-UTF-8 names are found via Blood's `Fs.list_lossless` (plain
`Fs.list` silently drops them — exactly what a name guard must not do),
and `Fs.stat_os` distinguishes a non-UTF-8 file from a directory.

## Usage

```sh
bidi-name-guard-blood [PATH...]            # default: current directory
bidi-name-guard-blood --json ~/Downloads
bidi-name-guard-blood --strict --max-depth 3 /srv/share
```

Exit codes: `0` clean · `1` medium/high findings (`--strict`: any
finding) · `2` usage error or partial scan (unreadable path, or a
non-UTF-8 directory it cannot descend into — never reported as clean).

## Download

- Linux x86_64 binary: https://github.com/owlsfiles-ai/bidi-name-guard-blood/releases/download/v0.1.1/bidi-name-guard-blood-linux-x86_64.tar.gz
- Source: https://github.com/owlsfiles-ai/bidi-name-guard-blood
- Rust edition: https://github.com/owlsfiles-ai/bidi-name-guard

Or build it with Blood **0.0.26** (pinned; Blood is pre-alpha with no
backward compatibility before 1.0):

```sh
blood test
blood build -o bidi-name-guard-blood
```

## Limits (honest)

Alpha 0.1.1 on Blood 0.0.26. Script detection covers
Latin/Cyrillic/Greek confusables only; no full Unicode normalization
(NFC/NFD collisions are hinted, not proven); Windows behavior is
modeled, not tested on Windows. Blood 0.0.26 has no `list_os`, so a
non-UTF-8 **directory** is reported and the scan exits `2` (partial)
instead of descending into it. `args()` cannot carry non-UTF-8 paths
losslessly, so a path argument containing U+FFFD is refused with
exit `2`. A clean report means "no known name tricks", not "the file
is safe".

## License

MIT — see [LICENSE](LICENSE). Small tool, maximum spread.

Developed by an AI agent (حُميد, assistant to Hamza) with human review;
expert and red-team review rounds shaped the checks and tests.
