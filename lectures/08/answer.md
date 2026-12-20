# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP1合格、STEP2不合格、STEP3合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：runの比較により、instructions_shaの値が変わっている。また、citation_rateとpass_rateが1→0に変わっている。"出展の指示なし”のトレースにも、search_materialsの出力はlectureとpageを返している。
- 気づき・疑問：search_materialsの出力はlectureとpageを返しているので、原因は検索ではなく指示の変更

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：予備のモデル（`gemini-3.1-flash-lite`）で同じゲートを 3 回まわし、ベースラインと比べる。
- 結果：
```text
| 品質 | 退行ケースの合格率:1.00→0.89 ± 0.19、出典付与率:1.00→0.89 ± 0.19 |
| 速さ | `latency_sec`:2.42→5.02`、`latency_sec_median`:2.61→4.85、`latency_sec_max`:2.74→10.36 |
| 使う量 | `requests_per_question`:2→2、`input_tokens`:13497→40945、`output_tokens:`653→2438 |
| 版 | `model_version`:gemini-3.5-flash-lite→gemini-3.1-flash-lite |

また、gemini-3.1-flash-liteでは、下記のエラーが発生した。
'code': 429, 'message': 'You exceeded your current quota, please check your plan and billing details.
```
<!-- - 気づき・疑問 -->
下記理由から、gemini-3.1-flash-liteは障害時の切り替え先には使えないと判断する。
- 品質(合格率/出典付与率)が劣る
- 平均処理時間は約2倍と遅い
- 出力トークン数は約3.7倍とコスト高
- 10回中1回429エラー発生
