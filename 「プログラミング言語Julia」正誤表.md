他にもなにかありましたら [本レポジトリのIssues](https://github.com/yomichi/JuliaBook-Samples/issues) へとご報告いただけると、大変助かります（他の読者の方々にとっても）。

# 第一版 (2019-12-31)
- p.7 など
    - Julia のドキュメントのURL について、 `stable` 部分を `v1.5` などのバージョン情報に変更
- p.65
    - `readall` 関数は Julia v1 ではなくなっている
- p.71
    - 「内部インストラクタ」 -> 「内部コンストラクタ」
- p.82
	- `rw_stat.jl` の16行目
         - `0:nstep` -> `1:nstep`
- p.85
    - 括弧の位置が間違っている
    	- 誤: `julia> task = Task(() -> (sleep(1); println(now())); 42)`
        - 正: `julia> task = Task(() -> (sleep(1); println(now()); 42))`
- p.86
	- `for i in 1:5` -> `for i in 1:4`
	- 「5つのタスク」 -> 「４つのタスク」

- p.89 以降
	- （未定義の）ユーザ定義関数 `print_range` を `Base` にある関数 `join` に変更
        - たとえば `print_range(Iterators.take(c, 8))` を `join(Iterators.take(c, 8), " ")` に変更
    - 「`join` は第一引数のイテレータをつなげてひとつの文字列を作る関数です。 要素間には第二引数に与えた文字列をはさみます（デフォルトは空文字列）。」

- p.91
    - スレッド周りを扱う標準ライブラリ `Base.Threads` を `using` しておく
        - もしくは `@threads` などを `Threads.@threads` などに置き換える

- p.93
    - `Distributed.remotecallremotecall` -> `Distributed.remotecall`
    - `Distributed.remotecall\_fetch` -> `Distributed.remotecall_fetch`

- p.95
    - `RandomChannel` と `remote_do` を用いて `randomwalk_generator` を別プロセスで実行する話では、 `randomwalk_generator` とその内部で使っている `update` とをそのプロセスで定義しておく必要があります。

- p.96
    - `@sync @distributed for` の内部で `Dates.now` を使っているので、あらかじめ `@everywhere using Dates` しておく
    - 「縮約形さん」 -> 「縮約計算」