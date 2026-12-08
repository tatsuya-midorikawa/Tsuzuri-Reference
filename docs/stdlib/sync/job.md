# Job

`Job<'a>` は、新しい `tzroutine` で 1 個の計算を実行し、その単一の結果を 1 回だけ受け取るためのハンドルです。型の異なる複数の並行処理を起動してそれぞれの結果を待つ場面で、容量 1 の [Channel](./channel.md) の生成・複製・送信・受信の定型記述を不要にし、送信漏れと二重待機を型検査で防ぎます。

`Job` は名前を参照したプログラムにのみ読み込まれるオプトイン標準モジュールです。

## 要点

- `Job.spawn work` は所有クロージャ [`Owned.Function<unit, 'a>`](../memory/owned.md) を新しい `tzroutine` ですぐに起動し、完了を待たずに `Job<'a>` を返す。
- `Job.wait job` は完了まで待ってハンドルを消費し、結果をムーブで返す。同じ `Job` をもう一度待つと `E1012`（ムーブ済みの値の使用）。
- `Job.try_wait job` はブロックせずに完了を確かめ、完了していれば `Result.Ok value`、未完了なら `Result.Error job` でハンドルを返す。
- `Job.into_channel job` はハンドルを消費して受信端 `ReceiveOnly<'a>` に変え、[`select`](../../concurrency/select.md) 式でタイマーやほかのチャネルと同時に待てるようにする。
- `wait` せずに `Job` を破棄しても呼び出し元はブロックしない。子の `tzroutine` は完走し、受け取られなかった値は 1 回だけ破棄される。外側の境界（`main`・`export`・`test`・`bench`）は起動済みの `tzroutine` の完了を待つ。

## 基本的な使い方

`Job.spawn` は起動するだけで待たないため、複数の処理を先に起動してから順に `Job.wait` で結果を受け取れます。結果の型はジョブごとに異なってかまいません。

```tsuzuri run=hello%207
let left = Job.spawn (Owned.function (\() -> "hello"))
let right = Job.spawn (Owned.function (\() -> 3 + 4))
$"{Job.wait left} {Job.wait right}"
```

### 完了の確認（`try_wait`）

`Job.try_wait` は未完了のときハンドルを `Result.Error` で返すので、ほかの処理を進めてから改めて待てます。

```tsuzuri run=done
let ch: Channel<string> = Channel.make 1
let tx = Channel.share ch
let job = Job.spawn (Owned.function (\() -> Maybe.default_value "" (Channel.recv ch)))
match Job.try_wait job with
| Result.Ok v -> v
| Result.Error pending ->
    Channel.send tx "done"
    Job.wait pending
```

### `select` での待機（`into_channel`）

`Job.into_channel` が返す受信端は容量 1 で、単一の結果を送った直後に閉じられます。タイムアウトと組み合わせる例です。

```tsuzuri run=fast
let rx = Job.spawn (Owned.function (\() -> "fast")) |> Job.into_channel
let timer = Timer.create (60 * Time.second())
let timeout = Timer.channel timer
select
| recv item from rx ->
    let _stopped = Timer.stop timer
    Maybe.default_value "" item
| recv _ from timeout -> "timeout"
```

## 所有権・効果・ターゲット

- `Job<'a>` は `{ rx: ReceiveOnly<'a> }` を保持する非 `Copy` のオペークレコードです。利用者のコードからの構築・フィールドの参照・パターンでの分解・レコード更新は `E1022` です。`Send` かつ `Sync` で、再利用できる関数値への捕捉は `E1005` です（`tzroutine { ... }` や `Owned.function` へのムーブはできます）。
- `Job.spawn` は `Owned.Function` を要求するため、借用の捕捉は `E1013` です。`pinned`・`main_thread` の効果を持つ処理の起動も `E1013`（`pinned_code_spawned`・`main_thread_code_spawned`）です。
- 効果: `Job.spawn` は `task` と `alloc`（`pure def` の中は `E1029`、`@no_alloc` の中は `E1031`）、`Job.wait` は不純な呼び出し（`pure def` の中は `E1029`）です。OS の権限は要りません。
- 対応ターゲットはネイティブ 5 環境と `--target wasm32 --wasm-feature jspi` です。`jspi` のない WebAssembly・`--wasm-feature threads`・`--freestanding`・`--trap-mode return` では `E2000` です。

## 引数の順序

`Job` の公開関数は、`spawn` を除いてすべて操作対象の `Job<'a>` だけを引数に取ります（`spawn` は対象を取らない構築関数です）。どれも 1 引数なので、パイプライン（`job |> Job.wait`）でも書けます。詳細は [引数の順序](../conventions.md) を参照してください。

## API リファレンス

| 名前 | 種別 / 型シグネチャ | 説明 |
| --- | --- | --- |
| `Job<'a>` | 型（オペークレコード、非 `Copy`, `Send`, `Sync`） | 単一の結果を 1 回だけ受け取る並行ジョブのハンドル |
| `Job.spawn` | `Send<'a> => own Owned.Function<unit, 'a> -> Job<'a>` | `work` を新しい `tzroutine` ですぐに起動し、待たずにハンドルを返す |
| `Job.wait` | `own Job<'a> -> 'a` | 完了まで待ってハンドルを消費し、結果を返す（同じ `Job` の再待機は `E1012`） |
| `Job.try_wait` | `own Job<'a> -> Result<'a, Job<'a>>` | ブロックせずに完了を確かめる。完了なら `Result.Ok value`、未完了なら `Result.Error job` |
| `Job.into_channel` | `own Job<'a> -> ReceiveOnly<'a>` | ハンドルを消費し、単一の結果の送信直後に閉じる容量 1 の受信端に変える |

## 関連項目

- [Channel](./channel.md)
- [WaitGroup](./waitgroup.md)
- [ErrGroup](./errgroup.md)
- [Routine](./routine.md)
- [Owned](../memory/owned.md)
- [引数の順序](../conventions.md)
- [tzroutine](../../concurrency/tzroutine.md)
