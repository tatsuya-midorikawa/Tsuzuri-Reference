# SmallBytes

`SmallBytes` は、**最大 30 バイト**までの短いバイト列を値自身の固定長配列領域 `[ubyte; 30]` に**ヒープ確保ゼロ**でインライン保持し、31 バイト以上になった時点で自動的にヒープ上の `Vec<ubyte>` へ移行（spill）するバイナリセーフなバイトコンテナです。

ネットワークプロトコルの短い応答（`"+OK"`・`"PONG"`）、キャッシュキー、HTTP ヘッダ名、チャネル経由で他 `tzroutine` へ送信する小ペイロードなど、所有権を持ち回る短いバイト列でアロケータ呼び出しとポインタ追跡を排除したい用途に適しています。任意の `Copy` 要素型と任意のインライン容量 `N` を使いたい場合は [SmallVec](./small-vec.md) を使用します。

`SmallBytes` は名前を参照したプログラムにのみ読み込まれるオプトイン標準モジュールであり、使用しないプログラムのコンパイル時間と出力 IR に影響しません。また `SmallBytes` は予約モジュール名であり、同名のユーザーファイルは `E1011` となります。

## 要点

- 型は `SmallBytes` で、常に非 `Copy` のオペークな標準レコード（値サイズ 64 バイト）です。外部からの構築・フィールド参照・パターン分解・レコード更新構文は `E1022`、公開 ABI への `export def` は `E1008` となります。
- インライン上限は固定で **30 バイト**（`SmallBytes.inline_capacity()`）です。長さ `0..=30` の間は内部のヒープ `Vec` を未確保のまま保持するため、`empty`・`of_slice`・`of_utf8`・`clone`・`as_slice`・比較・ハッシュ・インライン範囲内の追加／削除／上書き／クリアのすべてが**ヒープ確保 0 回**で完結します。
- バイナリセーフであり、内部の NUL バイト（`0ubyte`）や不正な UTF-8 バイト列もそのまま保持できます。UTF-8 検証付き変換には `to_utf8` を使用します。
- 31 バイト以上に達すると、容量 `max(必要長, 60)` の `Vec<ubyte>` へ自動でスピルします。一度スピルした後（`is_inline == false`）は `pop` や `clear` で長さを減らしてもヒープ容量を維持して再利用しますが、`SmallBytes.clone` は現在長が 30 バイト以下ならインライン表現へ戻して 0 回確保で複製します。
- `SmallBytes.as_slice` はコピーも確保もせずに連続スライス `ref [ubyte]` を共有借用します。
- `Eq`・`Ord`・`Hash`・`Display`・`Default` インスタンスを備え、すべて `as_slice` を通じて定義されるため、インライン状態とスピル後で同一バイト列であれば等価性・辞書順・ハッシュ値（`[ubyte]` スライスのハッシュとも一致）・表示が完全に一致します。
- `Send` および `Sync` を満たすため、`Arc<SmallBytes>` や `Channel` 経由で `tzroutine` 間に安全に受け渡せます。

## 基本的な使い方

### 生成・検査・ゼロコピー借用

空の `SmallBytes` は `SmallBytes.empty()`、インライン上限は `SmallBytes.inline_capacity()` で取得します（どちらも 0 引数関数のため括弧を密着させます）。

- **`of_slice`** / **`of_utf8`**: 30 バイト以下ならヒープ確保 0 回でインライン格納します。
- **`of_bytes`**: 所有 `[ubyte]` を受け取り、30 バイト以下ならインライン格納、31 バイト以上ならコピーなしで直接ヒープバッファを移送します。
- **`to_bytes`**: すでにスピル済みならコピーなしでヒープバッファを `[ubyte]` へ移送し、インラインなら新規 `[ubyte]` へ複製します。
- **`as_slice`**: 表現を意識せず `ref [ubyte]` をゼロコピーで借用し、[Bytes](../encoding/bytes.md) 等のスライス操作関数へ直接渡せます。

