# TensorIO

`TensorIO` は、[`TensorCodec`](./tensor-codec.md) のシリアライズ・デシリアライズ処理をファイルシステム I/O と統合する opt-in 標準モジュールです。`.npy`・`.npz`・Safetensors・CSV / TSV ファイルの読み書きに加え、大容量の重みファイル等をヒープへコピーせずに直接参照する**読み取り専用メモリマップ（`MappedTensor`）**を提供します。ファイルを開く・読み書きする 16 関数にはパッケージ権限 `fs` が必要です。

ソースコード中に `TensorIO` 識別子が現れたときにのみ、[`Tensor`](../numeric/tensor.md)・`TensorCodec`・`TensorElement` とともに自動ロードされます。

## 要点

- `save_*` および `load_*` は [`File`](../sys/file.md) のバイナリ読み書きと `TensorCodec` を組み合わせた遅延 `IO` アクションを返します。`save_npy` が出力するファイルは NumPy の `np.save` とバイト単位で同一であり、`np.load` からそのまま読み込めます。
- `open_mmap_npy` や `open_mmap_safetensors` はファイルを OS の仮想アドレス空間へ読み取り専用でマッピングし、`TensorIO.view` によってデータ複製なしの `Tensor.View` を貸し出します（OS は実際にアクセスされたページのみをオンデマンドに読み込みます）。
- `MappedTensor` は `Drop` 実装を持つ非 `Copy` 所有ハンドルであり、スコープ終了時に 1 回だけマッピングを解除します。`TensorIO.view` が返すビューはリージョンによって `MappedTensor` の生存期間に紐づけられるため、アンマップ後のダングリング参照はコンパイル時に `E1013` / `E1014` で静的に阻止されます。
- 失敗はすべて `union TensorIO.Error = Io of Os.Error | Codec of TensorCodec.Error | Unmappable of string`（`Display` 実装）として返されます。
- WebAssembly 環境にはファイルマッピング機構がないため、`--wasm-host wasi` では通常の `save_*` / `load_*` が動作し、`open_mmap_*` は `Io` エラーを返します（ホスト import なしの既定 `wasm32` では `File` と同様に `E2000` となります）。

## ファイルの読み書き（`save_*` / `load_*`）

```tsuzuri run=saved%0A[2,%202]%20[1,%202,%203,%204]%0A["weights",%20"labels"]%20[7,%208]%0Anot%20found
def path_error :: ref TensorIO.Error -> string
fn path_error error =
    match error with
    | TensorIO.Io reason -> (match reason.kind with | Os.NotFound -> "not found" | _ -> "io")
    | _ -> Display.display error

let t = Tensor.of_array [2, 2] [1.0, 2.0, 3.0, 4.0]
let view = Tensor.view t
let! saved = TensorIO.save_npy "weights.npy" (ref view)
do! IO.writeln (match saved with
    | Result.Ok _ -> "saved"
    | Result.Error error -> Display.display error)

let! loaded = TensorIO.load_npy "weights.npy"
let weights: Result<Tensor<f64>, TensorIO.Error> = loaded
match weights with
| Result.Ok tensor ->
    let read = Tensor.view tensor
    do! IO.writeln $"{Tensor.shape read} {Tensor.as_array tensor}"
| Result.Error error -> do! IO.writeln (Display.display error)

// 要素型の異なる複数のテンソルは Raw に変換して単一のアーカイブへ格納する
let labels = Tensor.of_array [2] [7i64, 8i64]
let tensors = [("weights", TensorCodec.to_raw (ref view)), ("labels", TensorCodec.to_raw (Tensor.view labels))]
let! _packed = TensorIO.save_npz_compressed "model.npz" (ref tensors)
let! opened = TensorIO.load_npz "model.npz"
match opened with
| Result.Ok archive ->
    let found: Result<Tensor<i64>, TensorCodec.Error> = TensorCodec.archive_get "labels" archive
    do! IO.writeln $"{TensorCodec.archive_names archive} {Tensor.to_array (Result.get found)}"
| Result.Error error -> do! IO.writeln (Display.display error)

let! missing = TensorIO.load_npy_raw "missing.npy"
let! _a = File.remove "weights.npy"
let! _b = File.remove "model.npz"
match missing with
| Result.Ok _ -> IO.writeln "ok"
| Result.Error error -> IO.writeln (path_error error)
```

