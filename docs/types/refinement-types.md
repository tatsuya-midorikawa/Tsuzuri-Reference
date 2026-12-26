# リファインメント型（篩型）と `@newtype`

Tsuzuri は、値の論理条件を型レベルで静的に検証しつつ、実行時オーバーヘッドをゼロに保つ 3 つの仕組みを備えています。透過リファインメント型 `{ v: T | P }`、ノミナルリファインメント型 `@newtype`、および静的リファインメントコントラクト `@refines`・`@returns` です。これらすべての論理述語は内蔵ソルバーによってコンパイル時に検証され、単相化（モノモーフィゼーション）の前に完全に消去されるため、生成コードのメモリレイアウト・レジスタ表現・ABI は素の基底型 `T` と 1 ビット単位で一致します。

## 要点

- **透過リファインメント型 `{ v: T | P }`**: 任意の型位置に値の論理述語 `P` を記述できます。`{ v: T | P }` から基底型 `T` への忘却は暗黙かつ 0 命令で成立し、逆の精密化は内蔵ソルバーが証明できた場合のみ受理されます（未証明時は `E1003`）。
- **ノミナルリファインメント型 `@newtype`**: 基底型 `T` と同一のゼロコスト物理レイアウト（タグ 0 バイト）を保ったまま、型システム上で `T` や他の `@newtype` と厳密に区別されるノミナル型を定義します。随伴関数 `make`・`try_make`・`get`・`get_ref` が自動生成されます。
- **静的リファインメントコントラクト `@refines`・`@returns`**: 関数の引数同士の関係（`i >= 0 && i < xs.length` や `xs.length == ys.length` など）と戻り値の性質をコンパイル時に証明します。動的コントラクト `@requires`・`@ensures` と異なり、すべての `--contracts` モードで実行時検査命令を生成しません。
- **トラップ除去と整数区間ニッチ最適化**: 証明された範囲・非ゼロ条件は `@no_trap` 検査や配列境界チェック・除算トラップ・`@checked` オーバーフロー分岐の除去に直結します。さらに `Maybe<Port>` のような整数区間付き `@newtype` を包む共用体は、除外された整数値を `None` のタグとして再利用し、タグ 0 バイトの 4 バイト `i32` へ圧縮されます。
- **内蔵ソルバーによる決定的検証**: 外部 SMT ソルバープロセスは起動されず、コンパイラ内蔵の決定可能純粋断片ソルバーによって、ビット幅折り返しと IEEE 754 `NaN` の健全性を保ったまま高速に証明されます。

---

## 3 つの仕組みの使い分け

用途に応じて、次の 3 つを単独または組み合わせて使います。

| 仕組み | 構文 | 主な用途 | 型の区別 | 実行時コスト |
| --- | --- | --- | --- | --- |
| 透過リファインメント型 | `{ v: T \| P }` | 局所的な非ゼロ除数、正の数値、非空配列などの制約 | 基底型 `T` へ暗黙に忘却可（構造的） | 0（単相化前に完全消去） |
| ノミナルリファインメント型 | `@newtype type Name = { v: T \| P }` | ポート番号・パーセント・ドメイン ID などスマートコンストラクタ代替 | 基底型 `T` および他の `@newtype` と厳密に別型 | 0（`try_make` のみ実行時検査） |
| 静的リファインメントコントラクト | `@refines P` / `@returns \r -> Q` | 配列長と添字の紐付け、2 配列の等長保証、関数境界をまたぐ戻り値範囲 | 関数シグネチャの呼び出し義務・戻り値保証 | 0（全 `--contracts` モードで検査なし） |

```mermaid
flowchart LR
    Src["リファインメント付きソース<br/>{ v: T | P } / @newtype / @refines・@returns"] --> Check["型検査・内蔵ソルバー<br/>フロー精密化と静的証明"]
    Check -->|未証明| Err["コンパイルエラー<br/>E1003 / E1005 / E1033"]
    Check -->|証明済み| Facts["範囲事実の引き継ぎ<br/>@no_trap・境界/除算/@checked 除去・ニッチ圧縮"]
    Facts --> Erase["述語消去と単相化<br/>基底型 T と同一レイアウト・同一特殊化"]
    Erase --> IR["ゼロコスト LLVM IR / 機械語"]
```

---

## 透過リファインメント型 `{ v: T | P }`

### 構文・対象基底型・平坦化

