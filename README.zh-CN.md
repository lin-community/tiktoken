# tiktoken

[English](README.md) | 简体中文

纯 Lin、零第三方依赖的 BPE 分词器，算法上兼容 OpenAI `cl100k_base`（GPT-4 / text-embedding-3）与 `o200k_base`（GPT-4o / o1 / o3）预分词规则，内置 O(N log N) 归并引擎、特殊 token 安全策略，以及标准 `.tiktoken` 文本格式与紧凑 `.ltok` 二进制缓存加载。

## 特性

- **100% 纯 Lin**：零第三方依赖、零 `std.ffi` / `@Extern` / `@Link`，支持全目标（含 `wasm32` / `js`）。
- **标准词表格式**：
  - `.tiktoken` 文本行（`<base64_token> <rank>`）：`BpeEncoder.FromTiktokenBytes` / `@When(BuildTarget.HAS_FS) BpeEncoder.FromTiktokenFile`。
  - 紧凑 `.ltok` 二进制缓存：`ToLtokBytes`、`BpeEncoder.FromLtokBytes`、`BpeEncoder.FromLtokFile`（magic `LTOK`，版本 1，小端序）。
  - 内置确定性 4096 词项 `PresetMini()`（256 单字节 + 高频 ASCII/UTF-8 词根 + ASCII 二元组），用于离线测试与基准。
- **官方配置**：`Cl100kConfig()` / `O200kConfig()` 提供预分词规则与官方特殊 token 表（`<|endoftext|>`、`<|fim_prefix|>`、`<|fim_middle|>`、`<|fim_suffix|>`、`<|endofprompt|>`）。
- **O(N log N) 架构**：
  - 开放定址扁平哈希表（`EncodeView`，25% 负载因子 + `256×256` O(1) 单字节对查找表）与扁平 `flatBytes` + `TokenMeta` 缓冲区，支持单次分配 O(1) 解码。
  - `@NoGC` 线性预分词状态机：内置 UTF-8 解码、CJK/假名/谚文快路径与 `.rodata` `Slice` Unicode 字母/数字区间表（覆盖拉丁、希腊、西里尔、CJK、假名、谚文、阿拉伯、Unicode 数字），支持缩写 `'s`/`'t`/`'re`/`'ve`/`'m`/`'ll`/`'d`、1~3 位数字分组与换行/空白边界；严格 O(N)，无正则、无 ReDoS。
  - 单 piece BPE：单字节与双字节快路径；极短（`<= 16` 字节）与短 piece（`<= 64` 字节）使用栈数组紧凑线性最小对归并并缓存相邻对 rank；长 piece（`> 64` 字节）使用扁平双向链表（`prev`/`next`/`tokRank`/`pairRank`，通过 `SetLen` 与 `fixed` 初始化）+ 4 叉最小堆惰性失效，并以 O(1) 校验对 rank。
- **特殊 token 安全策略**：
  - 默认 `DisallowAll`：`Encode` 遇到已配置特殊 token（如 `<|endoftext|>`）返回 `.DisallowedSpecialToken`，防 Prompt Injection。
  - `AllowSet(List[String])`：仅放行列出的特殊 token，其余配置项仍拒收。
  - `EncodeAsOrdinary`：全部按普通字节编码。
  - 扁平邻接表特殊 token Trie 线性扫描输入并匹配最长前缀。
- **预算上限（`TiktokenLimits.Default()`）**：
  - `maxInputBytes = 16 MiB`、`maxVocabEntries = 500_000`、`maxTokenLength = 4096`、`maxOutputTokens = 4_000_000`，均在分配/扩张前检查。
- **统一结构化错误**：`TiktokenError { kind: TiktokenErrorKind; message: String }`，包含 `.InvalidVocab`、`.DisallowedSpecialToken`、`.UnknownTokenId`、`.InvalidUtf8`、`.LimitExceeded`。

## 安装

```toml
[dependencies]
"lin-community/tiktoken" = "0.1.6"
```

```bash
lin fetch
```

要求 Lin `>=0.22.0`。

