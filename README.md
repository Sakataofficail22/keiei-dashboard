# keiei-dashboard

酒田米菓 経営ダッシュボード（61期）の公開用リポジトリ。Vercelで自動公開。

- ダッシュボード本体: `d/<キー>/index.html`（キーは推測できないランダム文字列。URLを知る人だけが閲覧できる）
- 更新: 本体ファイルを上書きしてmainにpushすると、Vercelが自動で再公開する（URLは変わらない）
- ルート / は 404 表示のみ。検索エンジンには載らない設定（robots.txt・noindex）
- 営業会議アプリ（売上・タスク管理 試作版）: `d/<別キー>/index.html`。ダッシュボードとは別のキー。更新時は同じファイルを上書きしてpush

## 経営ダッシュボードの更新方法

数字はスクリプト冒頭の `const D={…}` だけを書き換える。達成率・差額・着地予測・「今日の要点」・グラフ・表は自動計算。

- 毎日: `shownAt`、`month`、`dept`、`rank`、`rankTotal`
- 月が締まったら: `actual` に確定売上を1つ足し、`month.idx` を次の月へ進める（10月=0）
- 月次決算書が来たら: `pl`、`deptPl`、`deptPlTotal`、`hr61` と、図 `#figpl` の src、出典欄の文
- ⑤の暗号データ `V`・`LP`・`LB`・`LF` は従来と同じ場所・同じ形式
- 取引先ランキング（`const CUST`）: 手で書き換えず、`python3 -I /mnt/project-files/sales-app/cust_to_dashboard.py <営業会議アプリのindex.html> <ダッシュボードのhtml>` で写す
