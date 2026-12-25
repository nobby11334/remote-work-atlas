# 地域雇用・リモートワーク Atlas

柴犬総研 / Shibainu Soken による公開データと学校現場の課題を扱う静的サイトMVP。

## 公開方法（GitHub Pages）
1. リポジトリ `nobby11334/remote-work-atlas` にサイトファイルは反映済み。
2. `main` ブランチ直下の `index.html` を公開対象にする。
3. Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` を指定する。
4. 数分後に `https://<ユーザー名>.github.io/remote-work-atlas/` で公開される。

## 構成
- `index.html` — 本文・出典リンク・調査項目
- `styles.css` — レスポンシブデザイン
- `app.js` — データから自然言語の分析と比較グラフを生成、47都道府県選択
- `assets/` — 柴犬総研ロゴ
- `data/indicators.json` — 出典付き検証済み統計の正本
- `data/school_survey_template.csv` — 学校調査テンプレート
- `scripts/update_data.py` — 公式出典の数値差分を安全に検査
- `.github/workflows/refresh-data.yml` — 毎週月曜10:20 JSTに検査

## 指標・出典
- パーソル総合研究所 2026年調査: https://rc.persol-group.co.jp/thinktank/data/telework-survey2026/
- 国土交通省 令和7年度調査: https://www.mlit.go.jp/report/press/toshikankyoteleworkr7.html
- 2016〜2025年の旧系列は出典定義の照合が不十分だったため廃止。現在の表示は `data/indicators.json` のみ。

**重要:** 民間調査の「正社員の実施率」と国交省の「直近1年間の実施率」「制度等に基づく雇用型テレワーカー割合」は異なる定義。比較した単一の時系列を作らないこと。またこれらはフルリモート採用率ではない。

## 今後の調査
`data/school_survey_template.csv` に、学校側に正式な確認・公開同意を得たデータを記載する。個人や特定の卒業生を識別できる情報は公開リポジトリに入れない。報告数を「発生率」と表記しない。

## ブランド素材
`assets/shibainu-soken-logo.svg` と `assets/shibainu-symbol.svg` は公開時の暫定ベクター版です。会話上で承認されたラスターロゴそのものではなく、ブランドを近似した素材です。承認済みロゴへの差し替えが必要です。
## 自動更新の運用
- 毎週月曜10:20 JSTにGitHub Actionsが出典ページをチェックし、同一年度版の数値修正を安全に特定できたときだけデータをコミットします。
- 出典の構造変更やアクセス失敗時は数値を上書きしません。エラーは実行ログに残します。
- 新年度の報告は設問・母集団を確認してから取り込みます。異なる調査定義の系列を自動結合しません。
- 更新がない場合は更新日も変更しません。
- GitHubの Actions > Refresh published statistics > Run workflow から手動実行可能です。
- 冒頭のメッセージはJavaScriptが出典付きJSONから自動生成し、外部AIサービスは必要ありません。
- 学校卒業生の転居実績は未収集のため推計で穴埋めしません。

## 都道府県別データ（2025年）
- `data/prefectures_2025.json`: 47都道府県のテレワーク経験率と二次集計に掲載された回答者数。
- 一次資料：総務省「令和7年通信利用動向調査」世帯構成員編・表35 https://www.e-stat.go.jp/stat-search/files?stat_infid=000040458853
- 転記元：https://aipowerranking.jp/telework-experience-rate-by-prefecture/
- 原統計表のCSVそのものを全件照合できなかったため、値の確定的な検証は未完了です。必ずこの制約を表示してください。
- 指標は「企業等に勤務する人の過去1年のテレワーク経験率」であり、フルリモート求人・地元居住のまま全国就職した数・出社回帰による転居数とは異なります。
- このデータの翌年分は現行の週次自動更新の対象外です。年次の新しい調査表を取得・照合した後に追加してください。

