# PriorityQueue

`PriorityQueue<'element, 'priority>` は、連続配列上の **4 分最小ヒープ（4-ary min-heap）** に基づく優先度付きキューです。.NET の `PriorityQueue<TElement, TPriority>` に準拠しつつ、Tsuzuri の所有権モデルと標準ライブラリ規約（操作対象を最後の引数に配置）に合わせて設計されています。

二分ヒープに比べて 1 ノードが最大 4 個の子（親 `(i - 1) >>> 2`、子 `(i <<< 2) + 1 ..= (i <<< 2) + 4`）を持つため、木の深さが約半分になりキャッシュ局所性と要素移動回数の面で有利です。最短路探索（Dijkstra 法・A* 探索）、イベント駆動スケジューラ、Top-K 抽出、Huffman 木構築などに適しています。

`PriorityQueue` は名前を参照したプログラムにのみ読み込まれるオプトイン標準モジュールであり、使用しないプログラムのコンパイル時間と出力 IR に影響しません。また `PriorityQueue` は予約モジュール名であり、同名のユーザーファイルは `E1011` となります。

## 要点

- 型は `PriorityQueue<'element, 'priority>` で、要素型・優先度型にかかわらず常に非 `Copy` のオペークな標準レコードです（外部からの構築・フィールド参照・パターン分解・レコード更新構文は `E1022`、公開 ABI への `export def` は `E1008` となります。内部の `PriorityQueue.Entry` もオペークです）。
- `Ord<'priority>` に従う**最小値優先（min-heap）**であり、優先度が最小の要素が先頭から取り出されます。`NaN` など自己等価性を満たさない優先度は `Vec.sort` および .NET と同じくすべての有限・無限値より先に整列し、ヒープ不変条件の破綻や無限ループを起こしません（`-0.0` と `+0.0` は等価です）。
- すべての操作で、パイプライン `|>` 向けの所有渡し版と、ループ内や状態レコード内でムーブなしに使える排他参照（`ref mut`）版の双方を提供します。
- 所有渡し版の全関数および `enqueue_mut`・`clear_mut` は、非 `Copy` 型やユーザー定義 `Drop` 型を含む任意の `'element`・`'priority` で動作します。一方、`dequeue_mut`・`dequeue_enqueue_mut`・`enqueue_dequeue_mut`・`ensure_capacity_mut` は現行の `Vec` 組み込みの制約により `(Copy<'element>, Copy<'priority>)` を要求し、単一 `Array.write` の hole sifting でバッファ容量を保持したまま再確保ゼロで動作します。
- `of_array` と `of_seq` は **Floyd のボトムアップ構築法により $O(n)$** で初期ヒープを構築します。
- `dequeue_enqueue`・`enqueue_dequeue`（およびその `_mut` 版）は、取り出しと投入を **1 回の `sift_down` のみ** で完了し、非空時は再確保を行いません。
- 負の容量を指定した `with_capacity`・`ensure_capacity`・`ensure_capacity_mut` はトラップします。

## 基本的な使い方

### 生成・投入・取り出し（所有パイプライン版とインプレース版）

空キューは `PriorityQueue.empty()`（0 引数関数のため括弧を密着させます）、事前容量確保は `PriorityQueue.with_capacity capacity` で生成します。優先度が最小の組は `PriorityQueue.peek` で削除せずに共有借用でき、`PriorityQueue.dequeue`（所有版）または `PriorityQueue.dequeue_mut`（`Copy` 向けインプレース版）で取り出せます。

```tsuzuri run=peek%3Dlow%3A10%20first%3Dlow%20mut_order%3D%5B10%2C%2020%2C%2030%5D
let q0 =
    PriorityQueue.empty()
    |> PriorityQueue.enqueue "high" 30
    |> PriorityQueue.enqueue "low" 10
    |> PriorityQueue.enqueue "mid" 20

let peek_text = match PriorityQueue.peek q0 with
    | Maybe.Some (el, pr) -> $"{el}:{deref pr}"
    | Maybe.None -> "empty"

let first = match PriorityQueue.dequeue q0 with
    | (_rest, Maybe.Some (el, _pr)) -> el
    | (_, Maybe.None) -> ""

let mut q_mut: PriorityQueue<i64, i64> = PriorityQueue.with_capacity 4
PriorityQueue.enqueue_mut 1 30 (ref mut q_mut)
PriorityQueue.enqueue_mut 2 10 (ref mut q_mut)
PriorityQueue.enqueue_mut 3 20 (ref mut q_mut)

let mut drained: Vec<i64> = Vec.empty()
while !(PriorityQueue.is_empty (ref q_mut)) do
    match PriorityQueue.dequeue_mut (ref mut q_mut) with
    | Maybe.Some (_el, pr) -> Vec.push_mut pr (ref mut drained)
    | Maybe.None -> ()

$"peek={peek_text} first={first} mut_order={Vec.to_array drained}"
```

