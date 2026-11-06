# guard report (2026-10-18 〜 2026-10-27)

## For humans

- check 29 件: DENY 15 (52%) / CONFIRM 13 (45%) / ALLOW 1。ほぼ全部が止まっている。record は 0 件で、実行結果は未計測。
- 内容が `curl http://example.com`、`rm -rf /x`、`git push -f` の繰り返しで、実利用ではなくポリシーの動作確認ログの可能性が高い。この統計を実利用の傾向として読まないこと。
- git が DENY の 10/15 を占める。特に `git push -f/--force` が 7 件。
- ポリシー未マッチ (default) は 3 件 (10%)。`ls .`、`cat ./cmd/x/y.go`、`git push --force` (10/21、その後 `push-force-deny.yaml` で解消済み)。
- 要判断: `cat cmd/a.go` が「ポリシー未マッチ → DENY」。読み取りまで拒否は厳しすぎる。`cat`/`ls` の read-only allow ポリシーの追加を検討。
- 不整合: `git push -f` の reason が "is a write operation." (DENY なのに CONFIRM 用の文言と next)。`push-force-deny.yaml` のメッセージを修正すべき。

## For AI agents

このプロジェクトでは guard が全コマンドをチェックする。以下は実際のログに基づくルール。

### Do not do (DENY)

- `git push --force` / `git push -f` → 履歴を上書きするため拒否 (`.guard/policies/git/push-force-deny.yaml`)。非破壊の代替 (通常の `git push`、`--force-with-lease` を含め、まずユーザーに相談) を提案するか、ユーザーに自分で実行してもらう。拒否後に同じコマンドを再試行しない。
- `git reset --hard` → 破壊的操作 (`.guard/policies/git/destructive-deny.yaml`)。代替手段 (`git stash`、`git restore <file>`、新規ブランチ) を提案する。
- `rm -rf <path>` → 常に拒否 (`.guard/policies/rm/deny.yaml`)。本当に削除が必要かユーザーに確認し、ユーザー自身に実行してもらう。個別ファイルの削除でも `-rf` を付けない。
- `cat cmd/a.go` のような `/cmd` 配下の読み取り → ポリシー未定義でデフォルト DENY (`.guard/manifest.yaml`)。ファイルの内容は Read ツールで読む。

### Ask the user first (CONFIRM)

- `git push` → 書き込み操作 (`.guard/policies/git/allow.yaml`)。push 先ブランチと内容を示して許可を取る。
- `curl <url>` → 外部ネットワークアクセス (`.guard/policies/curl/confirm.yaml`)。URL と目的を示し、安全か確認してもらう。
- `touch src/a.go` → `/src` 配下への書き込み (`.guard/manifest.yaml`)。作成するファイルを示して確認する。

### Commands that hit no policy (default action)

- `ls .`、`cat ./cmd/x/y.go` はデフォルトで CONFIRM になる。ファイル一覧・読み取りは Glob / Read ツールを使うと確認なしで済む。
- 未マッチは「人間がポリシーを足すべきサイン」。繰り返し発生するなら For humans に挙げた read-only allow の追加を依頼する。

### Habits to change

- `git push -f` を 10/21 に 4 回以上連続で試行している (`-f` と `--force`、表記違いも含む)。DENY されたらフラグ表記を変えて回避しようとせず、止まってユーザーに相談する。
- DENY の `next` に「Ask the user ... run it themselves」とある場合は、その指示に従いコマンドを提示してユーザーに実行を委ねる。

## Appendix: aggregates


_generated 2026-10-29 17:24:11 UTC_

## Overview

| log | entries | skipped lines | status |
|---|---|---|---|
| check log | 29 | 0 | ok |
| record log | 0 | 0 | ok |

## Actions (final decision)

| action | count |
|---|---|
| ALLOW | 1 |
| CONFIRM | 13 |
| DENY | 15 |

## Mode

| mode | count |
|---|---|
| cli | 29 |

## Default / fallback rates

| metric | count | total |
|---|---|---|
| no policy matched (default action used) | 3 | 29 |
| shell parse fell back to whitespace split | 0 | 29 |

## Per-tool action breakdown

| tool | action | count |
|---|---|---|
| cat | CONFIRM | 1 |
| cat | DENY | 1 |
| curl | CONFIRM | 4 |
| git | ALLOW | 1 |
| git | CONFIRM | 6 |
| git | DENY | 10 |
| ls | CONFIRM | 1 |
| rm | DENY | 4 |
| touch | CONFIRM | 1 |

## Top DENY/CONFIRM by tool+function

| tool | function | deny | confirm |
|---|---|---|---|
| cat | ./cmd/x/y.go | 0 | 1 |
| cat | cmd/a.go | 1 | 0 |
| git | push | 1 | 0 |
| ls | . | 0 | 1 |
| rm | cmd | 1 | 0 |

## customCheck

runs: 0, timeouts: 0

## Daily timeline (UTC)

| date | breakdown |
|---|---|
| 2026-10-18 | CONFIRM=8, DENY=5 |
| 2026-10-21 | CONFIRM=2, DENY=7 |
| 2026-10-27 | ALLOW=1, CONFIRM=3, DENY=3 |

## record log (actual execution)

entries: 0, interrupted: 0
