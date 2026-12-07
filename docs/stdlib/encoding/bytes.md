# Bytes

`Bytes` は、バイト列 `[ubyte]` の任意の位置にある 2・4・8 バイトの符号なし整数を、リトルエンディアン（`_le`）またはビッグエンディアン（`_be`）のバイト順で読み書きし、同じ整数を `Vec<ubyte>` の末尾へ追記し、バイト列から 1〜3 種類のバイトや部分列を検索する組み込みモジュールです。`std/` 配下のソースファイルを持たず、コンパイラが直接解決します（読み書きは D18、追記は C16、検索は D25）。

圧縮・暗号・ハッシュ・ネットワークのプロトコル・バイナリ形式の解析器や直列化器では、バイト列と整数の変換と、区切りや行末（`\r\n`）の探索が頻繁に現れます。`Bytes` の関数は、バイトごとのシフトと論理和を手で書く代わりに 1 回の検査と 1 回の読み書きで、ベクトルの走査ループと端数の処理を手で書く代わりに 1 回の呼び出しで済ませます（検索は C の `memchr`・`memrchr`・`memmem` に相当します）。

## 要点

- 読み取り 6 関数（`load_u16_le` 〜 `load_u64_be`）、書き込み 6 関数（`store_u16_le` 〜 `store_u64_be`）、`Vec<ubyte>` の末尾への追記 6 関数（`push_u16_le` 〜 `push_u64_be`）、検索 7 関数（`find_byte`・`find_byte_from`・`find_byte2`・`find_byte3`・`rfind_byte`・`find_slice`・`rfind_slice`）の計 25 関数です。読み書きと追記の値は同じ幅の符号なし整数（`i16u`・`i32u`・`i64u`）です。
- 位置に整列の要求はなく、奇数の位置も読み書きできます。
- すべての引数を評価した後に、ワード全体が範囲内か（幅を `W` として `W <= length` かつ `0 <= position <= length - W`）を 1 回だけ検査し、範囲外ならトラップします（`index out of bounds`）。負の位置や `i64` の最大値付近の位置が、加算の折り返しで範囲内に見えることはありません。
- 書き込みは検査の後に行うので、範囲外の書き込みは 1 バイトも書き換えません。
- 読み書きは確保も複製もせず、効果は `trap` だけです。追記は容量が不足すれば `Vec` を拡張するので効果は `alloc` だけで、トラップする検査を持ちません。
- 位置と幅が範囲内とコンパイラが証明できる読み書きの呼び出しでは、検査を生成しません（[境界検査の除去](#境界検査の除去)）。
- 生成コードは 1 回の非整列のロード・ストアで、`_be` だけがバイト順の入れ替え（`@llvm.bswap`）を 1 回加えます。追記は、容量が十分なら容量との比較 1 回・非整列のストア 1 回・長さのストア 1 回です。
- 検索は最初（`rfind_*` は最後）に一致した位置を `Maybe<i64>` で返し、一致がなければ `None` です。16 バイトのベクトル（simd128 のない WebAssembly では 8 バイトの語）でバイト列を走査し、境界の検査もトラップも確保もしません。`find_slice`・`rfind_slice` は最悪でも線形時間です（Two-Way 法）。

## 引数の順序

[標準ライブラリの設計規約](../conventions.md)に従い、バイト列が最後の引数です。位置（`i64`）が先頭で、書き込みでは値が続きます（`Bytes.load_u32_le position bytes`、`Bytes.store_u32_le position value bytes`）。追記は値が先頭で、追記先の `ref mut Vec<ubyte>` が最後です（`Bytes.push_u32_le value out`）。検索は探すバイト（`find_byte_from` では先頭に開始位置）または探す部分列 `needle` が先で、検索されるバイト列が最後です（`Bytes.find_byte value bytes`、`Bytes.find_byte_from start value bytes`、`Bytes.find_slice needle bytes`）。`needle` とバイト列は同じ型 `ref [ubyte]` なので、この順序で区別します（`String.find needle text` と同じ順です）。

バイト列は最後に借用されるので、その前の引数は同じバイト列を読めます（`Bytes.store_u32_le 0 (Bytes.load_u32_be 4 (ref bytes)) (ref mut bytes)`、`Bytes.push_u16_le (Vec.length (ref out) as i16u) (ref mut out)`）。パイプライン `ref mut bytes |> Bytes.store_u16_le 0 value` はバイト列を先に借りるので、後ろの引数で同じバイト列を読むと `E1014` です。検索はバイト列を共有で借用するだけなので、前の引数で同じバイト列を読めます（`Bytes.rfind_byte line[0] (ref line[1..])`）。パイプライン（`ref line |> Bytes.find_byte line[0]`）でも `E1014` になりません。

## 基本例

```tsuzuri run=magic%3D2303741511%20width%3D513%20first%3D137%20fifth%3D1
let mut header = new [ubyte](8, \_ -> 0)
Bytes.store_u32_be 0 0x89504E47i32u (ref mut header)
Bytes.store_u16_le 4 513i16u (ref mut header)
let magic = Bytes.load_u32_be 0 (ref header)
let width = Bytes.load_u16_le 4 header
$"magic={magic} width={width} first={header[0]} fifth={header[4]}"
```

`store_u32_be` は `0x89504E47` を上位バイトから `89 50 4E 47` の順に、`store_u16_le` は `513`（`0x0201`）を下位バイトから `01 02` の順に書きます。読み取りは、同じバイト順で書いた値をそのまま返します。

## バイト順と符号付きの値

同じバイト列でも、バイト順によって値が変わります。値は常に符号なしで、符号付きの値が要るときは同じ幅の型へ `as` で変換します（ビットをそのまま読みます）。

```tsuzuri run=le%3D2591577652%20be%3D878082202%20signed%3D-3874
let bytes: [ubyte] = [0x12, 0x34, 0x56, 0x78, 0x9A, 0xBC, 0xDE, 0xF0]
let le = Bytes.load_u32_le 1 (ref bytes)
let be = Bytes.load_u32_be 1 (ref bytes)
let signed = (Bytes.load_u16_le 6 bytes) as i16
$"le={le} be={be} signed={signed}"
```

位置 1 からの 4 バイト `34 56 78 9A` は、リトルエンディアンでは `0x9A785634`、ビッグエンディアンでは `0x3456789A` です。位置 6 からの `DE F0` はリトルエンディアンの `0xF0DE` で、`i16` として読むと `-3874` です。

## `Vec<ubyte>` への追記

`push_*` は、値の `W` バイトをそのバイト順で `Vec<ubyte>` の末尾へ追加し、長さを `W` だけ増加させます。出力の大きさが分からない直列化器や圧縮器は、事前にゼロ埋めした配列を用意せずに、`Vec<ubyte>` の未初期化の余剰容量へ直接書けます。書いたバイトは [Vec](../collections/vec.md) の `Vec.as_slice` で `load_*` に渡して読み戻せます。

```tsuzuri run=length%3D14%20capacity%3D14%20tag%3D1229472850%20size%3D13%20tail%3D11
let mut out: Vec<ubyte> = Vec.with_capacity 14
Bytes.push_u32_be 13i32u (ref mut out)
Bytes.push_u32_be 0x49484452i32u (ref mut out)
Bytes.push_u16_le 0x0102i16u (ref mut out)
Bytes.push_u32_le 11i32u (ref mut out)
let bytes = Vec.as_slice (ref out)
let tag = Bytes.load_u32_be 4 bytes
let size = Bytes.load_u32_be 0 bytes
let tail = Bytes.load_u32_le 10 bytes
$"length={Vec.length (ref out)} capacity={Vec.capacity (ref out)} tag={tag} size={size} tail={tail}"
```

- 容量が十分な（`length + W <= capacity`）ときは、容量との比較 1 回・非整列のストア 1 回・長さのストア 1 回だけです。`Vec.with_capacity` で最終の大きさを確保しておけば、確保は 0 回です。
- 容量が不足するときだけ、`Vec.extend_slice` と同じ規則（現在の容量の 2 倍、空なら 4、それでも不足なら必要な長さ）で容量を拡張してから書きます。長さの合計が `i64` を超えるときはどの容量にも収まらず、確保の大きさの検査でトラップします。
- 長さに整列の要求はなく、奇数の長さからも追記できます。追記の後の長さは、ちょうど `W` だけ増加します。
- 追記先は `ref mut Vec<ubyte>` です。`let mut` の `Vec` はそのまま渡しても排他借用になります。`Vec.as_slice` などのスライスが生きている間の追記は、`Vec` を拡張しうるので `E1014` です。

## 検索

`find_byte` は 1 つのバイトが最初に現れる位置、`find_byte2`・`find_byte3` は 2・3 種類のバイトのどれかが最初に現れる位置、`rfind_byte` は最後に現れる位置を返します。`find_slice` は部分列 `needle` が最初に現れる位置、`rfind_slice` は最後に現れる位置です。位置はバイト列の先頭からのバイト数で、結果は `Maybe<i64>`（一致がなければ `None`）です。`Array.index_of` や [Utf8String](../text/utf8string.md) の `Utf8String.find` と同じ形です。

```tsuzuri run=space%3D3%20ending%3D5%20next%3D11%20last%3D12%20crlf%3D5%20tail%3D11%20none%3D-1
let line: [ubyte] = [71, 69, 84, 32, 47, 13, 10, 72, 111, 115, 116, 13, 10]
let crlf: [ubyte] = [13, 10]
let at = \result -> Maybe.default_value (-1) result
let space = at (Bytes.find_byte 32 (ref line))
let ending = at (Bytes.find_byte2 13 10 line)
let next = at (Bytes.find_byte_from 6 13 line)
let last = at (Bytes.rfind_byte 10 line)
let first = at (Bytes.find_slice (ref crlf) (ref line))
let tail = at (Bytes.rfind_slice (ref crlf) (ref line))
let none = at (Bytes.find_byte3 0 1 2 line)
$"space={space} ending={ending} next={next} last={last} crlf={first} tail={tail} none={none}"
```

バイト列は `"GET /\r\nHost\r\n"` です。`find_byte2 13 10` は `\r` と `\n` の早い方（位置 5 の `\r`）、`find_byte_from 6 13` は位置 6 以降の最初の `\r` を返します。

- 空の `needle` は、`find_slice` では `Some 0`、`rfind_slice` では `Some length` です。バイト列より長い `needle` は `None` です。
- `find_byte_from start` は位置 `start` 以降だけを検索します。負の `start` は 0 と同じで、`start` が長さ以上なら `None` です（Java の `indexOf(ch, fromIndex)` と同じ規則で、トラップしません）。
- `find_slice`・`rfind_slice` は Two-Way 法（glibc の `memmem` と同じ）で、`needle` の長さを `m`、バイト列の長さを `n` として最悪でも $O(n + m)$ 時間です。`"aaaa…ab"` のような周期的な入力でも二次時間になりません。
- `Vec<ubyte>` は [Vec](../collections/vec.md) の `Vec.as_slice` で、`utf8string` は [Utf8String](../text/utf8string.md) の `Utf8String.as_bytes` で、複製せずに渡せます。

区切りで分けるときは、`find_byte_from` に前の区切りの次の位置を渡します。

```tsuzuri run=lines%3D3%20longest%3D7
let packet: [ubyte] = [71, 69, 84, 10, 72, 111, 115, 116, 58, 32, 97, 10, 111, 107]
let mut start = 0
let mut lines = 0
let mut longest = 0
while start <= packet.length do
    let stop = Bytes.find_byte_from start 10 (ref packet) |> Maybe.default_value packet.length
    lines = lines + 1
    if stop - start > longest then longest = stop - start
    start = stop + 1
$"lines={lines} longest={longest}"
```

`"GET\nHost: a\nok"` の 3 行のうち、最も長い行は `Host: a` の 7 バイトです。

## 関数一覧（全 25 関数）

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `Bytes.load_u16_le` | `i64 -> ref [ubyte] -> i16u` | 位置からの 2 バイトをリトルエンディアンで読む |
| `Bytes.load_u16_be` | `i64 -> ref [ubyte] -> i16u` | 位置からの 2 バイトをビッグエンディアンで読む |
| `Bytes.load_u32_le` | `i64 -> ref [ubyte] -> i32u` | 位置からの 4 バイトをリトルエンディアンで読む |
| `Bytes.load_u32_be` | `i64 -> ref [ubyte] -> i32u` | 位置からの 4 バイトをビッグエンディアンで読む |
| `Bytes.load_u64_le` | `i64 -> ref [ubyte] -> i64u` | 位置からの 8 バイトをリトルエンディアンで読む |
| `Bytes.load_u64_be` | `i64 -> ref [ubyte] -> i64u` | 位置からの 8 バイトをビッグエンディアンで読む |
| `Bytes.store_u16_le` | `i64 -> i16u -> ref mut [ubyte..] -> unit` | 値を位置からの 2 バイトへリトルエンディアンで書く |
| `Bytes.store_u16_be` | `i64 -> i16u -> ref mut [ubyte..] -> unit` | 値を位置からの 2 バイトへビッグエンディアンで書く |
| `Bytes.store_u32_le` | `i64 -> i32u -> ref mut [ubyte..] -> unit` | 値を位置からの 4 バイトへリトルエンディアンで書く |
| `Bytes.store_u32_be` | `i64 -> i32u -> ref mut [ubyte..] -> unit` | 値を位置からの 4 バイトへビッグエンディアンで書く |
| `Bytes.store_u64_le` | `i64 -> i64u -> ref mut [ubyte..] -> unit` | 値を位置からの 8 バイトへリトルエンディアンで書く |
| `Bytes.store_u64_be` | `i64 -> i64u -> ref mut [ubyte..] -> unit` | 値を位置からの 8 バイトへビッグエンディアンで書く |
| `Bytes.push_u16_le` | `i16u -> ref mut Vec<ubyte> -> unit` | 値の 2 バイトをリトルエンディアンで末尾へ追記する |
| `Bytes.push_u16_be` | `i16u -> ref mut Vec<ubyte> -> unit` | 値の 2 バイトをビッグエンディアンで末尾へ追記する |
| `Bytes.push_u32_le` | `i32u -> ref mut Vec<ubyte> -> unit` | 値の 4 バイトをリトルエンディアンで末尾へ追記する |
| `Bytes.push_u32_be` | `i32u -> ref mut Vec<ubyte> -> unit` | 値の 4 バイトをビッグエンディアンで末尾へ追記する |
| `Bytes.push_u64_le` | `i64u -> ref mut Vec<ubyte> -> unit` | 値の 8 バイトをリトルエンディアンで末尾へ追記する |
| `Bytes.push_u64_be` | `i64u -> ref mut Vec<ubyte> -> unit` | 値の 8 バイトをビッグエンディアンで末尾へ追記する |
| `Bytes.find_byte` | `ubyte -> ref [ubyte] -> Maybe<i64>` | バイトが最初に現れる位置 |
| `Bytes.find_byte_from` | `i64 -> ubyte -> ref [ubyte] -> Maybe<i64>` | 開始位置以降でバイトが最初に現れる位置 |
| `Bytes.find_byte2` | `ubyte -> ubyte -> ref [ubyte] -> Maybe<i64>` | 2 種類のバイトのどれかが最初に現れる位置 |
| `Bytes.find_byte3` | `ubyte -> ubyte -> ubyte -> ref [ubyte] -> Maybe<i64>` | 3 種類のバイトのどれかが最初に現れる位置 |
| `Bytes.rfind_byte` | `ubyte -> ref [ubyte] -> Maybe<i64>` | バイトが最後に現れる位置 |
| `Bytes.find_slice` | `ref [ubyte] -> ref [ubyte] -> Maybe<i64>` | 部分列が最初に現れる位置（空の部分列は 0） |
| `Bytes.rfind_slice` | `ref [ubyte] -> ref [ubyte] -> Maybe<i64>` | 部分列が最後に現れる位置（空の部分列は長さ） |

読み取りは共有の参照 `ref [ubyte]` を取り、配列全体・スライス（`ref bytes[4..]`）・固定長配列 `[ubyte; N]` を渡せます。書き込みは排他スライス `ref mut [ubyte..]` を取り、`let mut` の配列と `ref mut [ubyte]` の参照は配列全体の排他スライスになります（[Array](../collections/array.md) の排他スライスと同じ規則です）。位置の型は `i64` だけで、ほかの整数型の位置は `as i64` で変換します。追記は `ref mut Vec<ubyte>` を取ります。検索は読み取りと同じ `ref [ubyte]` を取り、探すバイトは `ubyte` です。

## 範囲外の位置

幅 `W` のワードが収まらない位置は、読み取りでも書き込みでもトラップします（`index out of bounds`）。

```tsuzuri
def read_tail :: ref [ubyte] -> i32u
fn read_tail bytes =
    // 長さ 6 の配列では 2 が最後の位置。3 以上、負の位置、長さ 4 未満の配列はトラップする
    Bytes.load_u32_le 2 bytes
```

- 検査は位置を符号なしの値として `length - W` と比べる 1 回の比較（と `W <= length` の比較）で、`position + W` の加算をしないので折り返しません。
- 引数は左から右へすべて評価してから検査します。書き込む値の計算がトラップすれば、位置が範囲外でもその値のトラップが先です。
- 書き込みは検査に通ってから行うので、トラップした書き込みは配列のどのバイトも変えません。

## 効果と属性

読み取りと書き込みは確保も複製もせず、トラップしうることだけが効果です。`@no_alloc`・`@no_copy`・`@terminates` の関数から呼べ、読み取りは `pure def` からも呼べます（`pure def` は排他参照を受け取れないので、書き込みは呼べません）。範囲内と証明できない呼び出しは、`@no_trap` の関数では `E1031` です（[その他の主な属性](../../compiler/directives.md#その他の主な属性)。証明できる呼び出しは呼べます。[境界検査の除去](#境界検査の除去)）。

検索は確保・複製・トラップのどれもしない純粋な関数で、`pure def` と `@no_alloc`・`@no_copy`・`@no_trap`・`@terminates` の関数から呼べます。

```tsuzuri run=true%20false
@no_alloc @no_copy @no_trap @terminates
def has :: ref [ubyte] -> ref [ubyte] -> bool
fn has needle bytes = Maybe.is_some (ref (Bytes.find_slice needle bytes))

let crlf: [ubyte] = [13, 10]
let good: [ubyte] = [79, 75, 13, 10]
let bad: [ubyte] = [79, 75, 10]
$"{has (ref crlf) (ref good)} {has (ref crlf) (ref bad)}"
```

追記（`push_*`）は容量が不足すれば確保するので、効果は `alloc` です。論理のトラップを持たない（確保の失敗は資源の枯渇で、`trap` の効果に数えません）ので、`@no_trap`・`@no_copy`・`@terminates` の関数から呼べます。`@no_alloc` の関数からの呼び出しは `E1031` です。

```tsuzuri run=15432
@no_alloc @no_copy @terminates
def swap_word :: own i64 -> ref mut [ubyte..] -> unit
fn swap_word position bytes =
    let word = Bytes.load_u32_le position bytes
    Bytes.store_u32_be position word bytes

let mut bytes: [ubyte] = [1, 2, 3, 4, 5]
swap_word 1 (ref mut bytes)
(bytes[0] as i64) * 10000 + (bytes[1] as i64) * 1000 + (bytes[2] as i64) * 100 + (bytes[3] as i64) * 10 + (bytes[4] as i64)
```

位置 1 からの `02 03 04 05` をリトルエンディアンの `0x05040302` として読み、ビッグエンディアンで書き戻すので、配列は `[1, 5, 4, 3, 2]` になります。

## 境界検査の除去

位置と幅が範囲内とコンパイラが証明できる呼び出しでは、検査を生成せず、その場で 1 回のロード・ストアだけを書きます（[配列の添字](../collections/array.md#インデックス添字と末尾相対位置-k)と同じ解析です）。`-O0`／`-O3`、ネイティブと WebAssembly で同じ判定です。

- **長さの下限**: 位置の取りうる値が `0` 以上で、長さの下限（`assert (bytes.length >= 8)` などの条件や、リテラルの長さ）から幅 `W` を引いた値以下に収まるとき。`assert (header.length >= 8)` の後の定数の位置 `0`・`4` などです。
- **条件の窓**: 位置が `pos` か `pos + c`（`c` は `0` 以上のリテラル）で、`if` の then 枝・`while` の本体・前にある `assert` の条件が `pos >= 0` と `pos <= bytes.length - k`（`c + W <= k`）を示し、`pos` がまだ変わっていないとき。`pos = pos + c` の後は余裕が `c` 減り、ほかの代入とループの始まりで事実は終わります。条件の中で `pos` を代入する条件は何も証明しません。`pos` は可変で貸さない `i64` のローカルで、データで決まる量だけ進む `let mut pos` でも構いません。
- 証明した呼び出しは `@no_trap` の関数からも呼べます。証明できない呼び出しは従来どおり検査し、範囲外ならトラップします。

```tsuzuri run=259
def sum_records :: ref [ubyte] -> i64
fn sum_records data =
    let mut pos = 0
    let mut total = 0
    // pos が次に変わるまで、pos から 9 バイトの中の読み取りは検査を生成しません
    while pos >= 0 && pos <= data.length - 9 do
        if data[pos] == 1ubyte then
            total = total + (Bytes.load_u64_le (pos + 1) data) as i64
            pos = pos + 9
        else
            total = total + (Bytes.load_u16_be (pos + 1) data) as i64
            pos = pos + 3
    total

let data: [ubyte] = [1, 1, 0, 0, 0, 0, 0, 0, 0, 2, 0x01, 0x02, 0, 0, 0, 0, 0, 0, 0]
sum_records data
```

各レコードは、1 バイトのタグと、タグが選ぶ 8 バイトか 2 バイトの値です。`while` の条件が `pos` から 9 バイトの余裕を示し、`if` の各枝は条件の時点の余裕から始まるので、タグ・8 バイトの値・2 バイトの値の読み取りはどれも検査を生成しません。位置 0 のレコードは値 1、位置 9 のレコードはビッグエンディアンの `0x0102`（258）で、合計は 259 です。

## 生成コードと性能

各関数は、検査の後の 1 回の非整列のロード・ストア（LLVM の `load`・`store` の `i16`・`i32`・`i64`、`align 1`）に下降します。対応するすべてのターゲット（x86-64・AArch64・wasm32・wasm64）はリトルエンディアンなので、`_le` はそのまま、`_be` は `@llvm.bswap` を 1 回挟みます。

| ターゲット（`-O3`） | `_le` | `_be` |
| --- | --- | --- |
| AArch64 | `ldr`・`str` | `ldr` + `rev`、`rev` + `str` |
| x86-64 | `mov` | `mov` + `bswap` |
| WebAssembly | `align=1` の `i32.load`・`i64.load`・`i32.load16_u` など | 同じロード・ストアと、数個のシフトと論理演算（バイト順を入れ替える命令がないため） |

`-O3` では呼び出し元へインライン展開されます。結果は最適化の水準（`-O0`・`-O3`）と、ネイティブ・WebAssembly のどれでも同じです。

追記は、容量との比較の後に同じ 1 回の非整列のストアと長さのストアに下降し、容量を拡張する経路だけが再確保を呼びます。AArch64・x86-64 の `-O3` のループでは、`ref mut` の引数の `Vec` への追記がこの 3 命令（と `_be` の `rev`・`bswap`）になり、データの番地と容量はレジスターに残ります。局所の `Vec` では長さもレジスターに残り、長さのストアも除去されます。wasm32 では `Vec` の欄を反復ごとに再読み込みします。

検索は、native と `--wasm-feature simd128` の WebAssembly では 16 バイトのベクトルの比較（`load <16 x i8>`、`align 1`）で走査し、64 バイト以上が残る間は 4 ブロックの比較の論理和を 1 回の水平の縮約（AArch64 の `umaxv`、x86-64 の `pmovmskb`、WebAssembly の `v128.any_true`）で調べます。一致を含むブロックだけ、ビットマスクと末尾（後方は先頭）のゼロの数で位置を求めます。最後のブロックは直前のブロックと重ねて読み、16 バイトに満たないバイト列は 1 バイトずつ読みます。simd128 を持たない WebAssembly では、8 バイトの語ごとに一致したバイトを SWAR のマスクで求めます。どの経路もバイト列の外を読まないので、ループに境界の検査はありません。AArch64 の `-O3` では、`find_byte` の主ループは 64 バイトあたり `ldp` 2 回・`cmeq` 4 回・`orr` 3 回・`umaxv` 1 回と分岐です。

`find_slice`・`rfind_slice` は、比較する位置について何も分かっていないとき、`needle` の先頭と末尾のバイトが両方一致する次の位置まで同じベクトルの走査で進み、そこから Two-Way 法で照合します。50 回の走査の前進が平均 8 バイト未満の検索（先頭と末尾のバイトがほとんどの位置で一致する入力）では、走査をやめて Two-Way 法だけで進みます。結果は最適化の水準と、ネイティブ・WebAssembly（simd128 の有無）のどれでも同じです。

利用者が検査を外す形（unchecked の関数や旗）と、任意のレコードをバイト列として再解釈する形はありません。16 バイト以上のまとまりを読み書きするときは [Simd](../numeric/simd.md) の `Simd.load`・`Simd.store` を使えます。1 つの整数のバイト順だけを入れ替えるときは [Int](../numeric/int.md) の `Int.swap_bytes` を使います。

## 関連項目

- [Array](../collections/array.md)
- [Vec](../collections/vec.md)
- [Utf8String](../text/utf8string.md)
- [Int](../numeric/int.md)
- [Simd](../numeric/simd.md)
- [Cbor](./cbor.md)
- [標準ライブラリの設計規約](../conventions.md)