- **要素型の決定**: `load_npy` や `load_csv` の要素型は受け取り側の型注釈（例: `Result<Tensor<f64>, TensorIO.Error>`）から決定され、ファイル側の `dtype` と異なる場合は `Codec (DtypeMismatch ...)` となります。事前に `dtype` が分からない `.npy` ファイルを読む際は `load_npy_raw` を使用します。
- **エンコードの評価タイミング**: `save_*` 系関数は `IO` アクションを構築する時点でビューをバイト列へシリアライズするため、アクション構築後に元配列を書き換えても出力ファイルの内容には影響しません。なお、`IO` コンピュテーション式の `let!` をまたいで一時値の借用は保持できないため、ビューや配列は先に `let` で束縛してから `(ref view)` として渡します。
- **アーカイブと文字コード**: `load_npz` および `load_safetensors` は [`TensorCodec.Archive`](./tensor-codec.md#npz-と-archive) を返します。また `load_csv` はファイルが妥当な UTF-8 でない場合に `Codec (CsvParseError (0, ...))` を返します。

## 読み取り専用メモリマップ（`MappedTensor`）

`TensorIO.open_mmap_npy path` は `.npy` ファイル全体を読み取り専用でメモリマップし（POSIX は `mmap`、Windows は `CreateFileMappingW` / `MapViewOfFile`）、要素データをコピーすることなくヘッダーのみを検証します。続く `TensorIO.view` により、マッピングされたメモリ領域を直接参照するゼロコピーの `Tensor.View` を取得できます。

```tsuzuri run=float64%20[2,%203]%2015%205%0Aexpected%20dtype%20float32,%20found%20float64%0A15
let t = Tensor.init [2, 3] (\i -> to_float i)
let view = Tensor.view t
let! _saved = TensorIO.save_npy "big.npy" (ref view)

let! opened = TensorIO.open_mmap_npy "big.npy"
match opened with
| Result.Ok mapped ->
    // ビューは mapped を共有借用し、要素データのコピーは一切発生しない
    let elements: Tensor.View<f64> = TensorIO.view (ref mapped)
    let total = Tensor.fold (\sum value -> sum + value) 0.0 (ref elements)
    do! IO.writeln $"{TensorCodec.dtype_name (TensorIO.mapped_dtype (ref mapped))} {TensorIO.mapped_shape (ref mapped)} {total} {deref (Tensor.at [1, 2] (ref elements))}"
| Result.Error error -> do! IO.writeln (Display.display error)

// オープン時に期待する dtype もあわせて検査する
let! typed = TensorIO.open_mmap_npy_as TensorCodec.F32 "big.npy"
match typed with
| Result.Ok _ -> do! IO.writeln "ok"
| Result.Error error -> do! IO.writeln (Display.display error)

// IO 連鎖の途中では、スコープ内でマップとアンマップを完結させる with_mmap_npy が便利
let! summed = TensorIO.with_mmap_npy "big.npy" (\mapped ->
    let elements: Tensor.View<f64> = TensorIO.view mapped
    Tensor.fold (\sum value -> sum + value) 0.0 (ref elements))
let! _removed = File.remove "big.npy"
match summed with
| Result.Ok total -> IO.writeln total
| Result.Error error -> IO.writeln (Display.display error)
```

### メモリマップ可能なファイルの条件

- **エンディアンとアライメント**: 要素が**リトルエンディアン**（1 バイト型はエンディアン無関係）であり、かつファイル先頭からのデータ開始オフセットが**要素サイズのアライメント境界に整列**している必要があります（`np.save` および `TensorIO.save_npy` の出力は 64 バイト境界に整列しています）。ビッグエンディアンや非整列オフセットのファイルは `Unmappable` となります（コピーを伴う `load_npy` では読み込み可能です）。
- **`bool` 要素のビットパターン検証**: `bool` 型のファイルについては、`0` または `1` 以外の不正なバイト値が含まれていないことをオープン時に 1 回走査して検証します（不正バイトがある場合は `Unmappable`）。
- **通常ファイル限定（FIFO 等での非ブロック保証）**: マッピング対象は通常ファイル（regular file）に限られます。ディレクトリ・名前付きパイプ（FIFO）・デバイスファイルを指定した場合はブロックすることなく即座に `Io` エラーとして拒否されます。
- **列優先（Fortran 順）と Safetensors 対応**: Fortran 順の `.npy` ファイルも転置コピーを行わず、列優先ストライドを持つ `Tensor.View` としてそのままゼロコピーで公開されます。また `open_mmap_safetensors name path` は Safetensors ファイル全体のヘッダー整合性を検証したうえで、指定名テンソルの領域をマッピングします。

### リージョンによる寿命保証と注意点

`TensorIO.view` のシグネチャ `ref { r } MappedTensor -> Tensor.View<'a> { r }` により、返却されたビューの生存期間は借用元の `MappedTensor` を決して超えられません。

```text
def leak :: own TensorIO.MappedTensor -> Tensor.View<f64>
fn leak mapped = TensorIO.view (ref mapped)
// error[E1013]: cannot return a reference to a local value
```

- ビューが生存している間に `MappedTensor` をムーブまたは破棄しようとすると `E1014` で拒否されます。
- `TensorIO.view` の戻り値型 `'a` がファイル側の実際の `dtype` と一致しない場合は、要素アクセス前に**実行時トラップ**となります。事前に `mapped_dtype` で確認するか、`open_mmap_npy_as` を用いて `Result` として検査してください。
- `MappedTensor` は `Drop` 型であるため、`IO` コンピュテーション式の `let!` 境界をまたいで保持することはできません（`E1005`）。オープン直後の `match` アーム内で処理を終えるか、コールバック完了時に確実にアンマップする `with_mmap_npy` を使用します。
- マッピング中に外部プロセスが対象ファイルを切り詰めた（truncate）場合、失われたページへアクセスした時点で OS シグナル（`SIGBUS` 等）によりプロセスが終了します（POSIX `mmap` の仕様。Windows ではマップ中のファイル切り詰め自体が OS により拒否されます）。なお、書き込み可能なメモリマップは提供していません。

## エラー型（`TensorIO.Error`）

| エラーケース | 発生条件 |
| --- | --- |
| `Io error` | ファイルシステムや OS レベルの失敗（`Os.Error`：ファイル不在、権限不足、通常ファイル以外の指定、WASI でのマップ要求等） |
| `Codec error` | フォーマット不正または期待する `dtype` との不一致（`TensorCodec.Error`） |
| `Unmappable reason` | ファイル自体は妥当だがゼロコピーでマップできない（ビッグエンディアン、要素境界の非整列、`0` / `1` 以外のバイトを含む `bool`） |

## 引数の順序

[標準ライブラリの設計規約](../conventions.md)に従い、書き出し対象のビュー・`Raw`・テンソル配列、および読み取り対象の `MappedTensor` が常に**最後の引数**となります。ファイルパス・オプション・メタデータ・エントリ名はその前に置きます（例: `save_npy path view`、`save_csv options path view`、`save_safetensors_with metadata path tensors`、`open_mmap_npy_as dtype path`、`open_mmap_safetensors name path`、`with_mmap_npy path body`）。

## 公開関数一覧（全 19 関数）

### 1. ファイル読み書き（12 関数、要 `fs` 権限）

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `TensorIO.save_npy` | `(TensorElement<'a>, Copy<'a>) => own string -> ref Tensor.View<'a> -> IO<Result<unit, Error>>` | テンソルビューを `.npy` ファイルへ書き出す |
| `TensorIO.load_npy` | `TensorElement<'a> => own string -> IO<Result<Tensor<'a>, Error>>` | `.npy` ファイルを期待型 `'a` のテンソルとして読み込む |
| `TensorIO.save_npy_raw` | `own string -> ref TensorCodec.Raw -> IO<Result<unit, Error>>` | 型消去表現 `Raw` を `.npy` ファイルへ書き出す |
| `TensorIO.load_npy_raw` | `own string -> IO<Result<TensorCodec.Raw, Error>>` | `.npy` ファイルをファイル側の `dtype` のまま `Raw` として読み込む |
| `TensorIO.save_npz` | `own string -> ref [(string * TensorCodec.Raw)] -> IO<Result<unit, Error>>` | 名前付きテンソル列を無圧縮 `.npz` ファイルへ書き出す |
| `TensorIO.save_npz_compressed` | `own string -> ref [(string * TensorCodec.Raw)] -> IO<Result<unit, Error>>` | 名前付きテンソル列を DEFLATE 圧縮 `.npz` ファイルへ書き出す |
| `TensorIO.load_npz` | `own string -> IO<Result<TensorCodec.Archive, Error>>` | `.npz` ファイルを読み込んで `Archive` を構築 |
| `TensorIO.save_safetensors` | `own string -> ref [(string * TensorCodec.Raw)] -> IO<Result<unit, Error>>` | 名前付きテンソル列を Safetensors ファイルへ書き出す |
| `TensorIO.save_safetensors_with` | `ref [(string * string)] -> own string -> ref [(string * TensorCodec.Raw)] -> IO<Result<unit, Error>>` | `__metadata__` 付きで Safetensors ファイルへ書き出す |
| `TensorIO.load_safetensors` | `own string -> IO<Result<TensorCodec.Archive, Error>>` | Safetensors ファイルを読み込んで `Archive` を構築 |
| `TensorIO.save_csv` | `Display<'a> => own TensorCodec.CsvOptions -> own string -> ref Tensor.View<'a> -> IO<Result<unit, Error>>` | 0〜2 次元ビューを CSV / TSV ファイルへ書き出す |
| `TensorIO.load_csv` | `Parse<'a> => own TensorCodec.CsvOptions -> own string -> IO<Result<Tensor<'a>, Error>>` | CSV / TSV ファイルを 2 次元テンソルとして読み込む |

### 2. 読み取り専用メモリマップ（7 関数）

`open_mmap_*` および `with_mmap_npy` の 4 関数はパッケージ権限 `fs` を要します。マッピング済みハンドルに対する `mapped_dtype`・`mapped_shape`・`view` の 3 関数は権限不要の純粋参照操作です。

| 関数 | シグネチャ | 説明 |
| --- | --- | --- |
| `TensorIO.open_mmap_npy` | `own string -> IO<Result<MappedTensor, Error>>` | `.npy` ファイルを読み取り専用でメモリマップする |
| `TensorIO.open_mmap_npy_as` | `own TensorCodec.Dtype -> own string -> IO<Result<MappedTensor, Error>>` | 期待する `Dtype` の一致も検証して `.npy` をメモリマップする |
| `TensorIO.open_mmap_safetensors` | `own string -> own string -> IO<Result<MappedTensor, Error>>` | Safetensors 内の指定名テンソル（`name`・`path` の順）をメモリマップする |
| `TensorIO.with_mmap_npy` | `Capture<'a> => own string -> own (ref MappedTensor -> 'a) -> IO<Result<'a, Error>>` | `.npy` をマップしてコールバックを実行し、戻る前に確実にアンマップする |
| `TensorIO.mapped_dtype` | `ref MappedTensor -> TensorCodec.Dtype` | マッピング済みテンソルの `Dtype` を取得 |
| `TensorIO.mapped_shape` | `ref { r } MappedTensor -> ref { r } [i64]` | マッピング済みテンソルの形状スライスを共有借用で取得 |
| `TensorIO.view` | `TensorElement<'a> => ref { r } MappedTensor -> Tensor.View<'a> { r }` | データコピーなしの読み取り専用 `Tensor.View` を取得（型不一致時はトラップ） |

## 関連項目

- [TensorCodec](./tensor-codec.md)
- [Tensor](../numeric/tensor.md)
- [File](../sys/file.md)
- [Os](../sys/os.md)
- [ライフタイムとリージョン](../../ownership/lifetimes.md)
- [Drop と自動リソース解放](../../ownership/drop.md)
- [標準ライブラリの設計規約と引数順序](../conventions.md)
