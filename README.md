# tiktoken

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency BPE tokenizer compatible with OpenAI `cl100k_base` (GPT-4 / text-embedding-3) and `o200k_base` (GPT-4o / o1 / o3) pre-tokenizer rules, with an O(N log N) merge engine, special-token safety policies, and standard `.tiktoken` / compact `.ltok` vocabulary loading.

## Features

- **100% Pure Lin**: zero third-party dependencies, zero `std.ffi` / `@Extern` / `@Link`, works on all targets (including `wasm32` / `js`).
- **Standard Vocabulary Formats**:
  - `.tiktoken` text lines (`<base64_token> <rank>`) via `BpeEncoder.FromTiktokenBytes` / `@When(BuildTarget.HAS_FS) BpeEncoder.FromTiktokenFile`.
  - Compact `.ltok` binary cache via `ToLtokBytes`, `BpeEncoder.FromLtokBytes`, `BpeEncoder.FromLtokFile` (magic `LTOK`, version 1, little-endian).
  - Built-in deterministic 4096-entry `PresetMini()` (256 single bytes + high-frequency ASCII/UTF-8 roots + ASCII bigrams) for offline tests and benchmarks.
- **Official Configs**: `Cl100kConfig()` / `O200kConfig()` provide pre-tokenizer rules and official special-token tables (`<|endoftext|>`, `<|fim_prefix|>`, `<|fim_middle|>`, `<|fim_suffix|>`, `<|endofprompt|>`).
- **O(N log N) Architecture**:
  - Flat open-addressing hash table (`EncodeView` with 25% load factor and `256×256` O(1) single-byte pair lookup table) and flat `flatBytes` + `TokenMeta` buffer for single-allocation O(1) token decode.
  - `@NoGC` linear pre-tokenizer state machine with UTF-8 decoding, CJK/kana/Hangul fast path, and `.rodata` `Slice` Unicode Letter/Number range tables (Latin, Greek, Cyrillic, CJK, kana, Hangul, Arabic, Unicode digits), contractions (`'s`/`'t`/`'re`/`'ve`/`'m`/`'ll`/`'d`), 1-3 digit grouping, and newline/whitespace splitting. Strict O(N), no regex and no ReDoS.
  - Per-piece BPE: 1-byte and 2-byte fast paths; tiny (`<= 16` bytes) and short (`<= 64` bytes) pieces use compact stack-array linear min-pair merges with cached pair ranks; long pieces (`> 64` bytes) use a flat doubly-linked list (`prev`/`next`/`tokRank`/`pairRank`, initialized via `SetLen` + `fixed` slice writes) plus a 4-ary min-heap with lazy invalidation and O(1) pair-rank validation.
- **Special-Token Safety**:
  - `DisallowAll` is the default policy (`Encode` rejects configured special tokens such as `<|endoftext|>` with `.DisallowedSpecialToken`, defending against prompt injection).
  - `AllowSet(List[String])` permits only listed special tokens and rejects all other configured ones.
  - `EncodeAsOrdinary` treats every byte as ordinary text.
  - Flat adjacency-list special-token trie scans input in O(input bytes) and finds the longest match.
- **Budgets (`TiktokenLimits.Default()`)**:
  - `maxInputBytes = 16 MiB`, `maxVocabEntries = 500_000`, `maxTokenLength = 4096`, `maxOutputTokens = 4_000_000`, all checked before allocation/growth.
- **Structured Errors**: `TiktokenError { kind: TiktokenErrorKind; message: String }` with `.InvalidVocab`, `.DisallowedSpecialToken`, `.UnknownTokenId`, `.InvalidUtf8`, `.LimitExceeded`.

## Installation

```toml
[dependencies]
"lin-community/tiktoken" = "0.1.6"
```

```bash
lin fetch
```

Requires Lin `>=0.22.0`.

## Quick Start

```lin
import tiktoken

pub fun Main() {
	let enc = match tiktoken.PresetMini() {
		.Ok(e) => e
		.Err(e) => panic(e.ToString())
	}

	let toks = match enc.EncodeOrdinary("Hello, 你好世界! 😀 1234567") {
		.Ok(t) => t
		.Err(e) => panic(e.ToString())
	}
	Println("tokens=" + toks.Len().ToString())

	let text = match enc.Decode(toks) {
		.Ok(s) => s
		.Err(e) => panic(e.ToString())
	}
	Println(text)

	// Default Encode rejects special tokens in untrusted input:
	match enc.Encode("hello <|endoftext|>") {
		.Ok(_) => Println("unexpected")
		.Err(e) => Println("blocked: " + e.ToString())
	}
}
```

## API Overview