```tsuzuri run=inline%3Dtrue%20len%3D3%20cap%3D30%20first%3D43%20text%3D%2BOK
let reply = SmallBytes.of_utf8 u8"+OK"
let slice = SmallBytes.as_slice reply
let first = slice[0] as i64
let text = match SmallBytes.to_utf8 reply with
    | Maybe.Some s -> $"{s}"
    | Maybe.None -> ""

$"inline={SmallBytes.is_inline reply} len={SmallBytes.length reply} cap={SmallBytes.capacity reply} first={first} text={text}"
```

### インラインからヒープへの自動スピルと更新操作

追加・末尾削除・要素上書き・クリアには、所有権を返却するパイプライン版（`push`・`pop`・`set`・`clear`）と、排他借用でその場更新する版（`push_mut`・`extend_slice`・`pop_mut`・`set_mut`・`clear_mut`）があります。

```tsuzuri run=at30%3Dtrue%20at31%3Dfalse%20cap31%3D60%20after_pop%3D20%20re_inlined%3Dtrue
let mut buf = SmallBytes.empty()
for i in 0 ..< 30 do
    SmallBytes.push_mut ((65 + i % 26) as ubyte) (ref mut buf)
let at30 = SmallBytes.is_inline (ref buf)

SmallBytes.push_mut 33ubyte (ref mut buf)
let at31 = SmallBytes.is_inline (ref buf)
let cap31 = SmallBytes.capacity (ref buf)

for _k in 0 ..< 11 do
    let _ = SmallBytes.pop_mut (ref mut buf)
    ()
let after_pop = SmallBytes.length (ref buf)
let cloned = SmallBytes.clone (ref buf)
let re_inlined = SmallBytes.is_inline (ref cloned)

$"at30={at30} at31={at31} cap31={cap31} after_pop={after_pop} re_inlined={re_inlined}"
```

内部に NUL バイトや不正な UTF-8 を含む任意バイト列もそのまま保持でき、`to_utf8` は妥当でないバイト列に対して `Maybe.None` を返します。

```tsuzuri run=valid%3Dfalse%20byte1%3D255
let bin = SmallBytes.of_bytes [0ubyte, 255ubyte, 128ubyte]
let valid = Maybe.is_some (ref (SmallBytes.to_utf8 bin))
let byte1 = SmallBytes.at 1 bin as i64
$"valid={valid} byte1={byte1}"
```

## 引数の順序

構築関数と `SmallBytes.inline_capacity()` を除くすべての関数は、対象となる `SmallBytes` を**最後の引数**に配置します（[標準ライブラリの設計規約と引数の順序](../conventions.md)）。

```tsuzuri run=bytes%3D%5B10%2C%2099%2C%2030%5D%20len%3D3
let updated =
    SmallBytes.empty()
    |> SmallBytes.push 10ubyte
    |> SmallBytes.push 20ubyte
    |> SmallBytes.push 30ubyte
    |> SmallBytes.set 1 99ubyte

let len = SmallBytes.length updated
$"bytes={SmallBytes.to_bytes updated} len={len}"
```

## 標準型クラスインスタンスと表現透過性

`SmallBytes` は以下の 5 つの標準型クラスインスタンスを実装します。

- **`Eq<SmallBytes>`**: `as_slice` 同士のバイト一致比較。
- **`Ord<SmallBytes>`**: `as_slice` 同士の符号なしバイト辞書順比較。
- **`Hash<SmallBytes>`**: `Hash.hash (SmallBytes.as_slice bytes)` と同一の 64 ビットハッシュ値。
- **`Display<SmallBytes>`**: `Display.display (SmallBytes.as_slice bytes)` と同一の書式。
- **`Default<SmallBytes>`**: `SmallBytes.empty()`。

これにより、一度スピルした後に `pop` で短くなった `SmallBytes` と、最初からインラインで構築された同一バイト列の `SmallBytes` は、等価比較・順序比較・表示・ハッシュ値のすべてが一致し、[HashMap](./hashmap.md) や [HashSet](./hashset.md) のキーとしても完全に相互運用できます。