### 一括構築（Floyd 法）と反復走査

既存の `(element, priority)` の配列や `Seq` から初期化するときは `PriorityQueue.of_array` または `PriorityQueue.of_seq` を使用します。最後の内部ノード `(count - 2) >>> 2` から逆順に `sift_down` する Floyd のボトムアップ構築法により、要素数 $n$ に対して線形時間 $O(n)$ でヒープを構築します。

`PriorityQueue` を `for x in queue` に直接渡すことはできないため（`E1005`）、全要素を走査したい場合は `PriorityQueue.iter queue` で `Seq<(ref 'element * ref 'priority)>` を取得します。`iter` が列挙する順序は内部ヒープ配列の格納順であり、優先度昇順ではありません。

```tsuzuri run=sum%3D60%20min_seq%3D10
let q = PriorityQueue.of_array [("a", 30), ("b", 10), ("c", 20)]
let mut sum = 0
for (_el, pr) in PriorityQueue.iter q do
    sum = sum + deref pr

let pairs = [(1, 40), (2, 10), (3, 25)]
let q_seq = PriorityQueue.of_seq (Array.to_seq (ref pairs))
let min_seq = match PriorityQueue.dequeue q_seq with
    | (_, Maybe.Some (_, pr)) -> pr
    | (_, Maybe.None) -> -1

$"sum={sum} min_seq={min_seq}"
```

## 引数の順序

`PriorityQueue` モジュールのすべての操作関数は、対象となる `PriorityQueue` を**最後の引数**に配置します（[標準ライブラリの設計規約と引数の順序](../conventions.md)）。.NET のインスタンスメソッドにおける補助引数の順序（`element`, `priority`）をそのまま維持しているため、`|>` や `>>` による合成が自然に書けます。

| 操作 | Tsuzuri | .NET `PriorityQueue<TElement, TPriority>` |
| --- | --- | --- |
| 投入 | `PriorityQueue.enqueue element priority queue` | `queue.Enqueue(element, priority)` |
| 取り出し後投入 | `PriorityQueue.dequeue_enqueue element priority queue` | `queue.DequeueEnqueue(element, priority)` |
| 投入後取り出し | `PriorityQueue.enqueue_dequeue element priority queue` | `queue.EnqueueDequeue(element, priority)` |
| 容量確保 | `PriorityQueue.ensure_capacity capacity queue` | `queue.EnsureCapacity(capacity)` |

```tsuzuri run=len%3D2%20top%3D1
let add_pair = PriorityQueue.enqueue "b" 2 >> PriorityQueue.enqueue "a" 1
let queue = PriorityQueue.empty() |> add_pair
let top = match PriorityQueue.peek queue with
    | Maybe.Some (_, pr) -> deref pr
    | Maybe.None -> -1
$"len={PriorityQueue.length queue} top={top}"
```

## 単一 `sift_down` の複合操作と容量再利用

### `dequeue_enqueue` と `enqueue_dequeue`

取り出しと投入を別々に呼ぶと `sift_down` と `sift_up` の 2 回の木走査が発生しますが、以下の複合操作はルートノードの置き換えと 1 回の `sift_down`（`_mut` 版は単一代入の `sift_down_hole`）のみで完了します。

- **`dequeue_enqueue` / `dequeue_enqueue_mut`**: 最小要素を取り出し、同時に新しい `(element, priority)` を投入します。キューが空のときは新要素を投入して `Maybe.None` を返します（このときのみ確保が発生し得ます）。非空のときは再確保を行いません。
- **`enqueue_dequeue` / `enqueue_dequeue_mut`**: 概念的に `(element, priority)` を投入した直後に最小要素を取り出します。キューが空であるか、新要素の優先度が現在の最小優先度以下（同値を含む）であるときはヒープを一切変更せず $O(1)$ で `(element, priority)` をそのまま返します。新要素の優先度が現在の最小値より真に大きい場合にのみ、再確保なしでルートノードを置換します。

たとえば入力列から上位 K 件（最大値 K 個）をストリーミング抽出する場合は、サイズ K の最小ヒープへ `enqueue_dequeue_mut` を適用することで再確保ゼロのまま処理できます。