## 地域別の時系列と年次更新
- `data/company_adoption_regions_2019_2024.json`: 内閣官房が総務省「通信利用動向調査」を再掲した**企業テレワーク導入率**（2019〜2024年、都市部／地方部／全国）。個人の経験率と接続しない。
- 出典： https://www.cas.go.jp/jp/seisaku/chiikihatarakikata/contents/20260319/04_shiryou04.pdf （2ページ）。
- 2024年と2025年の総務省「世帯構成員編 表35」は双方公開済み。ただし2024年の47都道府県の原CSVは全件取得・検証ができていないため、2025年の暫定採録値に対する前年差を表示しない。
- `scripts/watch_prefecture_release.py` と `.github/workflows/watch-prefecture-data.yml`: 毎月1日11:15 JSTに次年度のe-Stat表35を確認し、確かな候補が見つかった場合だけGitHub Issueを作成。新データの**自動取込は行わない**。年次改定・母集団・設問・47地域分の検証後に取り込む。
- GitHub Actionsのcronはベストエフォート実行のため、定刻保証ではありません。出典のアクセス制限・HTML変更で新年度を検知できない場合は、推測値で補完しません。


## 地方就職・出社回帰調査の継続運用（2026-11-21追加）
- **サイトのデータ充足状況**: `data/research_coverage.json` を唯一の管理台帳とし、サイト上の「研究進捗」に反映。
- **学校向け集計調査設計**: `research/school-survey-protocol.md`。学校×卒業年度の集計母数、フルリモート就職、勤務方針変更、転居の有無を分けて取得する。個人情報は公開GitHubに載せない。
- **GitHub追跡Issue**: #1＝2024年原CSV照合、#2＝学校調査実証準備。これらが未完了の間、フルリモート求人減少や転居の県別実績は未収集と表示。
- **統計の検証**: `scripts/validate_data.py` と `.github/workflows/validate-data.yml` を追加。mainにデータ変更が入るたび、および毎週月曜09:40 JSTに47都道府県の件数、値域、出典、定義、未収集の状態を確認する。不整合ならActionを失敗させる。
- **既存の定期更新**: 毎週月曜10:20 JST「Refresh published statistics」で既出統計の改訂をチェック。無根拠な値は更新しない。
- **新年度の公表検知**: 毎月1日11:15 JST「Monitor annual prefecture telework survey」で総務省e-Stat新年度の表35を確認。検知できたときのみ検証用GitHub Issueを作成する。新年度データの無審査自動取り込みは行わない。
- **限界**: GitHub Actionsのcronは確実な時刻実行を保証せず、公開元のWeb仕様変更等で取得できない場合がある。未取得を未発表と判断しない。ジョブが成功したことと統計が更新されたことも別である。

## 地方企業・若年女性の転出・委託と在宅勤務の統制（2026-11-21）
- 公開サイトの `#regional-workforce` に、地方企業の柔軟性と若者の採用競争力、若年女性の転出、経営統制について独立章を追加。
- 天野馨南子氏（ニッセイ基礎研究所）の2026年3月4日参議院調査会での発言。東京在勤若者調査における結婚・子育てに好ましい働き方のリモートワーク61%は、全国の全若者に一般化しない。https://kokkai.ndl.go.jp/simple/detail?minId=122114324X00120260304
- 内閣府「令和8年版男女共同参画白書」第3章3-2図。2025年の地域における10～20代女性の転出超過数の割合1.34%、同男性1.19%。全年齢や個別県の値ではない。https://www.gender.go.jp/about_danjo/whitepaper/r08/zentai/html/honpen/b1_s03_00.html
- 内閣府「令和7年版男女共同参画白書」は、地方の仕事・待遇・固定的な役割意識等に言及。https://www.cao.go.jp/press/new_wave/20250619.html
- NIST SP 800-207：ネットワーク上の場所・所有者だけを信頼根拠としない。これ自体が在宅勤務の方が安全と証明するものではない。https://csrc.nist.gov/pubs/sp/800/207/final
- **柴犬総研の研究仮説（検証前）**：地方企業の勤務制度と都市部企業の出社回帰が若い世代の転出・就業選択に影響し得る。外部委託には遠隔作業を許容しながら社員に禁止する場合、業務特性、認証・端末、監査、育成等による合理的な説明が必要。関連指標を今後収集する。
- 少子化の改善という因果効果までは未立証。若年女性の転出超過とテレワークの利用率も別々に検証する。