| API | Description |
| :--- | :--- |
| `PresetMini()` / `PresetMiniWith(kind, specials)` / `PresetMiniWithConfig(cfg)` / `PresetMiniWithLimits(limits)` | Build the deterministic 4096-entry offline preset encoder. |
| `Cl100kConfig()` / `O200kConfig()` | Pre-tokenizer rule set + official special-token table. |
| `BpeEncoder.FromTiktokenBytes(data, specialTokens, kind)` / `FromTiktokenBytesWithLimits` | Parse standard `.tiktoken` text bytes. |
| `BpeEncoder.FromTiktokenFile(path, specialTokens, kind)` / `WithLimits` (`@When(BuildTarget.HAS_FS)`) | Load `.tiktoken` from disk. |
| `BpeEncoder.FromLtokBytes` / `FromLtokFile` / `ToLtokBytes` | Compact `.ltok` binary cache load/save. |
| `Encode(text)` | Default `DisallowAll` encode. |
| `EncodeOrdinary(text)` / `EncodeOrdinaryBytes(data)` | Encode all bytes as ordinary text (no special scanning). |
| `EncodeWithSpecial(text, mode)` / `EncodeWithSpecialBytes(data, mode)` | Encode with explicit `SpecialTokenMode`. |
| `DecodeBytes(tokens)` / `Decode(tokens)` / `DecodeBytesSlice` / `DecodeSlice` | Byte-exact decode / strict UTF-8 string decode (with zero-copy `Slice[U32]` variants). |
| `CountTokens(text)` / `CountTokensOrdinary(text)` | Token count under default / ordinary policy. |
| `TruncateToMaxTokens(text, maxTokens)` | Token truncation that never splits a UTF-8 code point. |
| `TokenRank` / `TokenRankString` / `PairRank` / `TokenBytes` | Vocabulary lookup helpers. |
| `NextPieceEnd` / `PreTokenizeSpansInto` / `PreTokenizeToStrings` / `PreTokenizeCount` | Pre-tokenizer building blocks and inspection helpers. |
| `TiktokenLimits.Default()` | Default safety budgets. |

## Performance Baselines

Measured on `tiktoken 0.1.6` with official Lin `0.22.0` (`aarch64-macos`) using the deterministic built-in 4096-entry `PresetMini` vocabulary:

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

| Benchmark | Median | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchPreTokenize64KB` | 704.1 µs | 88.8 MB/s | 0 B | 0 |
| `BenchEncode64KBText` | 3.3 ms | 18.7 MB/s | 258.2 KB | 12 |
| `BenchDecode16kTokens` | 301.4 µs | 66.0 MB/s | 20.4 KB | 2 |
| `BenchEncode100kRepeatedBytes` | 21.3 ms | 4.5 MB/s | 2.5 MB | 12 |

- `BenchPreTokenize64KB` runs the allocation-free `@NoGC` pre-tokenizer over a 64 KiB mixed English/CJK/Japanese/emoji/digits buffer.
- `BenchEncode64KBText` rotates diverse text segments; `PresetMini` is a compact 4096-entry offline vocabulary, so it emits more tokens (and performs fewer merges) than a full 100k/200k production vocabulary. The O(N log N) scaling invariant is covered by `TestScalingBpe10kVs100kRepeatedBytes` (`t(100k) / t(10k) <= 20`).
- `BenchEncode100kRepeatedBytes` is an honest worst-case long-piece heap workload (no repeated-byte shortcut).
- All budgets and safety checks remain active in benchmarks.

## Testing & Benchmarks

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

Test coverage includes byte-exact roundtrips (ASCII / Chinese / Japanese / emoji / random bytes), `cl100k` and `o200k` pre-tokenizer rule vectors, `CountTokens == Encode.Len`, UTF-8-safe truncation, **differential testing** (`TestDiffHeapBpeVsNaiveRef`: 300 pieces of length 1..256 against a naive scan-and-merge reference), malformed `.tiktoken` / `.ltok` rejection, limit boundaries, unknown token IDs, special-token policies, 10k vs 100k O(N log N) scaling, 1 MiB mixed-Unicode stress roundtrip, and an 8-coroutine shared-encoder `--race` stress test.

## Known Limitations

- **PresetMini is not a production vocabulary**: it is a deterministic 4096-entry offline preset for tests and benchmarks. For real OpenAI token IDs, load the official `cl100k_base` / `o200k_base` `.tiktoken` file (or an `.ltok` cache converted from it).
- **Vocabulary completeness**: like upstream tiktoken, every byte value `0..255` must have a single-byte token entry in the loaded vocabulary (otherwise loading fails with `.InvalidVocab`).
- **Unicode classification tables**: the pre-tokenizer uses curated `.rodata` range tables covering Latin, Greek, Cyrillic, CJK, kana, Hangul, Arabic, Hebrew, Indic scripts, and Unicode digits; it is not a full Unicode property database, so rare scripts or combining marks may group differently from PCRE `\p{L}` / `\p{N}`.
- **`o200k` case nuance**: letter runs and optional contraction suffixes are grouped algorithmically; edge cases involving Unicode titlecase/modifier letters may differ slightly from the exact upstream PCRE pattern.
- **Strict decode**: `Decode` returns `.InvalidUtf8` for malformed UTF-8; use `DecodeBytes` for arbitrary byte-exact decoding.
- **Truncation policy**: `TruncateToMaxTokens` encodes under the default `DisallowAll` policy and removes a trailing incomplete UTF-8 code point after cutting at the token boundary.
- **Special-token matching**: only configured special-token strings are recognized; unknown `<|...|>` text is encoded as ordinary text. `.ltok` validates magic/version/flags/lengths/ranks/duplicates but has no checksum.

## License

Apache-2.0. See [LICENSE](LICENSE).