```tsuzuri run=eq%3Dtrue%20hash_eq%3Dtrue%20lookup%3D42
let inline_key = SmallBytes.of_utf8 u8"user:1001"

let mut spilled_key = SmallBytes.of_utf8 u8"user:1001"
let pad = new [ubyte](30, \_ -> 88ubyte)
SmallBytes.extend_slice (ref pad) (ref mut spilled_key)
for _k in 0 ..< 30 do
    let _ = SmallBytes.pop_mut (ref mut spilled_key)
    ()

let eq = inline_key == spilled_key
let hash_eq = Hash.hash (ref inline_key) == Hash.hash (ref spilled_key)
let table = HashMap.empty() |> HashMap.insert spilled_key 42
let lookup = HashMap.get_ref (ref inline_key) table |> Maybe.default_value 0

$"eq={eq} hash_eq={hash_eq} lookup={lookup}"
```

## 公開関数一覧（全24関数）

### 生成・定数

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `SmallBytes.empty` | `SmallBytes` | インライン格納の空 `SmallBytes` を生成する（確保なし、`SmallBytes.empty()` で呼び出す） |
| `SmallBytes.inline_capacity` | `i64` | ヒープ確保なしで格納できる最大バイト数 `30` を返す（`SmallBytes.inline_capacity()` で呼び出す） |
| `SmallBytes.of_slice` | `ref [ubyte] -> SmallBytes` | スライスを複製して生成する（30 バイト以下はヒープ確保 0 回） |
| `SmallBytes.of_bytes` | `own [ubyte] -> SmallBytes` | 所有配列を受け取る（30 バイト以下はインライン化、超過時はコピーなしでヒープ移送） |
| `SmallBytes.of_utf8` | `ref utf8string -> SmallBytes` | `utf8string` の UTF-8 バイト列を複製して生成する（30 バイト以下はヒープ確保 0 回） |

### 検査・参照・変換

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `SmallBytes.length` | `ref SmallBytes -> i64` | 保持しているバイト数を返す |
| `SmallBytes.capacity` | `ref SmallBytes -> i64` | 再確保なしで保持できる容量を返す（インライン時は `30`、スピル後は `Vec` の容量） |
| `SmallBytes.is_empty` | `ref SmallBytes -> bool` | バイト数が `0` であれば `true` を返す |
| `SmallBytes.is_inline` | `ref SmallBytes -> bool` | ヒープバッファを使わずインライン領域に格納していれば `true` を返す |
| `SmallBytes.as_slice` | `ref SmallBytes -> ref [ubyte]` | 保持中のバイト列をコピー・確保なしで連続スライスとして借用する |
| `SmallBytes.get` | `own i64 -> ref SmallBytes -> Maybe<ubyte>` | `index` 位置のバイトを `Some` で返す（範囲外は `None`） |
| `SmallBytes.at` | `own i64 -> ref SmallBytes -> ubyte` | `index` 位置のバイトを返す（範囲外はトラップ） |
| `SmallBytes.clone` | `ref SmallBytes -> SmallBytes` | 複製を返す（現在長が 30 バイト以下ならヒープ確保 0 回でインライン格納） |
| `SmallBytes.to_bytes` | `own SmallBytes -> [ubyte]` | 所有 `[ubyte]` へ変換する（スピル済みならコピーなしでバッファを移送） |
| `SmallBytes.to_utf8` | `ref SmallBytes -> Maybe<utf8string>` | UTF-8 として妥当であれば `utf8string` へ複製して `Some`、不正なら `None` を返す |

### 更新操作

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `SmallBytes.push` | `own ubyte -> own SmallBytes -> SmallBytes` | 末尾に 1 バイト追加した `SmallBytes` を返す（30 バイト超過で自動スピル） |
| `SmallBytes.push_mut` | `own ubyte -> ref mut SmallBytes -> unit` | 末尾に 1 バイトをその場で追加する（30 バイト超過で自動スピル） |
| `SmallBytes.extend_slice` | `ref [ubyte] -> ref mut SmallBytes -> unit` | スライスの全バイトをその場で末尾に追加する（合計 30 バイト超過時は 1 回でスピル） |
| `SmallBytes.pop` | `own SmallBytes -> (SmallBytes * Maybe<ubyte>)` | 末尾バイトを取り出し、残りの `SmallBytes` とのタプルで返す（空なら `None`） |
| `SmallBytes.pop_mut` | `ref mut SmallBytes -> Maybe<ubyte>` | 末尾バイトをその場で取り出す（空なら `None`、容量は維持） |
| `SmallBytes.set` | `own i64 -> own ubyte -> own SmallBytes -> SmallBytes` | `index` 位置のバイトを上書きした `SmallBytes` を返す（範囲外はトラップ） |
| `SmallBytes.set_mut` | `own i64 -> own ubyte -> ref mut SmallBytes -> unit` | `index` 位置のバイトをその場で上書きする（範囲外はトラップ） |
| `SmallBytes.clear` | `own SmallBytes -> SmallBytes` | 長さを `0` にリセットした `SmallBytes` を返す（確保済み容量は維持） |
| `SmallBytes.clear_mut` | `ref mut SmallBytes -> unit` | 長さをその場で `0` にリセットする（確保済み容量は維持） |