## 快速开始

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

	// 默认 Encode 拒绝不可信输入中的特殊 token：
	match enc.Encode("hello <|endoftext|>") {
		.Ok(_) => Println("unexpected")
		.Err(e) => Println("blocked: " + e.ToString())
	}
}
```

## API 一览

| API | 说明 |
| :--- | :--- |
| `PresetMini()` / `PresetMiniWith(kind, specials)` / `PresetMiniWithConfig(cfg)` / `PresetMiniWithLimits(limits)` | 构建确定性 4096 词项离线预设编码器。 |
| `Cl100kConfig()` / `O200kConfig()` | 预分词规则集 + 官方特殊 token 表。 |
| `BpeEncoder.FromTiktokenBytes(data, specialTokens, kind)` / `FromTiktokenBytesWithLimits` | 解析标准 `.tiktoken` 文本字节。 |
| `BpeEncoder.FromTiktokenFile(path, specialTokens, kind)` / `WithLimits`（`@When(BuildTarget.HAS_FS)`） | 从磁盘加载 `.tiktoken`。 |
| `BpeEncoder.FromLtokBytes` / `FromLtokFile` / `ToLtokBytes` | 紧凑 `.ltok` 二进制缓存读写。 |
| `Encode(text)` | 默认 `DisallowAll` 策略编码。 |
| `EncodeOrdinary(text)` / `EncodeOrdinaryBytes(data)` | 全部按普通文本编码（不扫描特殊 token）。 |
| `EncodeWithSpecial(text, mode)` / `EncodeWithSpecialBytes(data, mode)` | 显式 `SpecialTokenMode` 编码。 |
| `DecodeBytes(tokens)` / `Decode(tokens)` / `DecodeBytesSlice` / `DecodeSlice` | 逐字节精确解码 / 严格 UTF-8 字符串解码（含零拷贝 `Slice[U32]` 变体）。 |
| `CountTokens(text)` / `CountTokensOrdinary(text)` | 默认 / 普通策略 token 计数。 |
| `TruncateToMaxTokens(text, maxTokens)` | 按 token 截断且绝不截断 UTF-8 半字符。 |
| `TokenRank` / `TokenRankString` / `PairRank` / `TokenBytes` | 词表查找辅助 API。 |
| `NextPieceEnd` / `PreTokenizeSpansInto` / `PreTokenizeToStrings` / `PreTokenizeCount` | 预分词基础能力与检查辅助 API。 |
| `TiktokenLimits.Default()` | 默认安全预算。 |

## 性能基线（Performance Baselines）

以下为 `tiktoken 0.1.6` 在官方 Lin `0.22.0`（`aarch64-macos`）上使用确定性内置 4096 词项 `PresetMini` 词表的实测基线数据：

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

| Benchmark | 中位数 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchPreTokenize64KB` | 704.1 µs | 88.8 MB/s | 0 B | 0 |
| `BenchEncode64KBText` | 3.3 ms | 18.7 MB/s | 258.2 KB | 12 |
| `BenchDecode16kTokens` | 301.4 µs | 66.0 MB/s | 20.4 KB | 2 |
| `BenchEncode100kRepeatedBytes` | 21.3 ms | 4.5 MB/s | 2.5 MB | 12 |

- `BenchPreTokenize64KB` 对 64 KiB 英/中/日/Emoji/数字混合文本运行零分配 `@NoGC` 预分词器。
- `BenchEncode64KBText` 轮转多样文本片段；`PresetMini` 仅 4096 词项，相比完整 100k/200k 生产词表会产生更多 token（更少归并）。O(N log N) 量级缩放由 `TestScalingBpe10kVs100kRepeatedBytes` 锁定（`t(100k) / t(10k) <= 20`）。
- `BenchEncode100kRepeatedBytes` 为真实最坏长 piece 堆归并负载（无重复字节特判）。
- 所有预算与安全校验在基准中均保持生效，无旁路。

## 测试与基准

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

测试覆盖：ASCII / 中文 / 日文 / Emoji / 随机字节逐字节 round-trip、`cl100k` 与 `o200k` 预分词规则向量、`CountTokens == Encode.Len`、UTF-8 安全截断、**快路径对拍**（`TestDiffHeapBpeVsNaiveRef`：300 组长度 1..256 对比朴素扫表参考实现）、损坏 `.tiktoken` / `.ltok` 拒收、预算边界、未知 token ID、特殊 token 策略、10k vs 100k O(N log N) 缩放、1 MiB 混合 Unicode 压测 round-trip，以及 8 协程共享只读编码器 `--race` 压测。

## 已知限制（Known Limitations）

- **`PresetMini` 不是生产词表**：它是用于测试与基准的确定性 4096 词项离线预设；真实 OpenAI token ID 请加载官方 `cl100k_base` / `o200k_base` `.tiktoken` 文件（或由其转换的 `.ltok` 缓存）。
- **词表完整性**：与上游 tiktoken 一致，加载的词表必须包含全部 `0..255` 单字节 token，否则返回 `.InvalidVocab`。
- **Unicode 分类区间表**：预分词器使用 `.rodata` 精选区间表，覆盖拉丁、希腊、西里尔、CJK、假名、谚文、阿拉伯、希伯来、印度系文字与 Unicode 数字；并非完整 Unicode 属性库，罕见文字或组合音标的分组可能与 PCRE `\p{L}` / `\p{N}` 略有差异。
- **`o200k` 大小写细节**：字母串与可选缩写后缀按算法分组；涉及 Unicode 标题字母/修饰字母的极边缘情形可能与上游精确 PCRE 模式略有差异。
- **严格解码**：`Decode` 遇到非法 UTF-8 返回 `.InvalidUtf8`；任意字节逐字节解码请使用 `DecodeBytes`。
- **截断策略**：`TruncateToMaxTokens` 使用默认 `DisallowAll` 策略编码，并在 token 边界截断后移除末尾不完整 UTF-8 码点。
- **特殊 token 匹配**：仅识别已配置的特殊 token 字符串；未知 `<|...|>` 文本按普通文本编码。`.ltok` 校验 magic/version/flags/长度/rank/重复项，但不含校验和。

## 许可证

Apache-2.0，见 [LICENSE](LICENSE)。
