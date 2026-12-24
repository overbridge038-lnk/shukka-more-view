# shukka-more-view（出荷漏れ照合（閲覧用）（出荷場））

五和業務ツール（ITSUWA OPS HUB）の1つ。表紙: https://overbridge038-lnk.github.io/gyomu-network/
公開: https://overbridge038-lnk.github.io/shukka-more-view/ （GitHub Pages・main / root）

## このリポジトリについて
- `index.html` が、ツール本体（1ファイル）。以前は gyomu-network の `tools/shukka-more-view.html` にあった（2026-11-28 にこのリポジトリへ移した）。
- 表紙は Wi-Fi のとき、この `index.html` の冒頭の「ver 2026-xx-xx」を自動で読んで表示する。**直したら冒頭の ver（日付）を必ず今日の日付にする。**
- Public のため、Apps Script のURL・合言葉・図面・金額・実データは入れない。端末の localStorage に ⚙（表紙）から入れる。

## これまでの経緯と、足した機能（gyomu-network/CLAUDE.md の記録をそのまま移した）
2026-11-17b。照合PCが Drive に上書きする「出荷漏れ照合_最新.html」の表示部分をそのまま使い、データ（const D）は持たない。Apps Script（出荷用アカウント・Code.gs は GitHub に載せない）が D だけを JSON で返し、60秒ごとに読み直す。2026-11-18：「今日（最新）／過去7日」の日付ボタンを追加（Code.gs ver 2026-11-18c の `list=1`・`day=YYYY-MM-DD`。過去分は照合PCが v26.30 になった日から貯まる）。前回のデータは端末に残す（`shukkaMoreViewLast`）。Drive のリンクを直接開くとコードのまま表示されるため、この方式にした。2026-12-09：出荷漏れ自動照合 v26.34 に合わせて画面をしぼった。「OK／要確認 残り○枚」の帯は出さない（照合が90分以上古いときの注意と過去の日の帯は残す）。数字はかんばん枚数・照合済（行の照合済の合計）・残り・過剰の4つだけ。「NG・受注にないスキャン」の欄は出さない

## 決まりごと
- 「仕組み」ではなく、ひらがなの「しくみ」と書く
- 1〜2文字だけ次の行に送られる改行にしない（`word-break:auto-phrase`）
- TPSの考え方を入れる（見える化・あんどん・標準化・ポカヨケ）
- 4言語（日本語・インドネシア語・タガログ語・英語）
- オフラインで動くようにする（現場はWi-Fiが切れる）
- 2026-12-24：タブのアイコン（白に赤字・赤い枠（自動照合と区別）の四角に「漏」・64px PNG を `<link rel="icon">` に data URI で埋めこみ）を入れた。Chrome のタブを固定すると、アイコンだけになるため（ユーザー依頼）。色と文字の一覧は gyomu-network の CLAUDE.md（2026-12-24d）。動きは変えていない。