## 計算量

以下の表は `std/SmallBytes.tz` の時間計算量です。$n$ は現在のバイト数、$m$ は追加するスライスのバイト数を表します。

| 関数 | 計算量 | 関連 |
| --- | --- | --- |
| `SmallBytes.empty` | $O(1)$ | - |
| `SmallBytes.inline_capacity` | $O(1)$ | - |
| `SmallBytes.of_slice` | $O(n)$ | - |
| `SmallBytes.of_bytes` | $O(n)$ | - |
| `SmallBytes.of_utf8` | $O(n)$ | - |
| `SmallBytes.length` | $O(1)$ | - |
| `SmallBytes.capacity` | $O(1)$ | - |
| `SmallBytes.is_empty` | $O(1)$ | - |
| `SmallBytes.is_inline` | $O(1)$ | - |
| `SmallBytes.as_slice` | $O(1)$ | - |
| `SmallBytes.get` | $O(1)$ | - |
| `SmallBytes.at` | $O(1)$ | - |
| `SmallBytes.clone` | $O(n)$ | - |
| `SmallBytes.to_bytes` | $O(n)$ | - |
| `SmallBytes.to_utf8` | $O(n)$ | - |
| `SmallBytes.push_mut` | 償却 $O(1)$、最悪 $O(n)$ | `SmallBytes.push` |
| `SmallBytes.push` | 償却 $O(1)$、最悪 $O(n)$ | `SmallBytes.push_mut` |
| `SmallBytes.extend_slice` | 償却 $O(m)$、最悪 $O(n + m)$ | - |
| `SmallBytes.pop_mut` | $O(1)$ | `SmallBytes.pop` |
| `SmallBytes.pop` | $O(1)$ | `SmallBytes.pop_mut` |
| `SmallBytes.set_mut` | $O(1)$ | `SmallBytes.set` |
| `SmallBytes.set` | $O(1)$ | `SmallBytes.set_mut` |
| `SmallBytes.clear_mut` | $O(1)$ | `SmallBytes.clear` |
| `SmallBytes.clear` | $O(1)$ | `SmallBytes.clear_mut` |

## 所有権・借用・トラップと制約

- **オペーク性と予約名**: `SmallBytes` は常に非 `Copy` のオペークな標準レコードであり、外部からの構築・フィールド参照・パターン分解・レコード更新構文は `E1022`、ムーブ後の再利用は `E1012`、公開 ABI への `export def` は `E1008`、`SmallBytes` モジュールの再定義は `E1011` となります。
- **借用安全性**: `as_slice` が返す `ref [ubyte]` は `SmallBytes` 本体を共有借用します。スライスが生存している間に元の `SmallBytes` を変更またはムーブしようとすると `E1014`、所有者のスコープ外へ返却しようとすると `E1013` となります。
- **トラップ条件**: `at`・`set`・`set_mut` は `index < 0` または `index >= length` のときトラップします。範囲外を値として扱いたい場合は `get` を使用します。
- **並行性とターゲット一貫性**: `Send` および `Sync` を満たし、`Arc<SmallBytes>` 等で `tzroutine` 間に安全に共有できます。全 5 ホストおよび WebAssembly（`-O0` / `-O3`）で同一の動作を保証します。

## 関連項目

- [標準ライブラリの設計規約と引数の順序](../conventions.md)
- [SmallVec](./small-vec.md)
- [Vec](./vec.md)
- [Array](./array.md)
- [Bytes](../encoding/bytes.md)
- [Utf8String](../text/utf8string.md)
- [HashMap](./hashmap.md)
- [借用と参照](../../ownership/borrowing.md)