## 2024–2025年・47都道府県×20代男女の人口移動（一次資料）
- **出典**: 総務省「住民基本台帳人口移動報告」年報（実数）表3-3。2024年 `statInfId=000040243450`、2025年 `statInfId=000040407042`。
- **検証済みデータ**: `data/prefecture_youth_migration_2024.json`、`data/prefecture_youth_migration_2025.json`。各47都道府県×男女×20–24歳／25–29歳の転入超過数（人）。負数は転出超過。各県の男女20代合計は両年齢群の合算。
- **CSVエクスポート**: `data/prefecture_youth_migration_2024_2025.csv`（94行、元Excel SHA-256を含む）。
- **取込プログラム**: `scripts/import_estat_migration.py`、`scripts/import_estat_migration_2024.py`、`scripts/build_migration_csv.py`。原Excelの表番号、年、都道府県コード、男女と年齢列の対応を自動検証。47件の重複・欠測、各男女年齢層の全国転入超過計0人の整合性を確認してからコミット。
- **定期更新**: `.github/workflows/import-estat-migration.yml` が毎月6日11:50 JSTに当該2年度の公式原Excelを再取得し、出典の改訂があればJSON・CSVを再作成、変更がなければ何もしない。
- **新年度の公表検知**: `.github/workflows/watch-population-migration.yml` が毎月8日12:05 JSTに総務省の次年度年報・表3-3公開候補を調べ、見つかった場合はGitHub Issueを作成する。**翌年度を無審査で既存系列に追記しない**。
- **人口の動きと原因の区別**: 転入超過は県間の住民移動であり、就職、学校、家族、企業の出社回帰による転居の区別がない。リモートワークと若年女性転出の因果効果はこの表だけでは分からない。
- **公的白書による地域集計**: `data/youth_migration_gender.json` に2024・2025年の10〜20代男女の転出超過割合を収録。同一定義の数値修正は月次確認。新年度公表時は定義確認用Issueを作成。
- **残る不足**: 47都道府県別の2024年テレワーク経験率は原表と未照合、2025年の二次転記値も原CSV全件検証は未完了。学校別フルリモート就職者・出社回帰による転居者、新卒求人の居住地制限の実測データは未収集。これらをゼロや推計値で埋めない。


## 企業別勤務制度データベース（2026-12-23追加）
- `companies/` に企業・求人の制度記録73件（過去発表3件を含む）と厚生労働省の公的導入事例396掲載件を収録。
- 企業別の適用範囲・出社頻度・地方在住可否を出典付きで表示。過去の公的事例を現行条件と混同しない。
- 本体の統計、研究台帳、定期更新は従来どおり。企業別データは今回の確認時点のスナップショットであり、既存の統計自動更新には含まれない。
- 公開経路：`/remote-work-atlas/companies/`。

## 出社回帰とオフィス不動産（2026-12-25追加）
- `real-estate/`：都心市場・実名比較・イベント時系列・研究設計。
- `data/office_real_estate.json`：一次資料URL付き初期3社・グループ、8イベントと市場13か月。CSVは `data/office_real_estate_events.csv`。
- `research/office-real-estate-protocol.md`：競合仮説、検証手順、データ辞書。契約・金融関係・直接的な働きかけは未確認、因果は未確定。
- 手動確認のスナップショット。既存の定期更新には含めない。
