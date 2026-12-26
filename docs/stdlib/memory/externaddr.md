# ExternAddr

`ExternAddr` は、0 でないことを確かめた 64 bit のホストのメモリのアドレスを表す opt-in 標準モジュールです（NS07）。生ポインタ型を持たない Tsuzuri で、C のライブラリが返したアドレスを `extern view` の宣言（[ネイティブ連携（C ABI）](../../compiler/native-interop.md)）へ渡すときや、`extern "sym" address def` で C のグローバルデータシンボルのアドレスを受け取るときに使います。値はオペークレコードで、0 のアドレスは作れません（0 は `Maybe.None` で表します）。

## 要点

- `ExternAddr.of_i64`・`ExternAddr.of_i64u` は整数のアドレスを検査し、0 なら `Maybe.None`、それ以外は `Maybe.Some` を返します。
- `ExternAddr.to_i64`・`ExternAddr.to_i64u` は元のアドレスを返します。
- `ExternAddr.offset delta addr` は、符号なし 64 bit のアドレス空間で `delta` バイト進めたアドレスを返し、オーバーフロー・アンダーフロー・結果が 0 になる場合は `Maybe.None` です。
- どの関数も `pure` で、確保もトラップもしません。`ExternAddr` は `Eq`・`Ord`・`Hash` を持ちます。
- モジュール名 `ExternAddr` は予約されており、同名の利用者のモジュールは `E1011` です。

## 引数の順序

[標準ライブラリの設計規約](../conventions.md)に従い、`ExternAddr.offset` は対象のアドレスを最後の引数に取ります（`addr |> ExternAddr.offset 16`）。`of_i64`・`of_i64u` はコンストラクタ、`to_i64`・`to_i64u` は対象 1 つだけを取る関数です。

## 公開関数一覧（全 5 関数）

```text
record ExternAddr                        // 不透明な 0 でないアドレス（Eq, Ord, Hash）
```

| 関数 | シグネチャ | 計算量 | 説明 |
| --- | --- | --- | --- |
| `ExternAddr.of_i64` | `i64 -> Maybe<ExternAddr>` | $O(1)$ | 0 でない符号付きのアドレスを包む（0 は `None`） |
| `ExternAddr.of_i64u` | `i64u -> Maybe<ExternAddr>` | $O(1)$ | 0 でない符号なしのアドレスを包む（0 は `None`） |
| `ExternAddr.to_i64` | `ExternAddr -> i64` | $O(1)$ | 符号付きのアドレスを返す |
| `ExternAddr.to_i64u` | `ExternAddr -> i64u` | $O(1)$ | 符号なしのアドレスを返す |
| `ExternAddr.offset` | `i64 -> ExternAddr -> Maybe<ExternAddr>` | $O(1)$ | `delta` バイト進めたアドレス。オーバーフロー・アンダーフロー・0 は `None` |

```tsuzuri run=0%204096
let zero = match ExternAddr.of_i64 0 with | Maybe.Some _ -> 1 | Maybe.None -> 0
let ok = match ExternAddr.of_i64 4096 with | Maybe.Some a -> ExternAddr.to_i64 a | Maybe.None -> -1
$"{zero} {ok}"
```

```tsuzuri run=4112%200
let base = match ExternAddr.of_i64 4096 with | Maybe.Some a -> a | Maybe.None -> ExternAddr.of_i64 1 |> Maybe.get
let plus16 = match ExternAddr.offset 16 base with | Maybe.Some a -> ExternAddr.to_i64 a | Maybe.None -> -1
let to_zero = match ExternAddr.offset (-4096) base with | Maybe.Some _ -> 1 | Maybe.None -> 0
$"{plus16} {to_zero}"
```

`ExternAddr` はアドレスが 0 でないことだけを保証し、指す先が有効なメモリであることは保証しません。指す先の読み書きは `extern view` の宣言とその `@trusted` のコントラクトに従います。

## 関連項目

- [ネイティブ連携（C ABI）](../../compiler/native-interop.md)
- [FnPtr](fnptr.md)
- [Anchor](anchor.md)
- [Maybe](../core/maybe.md)
- [標準ライブラリの設計規約](../conventions.md)
