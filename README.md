# boatrace-dataset-sample

競艇（ボートレース）の分析用データセットの無料サンプルと、すぐ動く分析ノートブックです。

- サンプルデータ: 2026年9月21日〜27日の1週間分・全19テーブル（CSV、UTF-8、1行目ヘッダー、欠損は空欄）。販売版からそのまま抽出しており、販売版との違いは収録期間だけです
- ノートブック: 全テーブルの結合、三連単オッズ時系列の可視化、LightGBM によるベースライン予測までを収録
- 全テーブル共通の結合キー `race_id`（形式: `YYYYMMDD-場コード2桁-レース番号2桁`、例 `20260921-03-01`）で、出走表・結果・展示・払戻・オッズ・票数を横断して結合できます
- 金額の単位: 円（`votes` 系のみ票数。1票＝100円）
- 場コード: 01桐生 02戸田 03江戸川 04平和島 05多摩川 06浜名湖 07蒲郡 08常滑 09津 10三国 11びわこ 12住之江 13尼崎 14鳴門 15丸亀 16児島 17宮島 18徳山 19下関 20若松 21芦屋 22福岡 23唐津 24大村

## サンプルデータのダウンロード（ZIP）

clone せずにデータだけ欲しい場合は、Releases から ZIP をダウンロードできます（全19テーブルの CSV と仕様書 README_SAMPLE.md が入っています）。