任意の型位置（関数引数・戻り値・`let`・`let mut`・レコードフィールド・共用体ペイロード・タプル・配列やコレクションの要素・関数型・透過型エイリアス）に `{ v: T | P }` を記述できます。束縛変数名 `v` は任意の識別子を選べ、`P` は `bool` 型の純粋述語式です。

- **対象となる基底型 `T`**: 固定幅整数（`i8`〜`i128`・`ubyte` / `i8u`〜`i128u`）、2 進浮動小数点（`f16`〜`f128`）、10 進浮動小数点（`d32`〜`d128`）、固定小数点（`fix64<S>`・`fix128<S>`）、有理数（`r64`・`r128`）、`bool`、`char`・`utf8char`、配列 `[E]`・固定長配列 `[E; N]`、`Vec<E>`、`string`・`utf8string`、およびこれらを包む参照・タプル・レコード・共用体・関数型。
- **入れ子の平坦化**: `{ w: { v: T | P } | Q }` のように入れ子になったリファインメント型は、正規化時に `{ w: T | P[v := w] && Q }` へ平坦化されます。
- **ゼロコスト消去と単一単相化**: 単相化前に述語が消去されるため、`[i32]` と `[{ v: i32 | v > 0 }]` は同一の物理レイアウトを持ち、ジェネリック関数の単相化コードも 1 つに共有されます。

### サブタイピングとフロー精密化

リファインメント型の代入・受け渡しには、次のサブタイピング規則が適用されます。

- **忘却（`{ v: T | P } <: T`）**: リファインメント型は基底型 `T` を期待する場所へ暗黙かつ 0 命令で渡せます。
- **精密化（`T_src <: { v: T | Q }`）**: 内蔵ソルバーが現在のフロー事実と `T_src` の制約から `Q` を証明できる場合のみ受理されます。証明できない場合は `E1003`（`refinement_unproven`）が報告されます。
- **フロー事実の収集元**: `if` / `elif` / `else` の条件分岐、`match` の `when` ガード、`assert` 式、`for` の範囲ループ、および `Alias.try_make`・`Name.try_make` の `Some` アームで変数の範囲事実が自動的に精密化されます。
- **可変束縛と `ref mut` の不変性**: 型注釈のない `let mut x = e` は基底型へ推論されます。明示注釈した `let mut x: { v: T | P } = e` では初期化とすべての再代入で `P` の証明が要求され、不変条件を破壊しうる無リファインメント `ref mut T` への借用は拒否されます（`ref mut` はリファインメントについて不変です）。また、`let mut` への再代入や可変 `Vec` 等への `ref mut` 借用が起きた時点で、その変数の値と `.length` に関するフロー事実は直ちに無効化されます。
- **関数型の反変性**: `({ v: i32 | v > 0 } -> i32)` のように引数に制約を持つ関数を `(i32 -> i32)` へ変換すると呼び出し側の制約検査が失われるため、`E1003` で拒否されます。
- **`as` キャストの禁止**: `0i32 as { v: i32 | v > 0 }` のようにリファインメント型へ直接 `as` キャストできません（`E1003`）。基底型へキャストした後、`if` 分岐や `try_make` で値を検証します。

```tsuzuri run=15:40
type PosI32 = { v: i32 | v > 0 }

@no_trap
def safe_div :: i32 -> PosI32 -> i32 = \a d ->
    a / d

def half_or_zero :: i32 -> i32 = \x ->
    if x > 0 then safe_div 30 x else 0

def checked_div :: i32 -> i32 -> i32 = \a b ->
    match PosI32.try_make b with
    | Some d -> safe_div a d
    | None -> 0

$"{half_or_zero 2}:{checked_div 120 3}"
```

### 型エイリアスと `Alias.try_make`

トップレベルの透過型エイリアス `type Alias<...> = { v: T | P }` を宣言すると、同じモジュール内に同名のモジュールや型が衝突しない限り、動的変換関数 **`Alias.try_make :: own T -> Maybe<Alias>`** が自動生成されます。

- 右辺の述語に記述した定数名は、エイリアスを使う側ではなく宣言元のモジュール環境で解決されます。
- `type Below<const N: i64> = { v: i64 | v < N }` のように定数ジェネリックパラメータを持つエイリアスでは、使用箇所の定数実引数が述語内へ置換されます。

---

## ノミナルリファインメント型 `@newtype`

### 構文と自動生成される随伴関数

