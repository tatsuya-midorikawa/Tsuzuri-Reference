# Bytes

`Bytes` は、バイト列 `[ubyte]` の任意の位置にある 2・4・8 バイトの符号なし整数を、リトルエンディアン（`_le`）またはビッグエンディアン（`_be`）のバイト順で読み書きする組み込みモジュールです。`std/` 配下のソースファイルを持たず、コンパイラが直接解決します（D18）。

圧縮・暗号・ハッシュ・ネットワークのプロトコル・バイナリ形式の解析器では、バイト列から整数を取り出す処理が頻繁に現れます。`Bytes` の関数は、バイトごとのシフトと論理和を手で書く代わりに、1 回の境界検査と 1 回の読み書きで済ませます。

## 要点

- 読み取り 6 関数（`load_u16_le` 〜 `load_u64_be`）と書き込み 6 関数（`store_u16_le` 〜 `store_u64_be`）の計 12 関数です。値は同じ幅の符号なし整数（`i16u`・`i32u`・`i64u`）です。
- 位置に整列の要求はなく、奇数の位置も読み書きできます。
- すべての引数を評価した後に、ワード全体が範囲内か（幅を `W` として `W <= length` かつ `0 <= position <= length - W`）を 1 回だけ検査し、範囲外ならトラップします（`index out of bounds`）。負の位置や `i64` の最大値付近の位置が、加算の折り返しで範囲内に見えることはありません。
- 書き込みは検査の後に行うので、範囲外の書き込みは 1 バイトも書き換えません。
- 確保も複製もせず、効果は `trap` だけです。
- 生成コードは 1 回の非整列のロード・ストアで、`_be` だけがバイト順の入れ替え（`@llvm.bswap`）を 1 回加えます。

## 引数の順序

[標準ライブラリの設計規約](../conventions.md)に従い、バイト列が最後の引数です。位置（`i64`）が先頭で、書き込みでは値が続きます（`Bytes.load_u32_le position bytes`、`Bytes.store_u32_le position value bytes`）。

バイト列は最後に借用されるので、その前の引数は同じバイト列を読めます（`Bytes.store_u32_le 0 (Bytes.load_u32_be 4 (ref bytes)) (ref mut bytes)`）。パイプライン `ref mut bytes |> Bytes.store_u16_le 0 value` はバイト列を先に借りるので、後ろの引数で同じバイト列を読むと `E1014` です。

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

## 関数一覧（全 12 関数）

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

読み取りは共有の参照 `ref [ubyte]` を取り、配列全体・スライス（`ref bytes[4..]`）・固定長配列 `[ubyte; N]` を渡せます。書き込みは排他スライス `ref mut [ubyte..]` を取り、`let mut` の配列と `ref mut [ubyte]` の参照は配列全体の排他スライスになります（[Array](../collections/array.md) の排他スライスと同じ規則です）。位置の型は `i64` だけで、ほかの整数型の位置は `as i64` で変換します。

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

`Bytes` の関数は確保も複製もせず、トラップしうることだけが効果です。`@no_alloc`・`@no_copy`・`@terminates` の関数から呼べ、読み取りは `pure def` からも呼べます（`pure def` は排他参照を受け取れないので、書き込みは呼べません）。`@no_trap` の関数からの呼び出しは `E1031` です（[その他の主な属性](../../compiler/directives.md#その他の主な属性)）。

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

## 生成コードと性能

各関数は、検査の後の 1 回の非整列のロード・ストア（LLVM の `load`・`store` の `i16`・`i32`・`i64`、`align 1`）に下降します。対応するすべてのターゲット（x86-64・AArch64・wasm32・wasm64）はリトルエンディアンなので、`_le` はそのまま、`_be` は `@llvm.bswap` を 1 回挟みます。

| ターゲット（`-O3`） | `_le` | `_be` |
| --- | --- | --- |
| AArch64 | `ldr`・`str` | `ldr` + `rev`、`rev` + `str` |
| x86-64 | `mov` | `mov` + `bswap` |
| WebAssembly | `align=1` の `i32.load`・`i64.load`・`i32.load16_u` など | 同じロード・ストアと、数個のシフトと論理演算（バイト順を入れ替える命令がないため） |

`-O3` では呼び出し元へインライン展開されます。結果は最適化の水準（`-O0`・`-O3`）と、ネイティブ・WebAssembly のどれでも同じです。

検査を省く形と、任意のレコードをバイト列として再解釈する形はありません。16 バイト以上のまとまりを読み書きするときは [Simd](../numeric/simd.md) の `Simd.load`・`Simd.store` を使えます。1 つの整数のバイト順だけを入れ替えるときは [Int](../numeric/int.md) の `Int.swap_bytes` を使います。

## 関連項目

- [Array](../collections/array.md)
- [Int](../numeric/int.md)
- [Simd](../numeric/simd.md)
- [Cbor](./cbor.md)
- [標準ライブラリの設計規約](../conventions.md)