- [boatrace_sample_20260921_20260927.zip をダウンロード](https://github.com/AI-boatrace/boatrace-dataset-sample/releases/download/v1.0.0/boatrace_sample_20260921_20260927.zip)（約7.5MB、展開後 data/ フォルダに19テーブル）

## 動かし方

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

Python 3.10+ を想定しています。ノートブックは実行結果つきで置いてあるので、開くだけでも内容を確認できます。

## 実行結果（サンプルでの実測）

### オッズの推移

三連単オッズは締切30分前・20分前・10分前・5分前・締切時点（0分）の5時点で記録されています。
パリミュチュエル方式のため票が入るたびに再計算され、締切が近づくほど動きます。

![オッズ推移の例](images/odds_movement.png)

時点間の動き（全レース・全組番の |log オッズ比| の平均）は、20分前→10分前と、5分前→締切時点の区間が特に大きいことが分かります。

![時点間のオッズ変動](images/odds_volatility.png)

### ベースラインモデルの結果

艇ごとに1着確率を予測する LightGBM の単純なモデル（学習: 9月21日〜25日、評価: 9月26日〜27日の312レース）:

| 手法 | 1着的中率 |
|---|---|
| 市場の人気（締切5分前オッズの最人気艇） | 61.9% |
| ベースラインモデル（対数損失 0.3581） | 58.7% |
| 常に1号艇 | 58.3% |

1週間分のデータと素直な特徴量では、市場の人気には届きませんでした。競艇のオッズは強い基準線です。
標本を増やす、未使用のテーブル（今節成績・直近成績・モーター期間成績など）から特徴量を増やす、といった検証はフルデータで初めて意味を持ちます。

![特徴量の重要度](images/feature_importance.png)

## 収録テーブル（全19テーブル）

| テーブル | 内容 | 行数 |
|---|---|---|
| races | レース基本情報（開催・タイトル・気象・決まり手・安定板） | 1,092 |
| entries | 出走表（艇別: 選手・級別・全国/当地成績・モーター/ボート率） | 6,552 |
| previews | 直前情報（艇別: 進入コース・展示ST・展示タイム・チルト・体重） | 6,552 |
| results_boats | 結果（艇別: 着順・コース・ST・レースタイム※） | 6,552 |
| payouts | 払戻（全券種・組番・払戻金） | 10,442 |
| series_runs | 今節成績（艇別・節の日次/走次ごとの進入・ST・着順） | 25,328 |
| recent_form_national | 直近5節の成績（全国、艇別・節ごと着順列） | 32,760 |
| recent_form_local | 直近5節の成績（当地、艇別・節ごと着順列） | 28,351 |
| original_exhibition | 展示計測データ（艇別: 計測項目は場により異なる、縦持ち） | 16,804 |
| motor_period_stats | モーター期間累積成績の日次スナップショット（場別・モーター別） | 4,030 |
| motor_period_stats_recon | モーター期間累積成績の逆算データ（結果から再構築・節開始時点で凍結） | 5,618 |
| motor_periods | モーター期の境界（場別・期の開始日/終了日）※ | 24 |
| parts_exchange | 部品交換（艇別・交換部品コード/名称/個数・プロペラ） | 392 |
| plate_labels | 安定板使用・周回短縮ラベル | 1,092 |
| odds_trifecta_snapshots | 3連単オッズ時系列（締切30/20/10/5/0分前、全120組） | 628,680 |
| odds_combos_final | 全券種の最終オッズ（公式・全組番） | 221,540 |
| votes_combos_final | 確定票数（7券種・全組番、レース確定時点） | 221,292 |
| votes_type_totals | 券種別票数合計・返還・純票数と売上換算（円） | 7,315 |
| race_sales_total | レース別総売上・返還（総額のみ） | 1,056 |

※ results_boats の race_time は 2025-01-01 以降のレースのみ収録（表記形式 `1'49"8`）。
※ motor_periods は「期の開始日」で月別に分かれたテーブルのため、サンプルでは抽出方法を変え、サンプル期間中に有効だった全24場の期を収録しています。

## 列定義（主要列）

共通: `race_date` 開催日、`venue_code` 場コード、`race_no` レース番号、`race_id` 結合キー。

- races: `closed_at` 締切時刻、`grade_number` グレード番号（公式コード）、`title` 開催名、`subtitle` レース副題、`distance_m` 距離、`technique_number/name` 決まり手、`weather_number/name` 天候、`wind_speed_m` 風速、`wind_direction_number` 風向（公式コード）、`wave_cm` 波高、`temperature_c` 気温、`water_temperature_c` 水温、`plate_used` 安定板使用（1/0、未観測は空欄）、`label_distance_m` ラベル収集時の距離、`series_day`/`race_name`/`grade_label`/`is_nighter`
- entries: `boat_no` 艇番、`racer_number` 登録番号、`racer_name` 選手名、`class_number/name` 級別（1=A1, 2=A2, 3=B1, 4=B2）、`branch_number` 支部コード、`birthplace_number` 出身地コード、`age`、`weight_kg`、`flying_count` F本数、`late_count` L本数、`avg_start_timing` 平均ST、`national_top1/2/3_pct` 全国勝率/2連対率/3連対率、`local_top1/2/3_pct` 当地の同率、`motor_number` モーター番号、`motor_top2/3_pct` モーター2/3連対率（期間累積・節初め時点）、`boat_number` ボート番号、`boat_top2/3_pct` 同ボート率
- previews: `course_number` 展示進入コース、`exhibition_start_timing` 展示ST、`exhibition_time` 展示タイム、`tilt` チルト、`weight_adjustment_kg` 体重調整
- results_boats: `course_number` 本番進入コース、`start_timing` 本番ST、`place_number` 着順、`race_time` レースタイム
- payouts: `bet_type` 券種（trifecta=3連単, trio=3連複, exacta=2連単, quinella=2連複, quinella_place=拡連複, win=単勝, place=複勝）、`combination` 組番、`payout_yen` 100円あたり払戻金
- series_runs: `series_day` 節の何日目か、`run_no` その日の何走目か、`run_race_no` そのレースの番号、`course` 進入、`frame` 枠、`start_timing`、`place_number`
- recent_form_*: `lookback_index` 何節前か（1=直前節）、`series_start/end_date`、`series_venue_*`、`series_grade`、`finishes` 着順列（文字列）
- original_exhibition: `metric_name` 計測項目名（場により異なる。一周/まわり足/直線が大半、桐生は半周ラップ/まわり足/直線）、`metric_value` 値（縦持ち形式）
- motor_period_stats: `record_date` 記録日（ファイルには race_date 列に格納）、`period_start_date` モーター期の起算日、`venue_code`、`motor_number`、勝率・2連対率・3連対率と各順位、着回数、出走数、優勝/優出回数、平均ラップ、整備種別回数、直近メンテ日。成績列は結果データからの再計算値です
- motor_period_stats_recon: `period_start_date` モーター期の起算日、`first_use_in_period` 期内初使用日、勝率（着順点平均）・2連対率・3連対率と各順位、着回数（1着/2着/3着/その他）、出走数、優勝戦出走/優勝回数。出場結果のみから逆算した「期累積・節開始時点凍結」の値で、motor_period_stats とは別テーブルです
- motor_periods: `period_start_date` / `period_end_date` モーター期の開始日・終了日（場別）。ファイルの `race_date` 列には期開始日が入ります
- parts_exchange: `part_code` 部品コード、`part_name` 部品名、`quantity` 個数（原データで個数が示されない部品は空欄）、`propeller` プロペラ交換（「新」等。部品行が無い艇のプロペラ交換のみの行もあります）
- plate_labels: `plate_used`、`distance_m`（1800/1650/1200等）、`labels` 元ラベル
- odds_trifecta_snapshots: `minutes_before` 締切何分前のスナップショットか（0=締切時点の最終公表値）、`combination` 3連単組番、`odds` オッズ
- odds_combos_final: `bet_type` 券種（payouts と同じ表記）、`combination` 組番（3連単/2連単は「-」、3連複/2連複/拡連複は「=」で接続）、`odds` 公式の最終オッズ
- votes_combos_final: `bet_type`（trifecta/exacta/quinella/trio/wide/win/place）、`combination`、`votes` 確定票数
- votes_type_totals: `total_votes` 総票数、`refund_votes` 返還票数、`net_votes` 純票数、`total_sales_yen` 等は票数×100円の換算
- race_sales_total: `race_rank` レース格付け表記、`sales_total_100yen` 総売上（100円単位）、`sales_total_yen` 円換算

## 注意点（欠損と目印の値）

- オッズの目印値: `odds` が `-0.1` の行は欠場艇を含む組番（発売なし）、`0.0` はその時点でまだ票が1票も入っていない組番、`9999.0` は表示上限を超えた値です。いずれも実オッズではありません。
- `odds_trifecta_snapshots` の0分は「締切時点で公表されていた値」で、確定オッズそのものではありません（返還発生レースでは公式払戻と乖離します）。公式の最終オッズは odds_combos_final に収録しています。
- `odds_combos_final` の複勝・拡連複は、公式がオッズを幅（最小〜最大）で発表するため `odds` 列は空欄です（組番の行自体は全組番分そろっています）。
- `votes_combos_final` の票数は返還控除前の総票数（gross）で、レース確定時点の最終値です。0票の組合せには行がありません。
- `plate_labels` に行が無いレース、および `races.plate_used` が空欄のレースは「未観測」であり「安定板なし」ではありません。
- `original_exhibition` は計測が行われた場・レースにのみ存在します（江戸川は計測自体が行われていないため全期間なし）。
- 欠損は空欄で表します。数値列の空欄は「未観測・未公表」で、0とは意味が異なります。

## 利用について

本データは、個人の分析・研究・モデル開発にご利用いただけます。ご本人だけがアクセスできる非公開の環境であれば、置き場所を問わず利用できます。本データを加工した派生データ（行単位のものを含む）や、集計結果、本データで学習したモデルの予測・評価結果は公開・共有できます。ただし、生の表をほぼそのまま再掲することと、生データの再配布・転売はできません。

## フルデータセット

10年分（2016年9月〜2026年12月3日・572,616レース・約3.94億行・全19テーブル）のフルデータセットはこちら（note）: https://note.com/sauna_slo/n/n54a520dbaf9b
