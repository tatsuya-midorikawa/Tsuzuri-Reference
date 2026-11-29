# ZUtf8String

`ZUtf8String` は、内部に `U+0000` のバイトを含まず、末尾に NUL バイトが付いていることが保証された UTF-8 文字列を表す opt-in 標準モジュールです（M06）。POSIX や macOS の C API（`const char *`）など、長さを別の引数で渡さず NUL 終端の 8 ビットの文字列を要求するネイティブ C ABI 関数へ、文字列を安全に渡すために用います。UTF-16 版は [ZString](zstring.md) です。

ネイティブ C 関数との境界仕様全般については[ネイティブ連携（C ABI）](../../compiler/native-interop.md)を参照してください。

## 要点

- コンパイル時形式 `ZUtf8String.literal "..."` は、文字列リテラルを静的な NUL 終端 UTF-8 の配列へ展開し、ヒープ確保なしで `ref ZUtf8String` を返します。リテラルの途中に `\0` があると `E1005`（`zutf8string_literal_interior_nul`）、引数が文字列リテラルでなければ `E1005`（`zutf8string_literal_argument`）です。
- 実行時の `utf8string` からは `ZUtf8String.of` で `Result<ZUtf8String, ZUtf8String.Error>` を作ります。途中に `U+0000` のバイトがあると、最初のバイト位置を持つ `ZUtf8String.InteriorNul index` が返ります。
- ネイティブの `extern def` の引数では、`ref ZUtf8String` が `NULL` でない `const char *`、`Maybe<ref ZUtf8String>` が `NULL` を許す `const char *`（`Maybe.None` が `NULL`）になります。
- モジュール名 `ZUtf8String` は予約されており、同名の利用者のモジュールは `E1011` です。

## 引数の順序

[標準ライブラリの設計規約](../conventions.md)に従い、`ZUtf8String.of` と `ZUtf8String.to_utf8string` はどちらも変換元の文字列の参照 1 つを引数に取り、`u8"hello" |> ZUtf8String.of` のようにパイプラインで渡せます。`ZUtf8String.literal "..."` は文字列リテラルを直接取るコンパイル時の構文で、関数値として渡したりパイプラインの右辺に置いたりはできません。

## 型と公開関数一覧（全 2 関数 + コンパイル時リテラル構文）

```text
record ZUtf8String                       // 不透明な NUL 終端 UTF-8 文字列（非 Copy）
union Error = InteriorNul of i64         // Eq, Display を実装
```

| 関数 / 構文 | シグネチャ | 失敗 | 計算量 | 説明 |
| --- | --- | --- | --- | --- |
| `ZUtf8String.literal` | `string -> ref ZUtf8String`（リテラル専用） | 内部 NUL でコンパイル時 `E1005` | $O(1)$ | 静的領域の NUL 終端 UTF-8 データを指す共有参照を返す |
| `ZUtf8String.of` | `ref utf8string -> Result<ZUtf8String, ZUtf8String.Error>` | 内部 NUL で `Error (InteriorNul i)` | $O(n)$ | `text` を検査し、末尾 NUL を付けた所有 `ZUtf8String` を作る |
| `ZUtf8String.to_utf8string` | `ref ZUtf8String -> utf8string` | なし | $O(n)$ | 末尾 NUL の前のバイト列から所有 `utf8string` を作る |

`InteriorNul` が持つ位置 `i` は 0 始まりの UTF-8 のバイト位置です。

```tsuzuri run=Tsuzuri%203
let ok = match ZUtf8String.of u8"Tsuzuri" with
    | Result.Ok z -> ZUtf8String.to_utf8string (ref z)
    | Result.Error _ -> u8"?"
let bad = match ZUtf8String.of u8"abc\0d" with
    | Result.Ok _ -> -1
    | Result.Error (ZUtf8String.InteriorNul i) -> i
$"{ok} {bad}"
```

```tsuzuri run=hello
ZUtf8String.to_utf8string (ZUtf8String.literal "hello")
```

## ネイティブ `extern def` での利用

ネイティブターゲットの `extern def` の仮引数に `ref ZUtf8String` と `Maybe<ref ZUtf8String>` を書けます。所有の `ZUtf8String` の値渡し・戻り値、`export def`、WebAssembly の `extern` では使えません（`E1008`）。`ZUtf8String.literal` の参照はプログラム全体の生存期間を持つ静的データを指し、`ZUtf8String.of` で作った値は `extern` の呼び出しが終わるまでスコープの中で生き、スコープの終わりで解放されます。

## 関連項目

- [ZString](zstring.md)
- [Utf8String](utf8string.md)
- [ネイティブ連携（C ABI）](../../compiler/native-interop.md)
- [Result](../core/result.md)
- [標準ライブラリの設計規約](../conventions.md)
