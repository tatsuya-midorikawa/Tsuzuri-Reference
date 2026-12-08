# Blas / Lapack

`Blas` と `Lapack` は、プログラムがリンクする外部の BLAS・LAPACK ライブラリ（Apple Accelerate、OpenBLAS、Intel MKL、BLIS など）を呼び出す、明示バックエンドの opt-in 標準モジュールです。大規模な行列積と行列分解で、ライブラリが持つ SIMD・キャッシュブロッキング・マルチスレッドの実装をそのまま利用できます。

移植可能でビット単位に再現する純 Tsuzuri の実装は `Linalg` モジュールの側にあり、この 2 つのモジュールとは名前で分かれています。入出力の多次元配列とビューについては [`Tensor`](tensor.md)、複素数型については [`Complex`](complex.md)、`extern` で配列を C の関数へ渡す仕組みについては[ネイティブ連携](../../compiler/native-interop.md#数値バッファblaslapackfftw-との接続)を参照してください。

## 要点

- **明示的な選択**: `Linalg` の関数が外部ライブラリを呼ぶことはなく、`Blas`・`Lapack` の関数が `Linalg` へ切り替わることもありません。自動選択とフォールバックはありません。
- **ライブラリは利用者がリンクする**: ツールチェーンはライブラリを同梱しません。リンクしないまま関数に到達するプログラムは、リンクエラー `E2002` で失敗します。
- **ネイティブ専用**: WebAssembly では、到達した呼び出しが `E1008`（`abi_native_only`）になります。
- **依存は呼んだプログラムだけ**: `Blas`・`Lapack` の関数に到達しないプログラムは、モジュール名を書いていても、生成コードとリンクに外部ライブラリの依存を持ちません。
- **丸めはライブラリのもの**: FMA、和の順序、スレッド数がライブラリやマシン環境によって変わるため、`Linalg` の結果とも、実行ごとにも、ビットが一致するとは限りません。
- **失敗は `Result`**: 形・階数・特異行列などの失敗は、トラップではなく `Result<_, Blas.Error>`・`Result<_, Lapack.Error>` で返ります。

## ライブラリのリンク

| 環境 | CLI | `Tsuzuri.toml` |
| --- | --- | --- |
| macOS（Accelerate） | `tsuzuri run . --framework Accelerate` | `[native]`<br>`frameworks = ["Accelerate"]` |
| OpenBLAS を持つ環境 | `tsuzuri run . -l openblas` | `[native]`<br>`libraries = ["openblas"]` |
| 別の場所にあるライブラリ | `-L DIR -l NAME` または `--link PATH` | `[native]` の `search`・`libraries`・`link` |

- 呼び出すのは、整数が 32 bit の **LP64 インターフェース**です。`Blas` は CBLAS（`cblas_sgemm`・`cblas_dgemm`・`cblas_cgemm`・`cblas_zgemm`）、`Lapack` は Fortran のシンボル（`dgesv_`・`dpotrf_`・`dgesdd_`・`dsyevd_`）を使います。整数が 64 bit の ILP64 だけを持つライブラリは使えません。
- `Lapack` は、文字の引数（`uplo`・`jobz`）の隠れた長さを、gfortran の呼び出し規約どおり引数の末尾に渡します。隠れた長さを取らないライブラリ（Accelerate）は、それを無視します。
- ライブラリをリンクしていないときのエラーは、未解決のシンボルの名前と、リンクの方法を示します。

```text
error[E2002]: ... unresolved symbols: cblas_dgemm; link the objects or libraries that define them with --link PATH, -l NAME and -L DIR, or list them under [native] in Tsuzuri.toml (...); 'Blas' and 'Lapack' call a BLAS and LAPACK library that the program links: add '--framework Accelerate' on macOS or '-l openblas' (or 'frameworks' or 'libraries' under [native]), or use the portable 'Linalg'
```

## 引数の順序

[標準ライブラリの設計規約](../conventions.md)に従い、演算対象のテンソルビュー `ref Tensor.View` を最後の引数に取ります。`Blas.matmul left right` と `Lapack.solve coefficients rhs` のように 2 つのビューを取る関数は、数式の順（`left * right`、`A * X = B` の `A`、`B`）です。

## 基本的な使い方

次の例は型検査だけを行います。実行するには、上の表のとおりライブラリをリンクしてください。

```tsuzuri
let a = Tensor.of_array [2, 3] [1.0, 2.0, 3.0, 4.0, 5.0, 6.0]
let b = Tensor.of_array [3, 2] [7.0, 8.0, 9.0, 10.0, 11.0, 12.0]
let va = Tensor.view (ref a)
let vb = Tensor.view (ref b)
match Blas.matmul (ref va) (ref vb) with
| Result.Ok c -> Tensor.to_array c               // [58, 64, 139, 154]
| Result.Error _ -> []
```

連立一次方程式 $3x + y = 5$、$x + 2y = 5$ を解く例です。

```tsuzuri
let a = Tensor.of_array [2, 2] [3.0, 1.0, 1.0, 2.0]
let b = Tensor.of_array [2] [5.0, 5.0]
let va = Tensor.view (ref a)
let vb = Tensor.view (ref b)
match Lapack.solve (ref va) (ref vb) with
| Result.Ok x -> Tensor.to_array x               // [1, 2]
| Result.Error problem -> []
```

同じ式を `Linalg.matmul`・`Linalg.solve` に書き換えると、外部ライブラリなしで、どのターゲットでも同じビットの結果になります。速度が必要な箇所だけを `Blas`・`Lapack` にする、という使い分けができます。

## `Blas` の関数（全 4 関数）

| 関数 | 型シグネチャ | 呼び出すルーチン |
| --- | --- | --- |
| `Blas.matmul` | `ref Tensor.View<f64> -> ref Tensor.View<f64> -> Result<Tensor<f64>, Blas.Error>` | `cblas_dgemm` |
| `Blas.matmul_f32` | `ref Tensor.View<f32> -> ref Tensor.View<f32> -> Result<Tensor<f32>, Blas.Error>` | `cblas_sgemm` |
| `Blas.matmul_complex` | `ref Tensor.View<Complex<f64>> -> ref Tensor.View<Complex<f64>> -> Result<Tensor<Complex<f64>>, Blas.Error>` | `cblas_zgemm` |
| `Blas.matmul_complex_f32` | `ref Tensor.View<Complex<f32>> -> ref Tensor.View<Complex<f32>> -> Result<Tensor<Complex<f32>>, Blas.Error>` | `cblas_cgemm` |

### オペランドの形状

オペランドは、ベクトル（1 軸）か行列（2 軸）です。結果の形状は、`Linalg.matmul` のベクトルと行列の場合と同じです。

| 左 | 右 | 結果 |
| --- | --- | --- |
| `[m, k]` | `[k, n]` | `[m, n]` |
| `[m, k]` | `[k]`（列として扱う） | `[m]` |
| `[k]`（行として扱う） | `[k, n]` | `[n]` |
| `[k]` | `[k]` | `[]`（内積。複素数でも共役を取りません） |

- 3 軸以上のバッチと 0 軸のテンソルは `Blas.Error.InvalidRank` です。バッチの積には `Linalg.matmul` を使います。
- 内側の長さが合わないと `Blas.Error.ShapeMismatch (left, right)` です。
- 要素のない積（どれかの長さが 0）は、ライブラリを呼ばずに 0 のテンソルを返します。

### コピーなしで渡るビュー

次のビューは、要素をコピーせずにライブラリへ渡ります。行列積の入力のコピーは発生しません（結果の `Tensor` は新しく確保します）。

- 所有する `Tensor` の `Tensor.view`
- その転置 `Tensor.transpose`（BLAS の転置フラグを使います）
- それらの、先頭の列からの列の範囲（`Tensor.narrow 1 0 count`。BLAS の先頭次元 `lda` を使います）
- 等間隔のベクトル（左なら行、右なら列として、間隔を `lda` に使います）

条件は「ビューがバッファの先頭要素から始まり、行優先の行列（列が連続し、行ストライドが列数以上）か、その転置である」ことです。それ以外のビュー（先頭がバッファの途中にある、ストライドが負か 0、列方向に非連続）は、先に行優先の行列へコピーしてから渡します。どちらの経路でも結果は同じです。

## `Lapack` の関数（全 5 関数）

| 関数 | 型シグネチャ | 呼び出すルーチン |
| --- | --- | --- |
| `Lapack.solve coefficients rhs` | `ref Tensor.View<f64> -> ref Tensor.View<f64> -> Result<Tensor<f64>, Lapack.Error>` | `dgesv`（部分ピボットの LU 分解） |
| `Lapack.cholesky` | `ref Tensor.View<f64> -> Result<Tensor<f64>, Lapack.Error>` | `dpotrf` |
| `Lapack.svd` | `ref Tensor.View<f64> -> Result<(Tensor<f64> * Tensor<f64> * Tensor<f64>), Lapack.Error>` | `dgesdd`（分割統治法） |
| `Lapack.svd_full` | 同上 | `dgesdd` |
| `Lapack.eigh` | `ref Tensor.View<f64> -> Result<(Tensor<f64> * Tensor<f64>), Lapack.Error>` | `dsyevd`（分割統治法） |

- **`solve`**: `coefficients` は `[n, n]` の行列です。右辺が `[n]` なら結果も `[n]`、`[n, k]` なら結果も `[n, k]` です。特異行列は `Lapack.Error.SingularMatrix` です。
- **`cholesky`**: 対称正定値行列 $A$ に対して、$A = L L^{\mathsf T}$ を満たす下三角行列 $L$（対角より上は 0）を返します。オペランドの下三角だけを読みます。正定値でない行列は `Lapack.Error.NotPositiveDefinite` です。
- **`svd`**: `[m, n]` の行列 $A = U \operatorname{diag}(S) V^{\mathsf T}$ の `(U, S, Vt)` を返します。$k = \min(m, n)$ として、`U` は `[m, k]`、`S` は降順の `[k]`、`Vt` は `[k, n]` です。**`svd_full`** は、正方の直交行列 `U [m, m]` と `Vt [n, n]` を返します。
- **`eigh`**: 対称行列の `(W, V)` を返します。`W [n]` は昇順の固有値、`V [n, n]` は列が正規直交の固有ベクトルで、$A V = V \operatorname{diag}(W)$ を満たします。オペランドの下三角だけを読みます。
- 行列は 2 軸で、バッチはありません。LAPACK は列優先の配列を上書きするので、オペランドは必ずコピーされます（計算量 $O(n^3)$ に対して $O(n^2)$ のコピーです）。
- 特異ベクトルと固有ベクトルの符号はライブラリのもので、`Linalg.svd`・`Linalg.eigh` と違うことがあります。

```tsuzuri
let a = Tensor.of_array [2, 2] [2.0, 1.0, 1.0, 2.0]
let va = Tensor.view (ref a)
match Lapack.eigh (ref va) with
| Result.Ok (w, _) -> Tensor.to_array w          // [1, 3]
| Result.Error _ -> []
```

## エラー

どちらの `Error` も `Eq` と `Display` を実装します。

| ケース | モジュール | 条件 |
| --- | --- | --- |
| `ShapeMismatch ([i64] * [i64])` | `Blas`・`Lapack` | オペランドの形状が合わない |
| `InvalidRank i64` | `Blas`・`Lapack` | オペランドの軸数が、関数の想定する軸数と一致しない |
| `DimensionTooLarge i64` | `Blas`・`Lapack` | 軸の長さ（`Lapack` では作業領域の大きさも）が 2147483647 を超える |
| `NotSquare [i64]` | `Lapack` | 正方行列が必要な関数に、正方でない行列を渡した |
| `SingularMatrix` | `Lapack` | `solve` の係数行列が特異 |
| `NotPositiveDefinite` | `Lapack` | `cholesky` の行列が正定値でない |
| `DidNotConverge` | `Lapack` | `svd`・`svd_full`・`eigh` の反復が収束しない |
| `IllegalArgument i64` | `Lapack` | ライブラリ自身が、その番号の引数を拒否した（ルーチンの `info` が負） |

## 効果と権限

- 関数は `extern` の効果を持ちます。`pure def` から呼ぶと `E1029` です。
- 権限は `ffi` です。`[capabilities]` で `ffi` を許可していないパッケージが `Blas`・`Lapack` の関数を参照すると `E1036` になります。[`tsuzuri audit`](../../compiler/cli.md) は、関数を参照した位置を `ffi` の使用として報告します（宣言は標準ライブラリのもので `@trusted` なので、パッケージの `extern` の行には出ません）。
- tzroutine の中から呼ぶと、呼び出しの間、その OS スレッドはブロッキングの境界の中に入ります（ほかの `extern` と同じ）。ライブラリが内部で使うスレッドの数は、ライブラリの設定（`VECLIB_MAXIMUM_THREADS`・`OPENBLAS_NUM_THREADS` など）で決まります。

## 現在の制限事項

- `f32` と複素数の LAPACK のルーチン、`gemm` 以外の BLAS のルーチン（`gemv`・`dot`・`syrk` など）、出力を既存のバッファへ書く形、バッチはありません。
- 入力の `NaN`・無限大は検査しません（結果はライブラリのもの）。
- ILP64 のライブラリ、WebAssembly には対応しません。
- 必要なルーチンは、[`extern` の数値バッファ](../../compiler/native-interop.md#数値バッファblaslapackfftw-との接続)の書き方で、利用者のコードに宣言できます。

## 関連項目

- [Tensor](tensor.md)、[Complex](complex.md)
- [ネイティブ連携](../../compiler/native-interop.md)
- [標準ライブラリの設計規約](../conventions.md)