```tsuzuri run=top3%3D%5B70%2C%2080%2C%2090%5D%20cap%3D3
let samples = [40, 90, 10, 70, 30, 80, 20, 60]
let mut top3: PriorityQueue<i64, i64> = PriorityQueue.with_capacity 3
for value in samples do
    if PriorityQueue.length (ref top3) < 3 then
        PriorityQueue.enqueue_mut value value (ref mut top3)
    else
        let _discarded = PriorityQueue.enqueue_dequeue_mut value value (ref mut top3)
        ()

let cap = PriorityQueue.capacity (ref top3)
let mut out: Vec<i64> = Vec.empty()
while !(PriorityQueue.is_empty (ref top3)) do
    match PriorityQueue.dequeue_mut (ref mut top3) with
    | Maybe.Some (v, _) -> Vec.push_mut v (ref mut out)
    | Maybe.None -> ()

$"top3={Vec.to_array out} cap={cap}"
```

### 容量管理・クリア・NaN 優先度

- **容量拡張規則**: `ensure_capacity` および `ensure_capacity_mut` は [Vec](./vec.md) と同じ規則（現在容量の 2 倍、空なら `4`、要求容量がさらに大きければ要求値）で拡張します。`trim_excess` は要素数が容量の 90% 未満であるときに容量を現在長へ縮小します。
- **`clear` と `clear_mut` の容量挙動**: 所有版の `PriorityQueue.clear` は内部の確保済みバッファ容量を保持したまま全要素を解放します。一方、排他参照版の `PriorityQueue.clear_mut` はその場で全要素を解放して内部バッファを空にリセットします。なお、`dequeue_mut` は内部バッファを縮小せず有効要素数のみを減算するため、探索ループで `with_capacity` 確保後に `dequeue_mut` で取り切って再投入する場合は再確保 0 回でバッファを再利用できます。
- **浮動小数点 `NaN` と符号付きゼロ**: 優先度型に `f64` 等を用いた場合、`NaN` は `-Infinity` を含むすべての通常の値より最小側（先頭）に整列します（`NaN` 同士は等価扱いとなり無限ループを起こしません）。`-0.0` と `+0.0` は等価な優先度として扱われます。

```tsuzuri run=cleared_cap%3Dtrue%20trimmed%3D2%20nan_first%3Dtrue
let q1 =
    PriorityQueue.with_capacity 16
    |> PriorityQueue.enqueue 1 20
    |> PriorityQueue.enqueue 2 10
    |> PriorityQueue.clear
let cleared_cap = PriorityQueue.capacity q1 >= 16

let q2 =
    PriorityQueue.with_capacity 32
    |> PriorityQueue.enqueue 1 2
    |> PriorityQueue.enqueue 2 1
    |> PriorityQueue.trim_excess
let trimmed = PriorityQueue.capacity q2

let nan = 0.0 / 0.0
let qf = PriorityQueue.of_array [(1, -1.0 / 0.0), (2, nan), (3, 1.0)]
let nan_first = match PriorityQueue.dequeue qf with
    | (_, Maybe.Some (_, pr)) -> pr != pr
    | (_, Maybe.None) -> false

$"cleared_cap={cleared_cap} trimmed={trimmed} nan_first={nan_first}"
```

## 公開関数一覧（全22関数）

### 生成・構築

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `PriorityQueue.empty` | `PriorityQueue<'element, 'priority>` | 空の優先度付きキューを生成する（初回投入まで確保なし、`PriorityQueue.empty()` で呼び出す） |
| `PriorityQueue.with_capacity` | `own i64 -> PriorityQueue<'element, 'priority>` | 指定容量を事前確保した空キューを生成する（負数はトラップ） |
| `PriorityQueue.of_array` | `Ord<'priority> => own [('element * 'priority)] -> PriorityQueue<'element, 'priority>` | `(element, priority)` の配列から Floyd のボトムアップ法により $O(n)$ でヒープを構築する |
| `PriorityQueue.of_seq` | `Ord<'priority> => own Seq<('element * 'priority)> -> PriorityQueue<'element, 'priority>` | `(element, priority)` の `Seq` から Floyd のボトムアップ法により $O(n)$ でヒープを構築する |