`@newtype` を `type` 宣言の直前に置くと、基底型 `T` と同じ実行時表現を保ったまま、型システム上で `T` や他の `@newtype` と厳密に区別されるノミナル型を定義できます。ドメインモデルの ID・ポート番号・パーセント値・非空配列などで、実行時コストゼロのスマートコンストラクタとして機能します。

```text
@newtype
[private] type Name<'a, const N: i64, ...> = { v: T | P }
    [deriving (Eq, Ord, Hash, Display, Default, Arbitrary, Encode, Decode)]

@newtype
[private] type Name = T
    [deriving (...)]
```

右辺にはリファインメント述語を省いた `= T` も書けます。宣言が受理されると、標準ライブラリの規約（[引数順序規約](../stdlib/conventions.md)）に沿った次の 4 つの随伴関数が自動生成されます。

| 随伴関数 | シグネチャ | 性質と実行時動作 |
| --- | --- | --- |
| `Name.make` | `own { v: T \| P } -> Name` | `pure`、`@no_alloc @no_copy @no_trap @terminates`、`const def` 可。述語 `P` の静的証明を要求し、実行時命令は 0 |
| `Name.try_make` | `own T -> Maybe<Name>` | `pure`、`const def` 可。実行時に `P` を検査し、真なら無複製ムーブで `Some`、偽なら解放して `None` を返す |
| `Name.get` | `own Name -> { v: T \| P }` | `pure`、`const def` 可。実行時命令は 0。述語 `P` の証明を保持したまま基底値を取り出す |
| `Name.get_ref` | `{ r } :: ref { r } Name -> ref { r } { v: T \| P }` | `pure`。実行時命令は 0。共有借用を射影する（不変条件を保護するため `ref mut` 射影は生成しない） |

```tsuzuri run=8080:443:0:true
@newtype
type Port = { v: i32 | v >= 1 && v <= 65535 } deriving (Eq, Ord, Hash, Display)

@newtype
type Percent = { v: i32 | v >= 0 && v <= 100 } deriving (Eq, Default)

let http = Port.make 8080
let r = Port.get_ref (ref http)
let https = match Port.try_make 443 with
    | Some p -> Port.get p
    | None -> 0
let zero_pct: Percent = Default.default()
let ordered = http > Port.make 443

$"{deref r}:{https}:{Percent.get zero_pct}:{ordered}"
```

### `deriving` の規則と制約

`@newtype` では標準の 8 クラスすべてを `deriving (...)` で自動生成できます。基底型への透過的な委譲と不変条件の保護を両立するため、各クラスには次の規則が適用されます。

| クラス | `@newtype` での動作と制約 |
| --- | --- |
| `Eq` / `Ord` / `Hash` / `Display` | 基底型 `T` の実装へそのまま委譲される（`Display` は型名を付けず基底値そのものを表示） |
| `Default` | 基底型 `T` の既定値（`0`・`0.0`・`false`・空配列など）が述語 `P` をコンパイル時に満たす場合のみ受理される。満たさない場合は `E1025`（`newtype_default_violates_refinement`） |
| `Encode` / `Decode` | `Encode` は基底型 `T` として直列化する。`Decode` は基底型をデコードした後に `Name.try_make` で検証し、述語を満たさない入力を `Json.ErrorKind.NumberRange` のエラーにする |
| `Arbitrary` | 述語なし `@newtype` は基底型の生成器へ委譲する。リファインメント付き `@newtype` は `i64` で表現可能な単一の連続整数区間が述語を満たすことを証明できる場合のみ受理され、穴のある選言や `v % 2 == 0` のような非区間述語は `E1025` で拒否される（`instance Arbitrary<Name>` を手動実装する） |

`@newtype` の宣言とカプセル化には次の制約があります。

- **宣言構文の制限（`E0002` `invalid_newtype_declaration`）**: `type` 宣言以外（`record` や `union` 等）への付与、重複した `@newtype`、リージョンパラメータや借用参照（`ref T`・`ref mut T`）を含む基底型、および基底型内部に入れ子になった透過リファインメント型は拒否されます。
- **不透明な表現の保護（`E1022`）**: 外部モジュールだけでなく同一モジュール内の手書き `instance` からも、随伴関数を通さずに内部表現を直接構築したりフィールド参照したりすることは禁止されています。
- **利用者定義 `Drop` の禁止（`E1016`）**: 基底型と同一のゼロコスト物理表現を保つため、`@newtype` に対して独自の `instance Drop<Name>` を実装できません。