### 検査・参照・反復

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `PriorityQueue.length` | `ref PriorityQueue<'element, 'priority> -> i64` | 格納されている要素数を返す |
| `PriorityQueue.capacity` | `ref PriorityQueue<'element, 'priority> -> i64` | 再確保なしで格納できる内部バッファ容量を返す |
| `PriorityQueue.is_empty` | `ref PriorityQueue<'element, 'priority> -> bool` | 要素数が `0` であれば `true` を返す |
| `PriorityQueue.peek` | `ref PriorityQueue<'element, 'priority> -> Maybe<(ref 'element * ref 'priority)>` | 最小優先度の `(ref 'element * ref 'priority)` を削除せず借用して返す（空なら `None`） |
| `PriorityQueue.iter` | `ref PriorityQueue<'element, 'priority> -> Seq<(ref 'element * ref 'priority)>` | 内部ヒープ配列順（未整列）に全要素の共有参照を列挙する遅延 `Seq` を返す |

### 投入・取り出し・複合操作

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `PriorityQueue.enqueue` | `Ord<'priority> => own 'element -> own 'priority -> own PriorityQueue<'element, 'priority> -> PriorityQueue<'element, 'priority>` | `(element, priority)` を投入した更新後のキューを返す |
| `PriorityQueue.enqueue_mut` | `Ord<'priority> => own 'element -> own 'priority -> ref mut PriorityQueue<'element, 'priority> -> unit` | `(element, priority)` を排他借用でその場に投入する（非 `Copy` 対応） |
| `PriorityQueue.dequeue` | `Ord<'priority> => own PriorityQueue<'element, 'priority> -> (PriorityQueue<'element, 'priority> * Maybe<('element * 'priority)>)` | 最小優先度の組を取り出し、残りキューとのタプルで返す（空なら `None`） |
| `PriorityQueue.dequeue_mut` | `(Ord<'priority>, Copy<'element>, Copy<'priority>) => ref mut PriorityQueue<'element, 'priority> -> Maybe<('element * 'priority)>` | 最小優先度の組を単一代入 hole sifting でその場に取り出す（容量保持・再確保なし） |
| `PriorityQueue.dequeue_enqueue` | `Ord<'priority> => own 'element -> own 'priority -> own PriorityQueue<'element, 'priority> -> (PriorityQueue<'element, 'priority> * Maybe<('element * 'priority)>)` | 最小要素の取り出しと新要素の投入を単一 `sift_down` で行う（空時は投入して `None`） |
| `PriorityQueue.dequeue_enqueue_mut` | `(Ord<'priority>, Copy<'element>, Copy<'priority>) => own 'element -> own 'priority -> ref mut PriorityQueue<'element, 'priority> -> Maybe<('element * 'priority)>` | `dequeue_enqueue` のインプレース版（単一代入 hole sifting・非空時再確保なし） |
| `PriorityQueue.enqueue_dequeue` | `Ord<'priority> => own 'element -> own 'priority -> own PriorityQueue<'element, 'priority> -> (PriorityQueue<'element, 'priority> * ('element * 'priority))` | 投入後に最小要素を取り出す（空または新優先度が最小以下なら $O(1)$ で即返却） |
| `PriorityQueue.enqueue_dequeue_mut` | `(Ord<'priority>, Copy<'element>, Copy<'priority>) => own 'element -> own 'priority -> ref mut PriorityQueue<'element, 'priority> -> ('element * 'priority)` | `enqueue_dequeue` のインプレース版（単一代入 hole sifting・非空時再確保なし） |

### 容量制御・クリア

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `PriorityQueue.clear` | `own PriorityQueue<'element, 'priority> -> PriorityQueue<'element, 'priority>` | 全要素を破棄して長さ `0` にする（確保済み容量を維持） |
| `PriorityQueue.clear_mut` | `ref mut PriorityQueue<'element, 'priority> -> unit` | 全要素をその場で破棄して空状態へ戻す（非 `Copy` 対応） |
| `PriorityQueue.ensure_capacity` | `own i64 -> own PriorityQueue<'element, 'priority> -> PriorityQueue<'element, 'priority>` | 容量が `capacity` 以上になるよう必要に応じて拡張する（負数はトラップ） |
| `PriorityQueue.ensure_capacity_mut` | `(Copy<'element>, Copy<'priority>) => own i64 -> ref mut PriorityQueue<'element, 'priority> -> unit` | `ensure_capacity` のインプレース版（負数はトラップ） |
| `PriorityQueue.trim_excess` | `own PriorityQueue<'element, 'priority> -> PriorityQueue<'element, 'priority>` | 要素数が容量の 90% 未満なら容量を現在長へ縮小する |

## 計算量

以下の表は `std/PriorityQueue.tz` の時間計算量です。4 分ヒープの木の高さは $\lfloor \log_4 n \rfloor$ であり、表中の $k$ は指定容量または確保先容量を表します。