### ゼロコスト表現と整数区間ニッチ最適化

`@newtype` の値表現は基底型 `T` と 1 ビット単位で同一です。タグバイトは一切付かず、配列 `[Port]` の要素ストライドも `[i32]` と一致します。ジェネリック関数でも述語と `@newtype` ラッパーが消去されるため、`[Port]` と `[i32]` は同一の単相化コードを共有します。

さらに、リファインメント付き整数 `@newtype` を単一ペイロードとする 2 ケース共用体（代表例は `Maybe<Port>`）では、**整数区間ニッチ最適化**が自動的に適用されます。

- `Port = { v: i32 | v >= 1 && v <= 65535 }` の場合、型システム上 `Port` は `65536` を取り得ません。除外された整数値のうち非ゼロのセンチネル値（この例では `65536`）が優先して `None` の表現に割り当てられ、`Maybe<Port>` 全体がタグ 0 バイトの **4 バイト `i32`** へ圧縮されます（通常の `Maybe<i32>` は 8 バイト）。
- `NonZeroI32 = { v: i32 | v != 0 }` のように `0` のみが除外される型では `0` がセンチネルになります。この場合は部分ムーブ時のゼロクリアと衝突しないよう、`Drop` を持つ兄弟フィールドを含む複合型での外側ニッチ伝播のみが安全に抑止されます。
- `record MaybeBox<'a> { value: Maybe<'a> }` のようなジェネリックレコード・共用体へ `Port` を具体化した際も、`MaybeBox<Port>` は `Maybe<Port>` のニッチ圧縮済みレイアウトを維持します。

---

## 静的リファインメントコントラクト `@refines` と `@returns`

### 構文と動的コントラクトとの違い

トップレベル関数（`def`・`pure def`・`const def`・`def rec`）の本体の先頭行に、**`@refines <bool式>`**（静的入口条件）と **`@returns \<結果名> -> <bool式>`**（静的出口条件）を記述できます。同じ関数に動的コントラクト `@requires`・`@ensures` を並記できます。

| 項目 | 静的コントラクト（`@refines` / `@returns`） | 動的コントラクト（`@requires` / `@ensures`） |
| --- | --- | --- |
| 検査時点 | コンパイル時（内蔵ソルバー） | 実行時（`--contracts check` / `test`）または外部 SMT（`tsuzuri prove`） |
| 違反時の挙動 | コンパイルエラー `E1003` | 実行時トラップ（`contract requires/ensures failed`） |
| 実行時コスト | 全 `--contracts` モードで常に 0 | `check` / `test` で条件式の評価コストが発生 |
| 最適化への利用 | `@no_trap` 証明、境界・除算・`@checked` トラップ除去に利用可 | 最適化の仮定には使わない |
| `const def` への付与 | 可 | 不可（`E1033`） |
| 自己末尾再帰と `own` ムーブ | 出口検査を挿入しないため、末尾ループ化と無複製ムーブを維持 | `@ensures` があると出口合流のため末尾ループ化されない |

`@refines` は呼び出し側で内蔵ソルバーが証明できなければ `E1003`（`refinement_precondition_unproven`）、`@returns` は早期 `return` を含むすべての終了経路で証明できなければ `E1003`（`refinement_postcondition_unproven`）となります。

```tsuzuri run=340:100
@no_trap
def at_safe :: i64 -> ref [i32] -> i32 = \i xs ->
    @refines i >= 0 && i < xs.length
    xs[i]

@no_trap
def dot_equal :: ref [i32] -> ref [i32] -> i32 = \xs ys ->
    @refines xs.length == ys.length
    let mut acc: i32 = 0
    for i in 0 ..< xs.length do
        acc = acc + xs[i] * ys[i]
    acc

@no_trap
def clamp_index :: i64 -> ref [i32] -> i64 = \i xs ->
    @refines xs.length > 0
    @returns \r -> r >= 0 && r < xs.length
    if i < 0 then 0
    elif i >= xs.length then xs.length - 1
    else i

def rec tail_count :: i64 -> i64 -> i64 -> i64 = \n acc limit ->
    @refines n >= 0 && acc >= 0 && acc <= limit && limit <= 10000000
    @returns \r -> r >= 0
    if n == 0 then acc
    else
        let next_acc = if acc < limit then acc + 1 else acc
        tail_count (n - 1) next_acc limit

let xs = [10, 20, 30, 40]
let ys = [1, 2, 3, 4]
let idx = clamp_index 99 (ref xs)
let sum = at_safe idx (ref xs) + dot_equal (ref xs) (ref ys)
$"{sum}:{tail_count 100 0 1000}"
```