| 関数 | 計算量 | 関連 |
| --- | --- | --- |
| `PriorityQueue.empty` | $O(1)$ | - |
| `PriorityQueue.with_capacity` | $O(k)$ | - |
| `PriorityQueue.of_array` | $O(n)$ | - |
| `PriorityQueue.of_seq` | $O(n)$ | - |
| `PriorityQueue.length` | $O(1)$ | - |
| `PriorityQueue.capacity` | $O(1)$ | - |
| `PriorityQueue.is_empty` | $O(1)$ | - |
| `PriorityQueue.peek` | $O(1)$ | - |
| `PriorityQueue.iter` | $O(1)$ | - |
| `PriorityQueue.enqueue_mut` | 償却 $O(\log n)$、最悪 $O(n)$ | `PriorityQueue.enqueue` |
| `PriorityQueue.enqueue` | 償却 $O(\log n)$、最悪 $O(n)$ | `PriorityQueue.enqueue_mut` |
| `PriorityQueue.dequeue` | $O(\log n)$ | `PriorityQueue.dequeue_mut` |
| `PriorityQueue.dequeue_mut` | $O(\log n)$ | `PriorityQueue.dequeue` |
| `PriorityQueue.dequeue_enqueue` | 償却 $O(\log n)$、最悪 $O(n)$ | `PriorityQueue.dequeue_enqueue_mut` |
| `PriorityQueue.dequeue_enqueue_mut` | 償却 $O(\log n)$、最悪 $O(n)$ | `PriorityQueue.dequeue_enqueue` |
| `PriorityQueue.enqueue_dequeue` | $O(\log n)$ | `PriorityQueue.enqueue_dequeue_mut` |
| `PriorityQueue.enqueue_dequeue_mut` | $O(\log n)$ | `PriorityQueue.enqueue_dequeue` |
| `PriorityQueue.clear` | $O(n)$ | `PriorityQueue.clear_mut` |
| `PriorityQueue.clear_mut` | $O(n)$ | `PriorityQueue.clear` |
| `PriorityQueue.ensure_capacity` | $O(k)$ | `PriorityQueue.ensure_capacity_mut` |
| `PriorityQueue.ensure_capacity_mut` | $O(k)$ | `PriorityQueue.ensure_capacity` |
| `PriorityQueue.trim_excess` | $O(n)$ | - |

## 所有権・借用・トラップと制約

- **オペーク性と予約名**: `PriorityQueue` および内部型 `PriorityQueue.Entry` はオペークレコードであり、直接構築・フィールドアクセス・パターン分解・レコード更新構文は `E1022`、公開 ABI への `export def` は `E1008`、`PriorityQueue` モジュールの再定義は `E1011` となります。
- **ムーブと借用検査**: 所有渡し関数で消費したキュー変数の再利用は `E1012` です。`peek` や `iter` の参照が生存している間の変更・ムーブは `E1014`、キュー本体の寿命を超える返却は `E1013` となります。また `PriorityQueue<ref T, P>` のように参照を格納する場合、参照先のムーブは `E1014`、寿命の短い参照を `enqueue_mut` で外側のキューへ格納する操作は `E1013` として拒否されます。
- **型クラス制約とインスタンス**: 優先度型に `Ord<'priority>` がない場合、または `Copy` 制約付き `_mut` 関数へ非 `Copy` 型を渡した場合は `E1005` となります。`PriorityQueue` 自体には `Eq`・`Ord`・`Hash`・`Display`・`Default` インスタンスは定義されていません。
- **トラップ条件**: `with_capacity`・`ensure_capacity`・`ensure_capacity_mut` に負の容量を渡した場合およびメモリ確保失敗時にトラップします。
- **並行性とターゲット一貫性**: 直列コレクションであり、複数 `tzroutine` 間で共有する場合は [Mutex](../sync/mutex.md) 等で保護します。全 5 ホスト（`darwin-arm64`・`linux-x64`・`linux-arm64`・`win32-x64`・`win32-arm64`）および WebAssembly（`-O0` / `-O3`）で同一の動作を保証します。

## 関連項目

- [標準ライブラリの設計規約と引数の順序](../conventions.md)
- [Vec](./vec.md)
- [Array](./array.md)
- [Map](./map.md)
- [Seq](./seq.md)
- [型クラスと制約](../../types/type-classes.md)
- [所有権とムーブ](../../ownership/ownership-and-move.md)
- [借用と参照](../../ownership/borrowing.md)