上記の `at_safe` のように、処理対象 `xs` を末尾引数に置く標準ライブラリの引数順（`i` が先、`xs` が最後）のまま、`@refines` で添字と配列長の関係を表現できます。

### カリー化と部分適用の規則

Tsuzuri の関数はカリー化されているため、静的リファインメントコントラクトを持つ関数の部分適用には健全性を保つ規則があります。

- **単一引数のみを参照する `@refines`**: その引数が供給された適用段で証明が直ちに検査され、残りの引数に対する部分適用が許可されます。
- **複数引数を参照する `@refines`、または引数と戻り値を参照する `@returns`**: 直接の飽和呼び出し（`f a b`）および飽和パイプライン（`b |> f a`）でのみ呼び出せます。引数を分断する部分適用や、未適用の関数値としての取り出し（変数束縛・高階関数渡し等）は `E1005`（`dependent_refinement_partial_application`）で拒否されます。

### `@no_trap`・トラップ除去と `TSUZURI_RANGE_FLAGS`

`{ v: T | P }`・`@newtype`・`@refines`・`@returns` で証明された事実は、そのまま関数本体の静的効果検査 [`@no_trap`](../expressions/contracts-and-attributes.md#静的効果表明no_allocno_copyno_trapterminates) と LLVM コード生成のトラップ除去に引き継がれます。

- **配列・スライス境界チェックの除去**: `0 <= i && i < xs.length` が証明された `xs[i]` や、`xs.length == ys.length` 下での `0 ..< xs.length` ループ内の `ys[i]` から境界チェック分岐が除去されます。
- **除算・剰余トラップの除去**: 非ゼロかつ `MIN / -1` を起こさないことが証明された整数除数（例: `PosI32` や `{ d: i32 | d > 0 }`）、および非ゼロが証明された固定小数点 `fixW<S>`・有理数 `rW` 除数から除算トラップ分岐が除去されます。
- **`@checked` オーバーフロー分岐の除去**: 両オペランドの範囲から型の上下限内に収まることが証明された `@checked (a + b)` 等の整数演算では、オーバーフロー検査分岐が除去されます。
- **監査モード（`TSUZURI_RANGE_FLAGS=audit`）**: 環境変数 [`TSUZURI_RANGE_FLAGS`](../compiler/options.md#整数範囲証明フラグtsuzuri_range_flags) の既定値 `proven` では、これらのトラップ除去が有効になります。`TSUZURI_RANGE_FLAGS=audit` を指定すると、すべての前提事実と省略された分岐箇所に実行時検証命令が挿入され、範囲証明器の健全性を実行時に監査できます。

---

## 内蔵ソルバーの決定可能純粋断片と境界規則

### 述語に記述できる式と健全性

リファインメント述語（`{ v: T | P }`・`@refines`・`@returns`）はコンパイル時間の決定性を保証するため、外部ソルバーを使わず内蔵の区間・差分（ゾーン）ソルバーが扱える決定可能純粋断片に限定されています。断片外の式（副作用式、任意ユーザー関数呼び出し、ループなど）を記述すると `E1033`（`refinement_predicate_unsupported`）が報告されます。

| 分類 | 述語内で使用できる式 |
| --- | --- |
| 値・定数 | リテラル、`const` 定数、`const` 型パラメータ、スコープ内の不変変数・仮引数 |
| 論理・比較 | `==`、`!=`、`<`、`<=`、`>`、`>=`、`&&`、`||`、`!` |
| 整数・固定小数点演算 | `+`、`-`（整数・`fixW<S>`）、整数定数との `*`・`/`・`%`・`&`・`>>>`・`>>>>`、`Int.min`、`Int.max`、`Int.abs` |
| 浮動小数点・有理数 | 定数比較（`f16`・`f32`・`f64` は各型精度の正確な浮動小数点比較、`f128`・`d32`〜`d128`・`r64`〜`r128` は厳密な `0.0` との比較）、`Math.is_finite`、`Math.is_nan` |
| 長さプロパティ | 配列・固定長配列・`Vec`・文字列の `.length` |

数値の意味論を損なわないよう、内蔵ソルバーでは次の健全性規則と資源上限が適用されます。

- **ビット幅折り返しの健全性**: 固定幅整数の算術式は、モジュロ折り返しが発生しないことが型のビット幅上下限内で証明できた場合のみ数学的線形範囲へ変換されます。折り返しの可能性がある式では安全側（範囲未知）へ倒されます。
- **IEEE 754 `NaN` の健全性**: 浮動小数点の `x != 0.0` は `x` が `NaN` でないことを含意しないため、`!Math.is_nan x` は自動仮定されません。`x > 0.0` のような順序比較や明示的な `Math.is_finite x` / `!Math.is_nan x` は分岐・エイリアス・合流をまたいで追跡されます。
- **資源上限（`E1017` `refinement_solver_limit`）**: 述語の式ネスト深さ上限は **64**、1 関数あたりの追跡変数上限は **256** です。超過時はハングアップせず直ちに `E1017` が報告されます。

### FFI 境界とツール連携

- **FFI 境界の保護（`E1008` `refined_type_in_ffi`）**: 外部の C / WebAssembly コードは Tsuzuri のコンパイル時述語を保証できないため、次の宣言は `E1008` で拒否されます。
  - `export def` の引数に透過リファインメント型またはリファインメント付き `@newtype` を直接置くこと
  - `export def` に `@refines` を付与すること
  - `extern def` の戻り値に透過リファインメント型またはリファインメント付き `@newtype` を直接置くこと
  ホストから値を受け取る `export def` では基底型（`i32` 等）を受け取り、関数入口で `Port.try_make` 等によって検証します。
- **ツールチェーン連携**: `@newtype`・`@refines`・`@returns` は `tsuzuri doc` のドキュメント出力、LSP のホバー表示、および `.tzlib` パッケージ要約に保持されます。[`tsuzuri api-diff`](../compiler/stability.md#tsuzuri-api-diff-による公開-api-互換性検査) では、公開関数への `@refines` の追加（事前条件の厳格化）と `@returns` の削除（事後条件の弱体化）が `breaking` 変更として検出されます。

---

## 関連する診断コード

| コード | `kind` | 主な発生条件 |
| --- | --- | --- |
| `E0002` | `invalid_newtype_declaration` | `type` 以外への `@newtype`、重複指定、リージョン・借用参照・入れ子透過リファインメント型を含む基底型 |
| `E1003` | `refinement_unproven` | 式の値が期待される `{ v: T \| P }` の述語を満たすことを証明できない、または `as { v: T \| P }` の直接キャスト |
| `E1003` | `refinement_precondition_unproven` | 関数呼び出し箇所で呼び出し先の `@refines` を証明できない |
| `E1003` | `refinement_postcondition_unproven` | 関数本体の末尾または早期 `return` 経路で `@returns` を証明できない |
| `E1005` | `dependent_refinement_partial_application` | 複数引数 `@refines` または引数参照 `@returns` を持つ関数の部分適用・未適用関数値化 |
| `E1008` | `refined_type_in_ffi` | `export def` の引数・`@refines`、または `extern def` の戻り値へのリファインメント型・リファインメント付き `@newtype` の配置 |
| `E1016` | — | `@newtype` に対する利用者定義 `Drop` の実装 |
| `E1017` | `refinement_solver_limit` | 述語ネスト深さ上限（64）または 1 関数あたり追跡変数上限（256）の超過 |
| `E1022` | — | 随伴関数を通さない `@newtype` 内部表現への直接アクセス・構築 |
| `E1025` | `newtype_default_violates_refinement` | `@newtype` の `deriving (Default)` で基底型の既定値が述語を満たさない（`deriving (Arbitrary)` の非連続述語違反も `E1025`） |
| `E1033` | `refinement_predicate_unsupported` | 述語に決定可能純粋断片外の式を記述した |

## 関連項目

- [型システムの概要](overview.md)
- [判別共用体（union）](unions.md)
- [明示的型キャスト](casts.md)
- [型クラス](type-classes.md)
- [コントラクトと属性](../expressions/contracts-and-attributes.md)
- [借用と参照](../ownership/borrowing.md)
- [メモリレイアウトとアロケータ](../ownership/memory-layout.md)
- [ネイティブ連携と C ABI](../compiler/native-interop.md)
- [コンパイラオプションと環境変数](../compiler/options.md)
- [安定性と互換性ポリシー](../compiler/stability.md)
- [診断メッセージとエラーコード](../compiler/diagnostics.md)
