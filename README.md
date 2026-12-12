# 差分ローカル — Word (.docx) ↔ PDF 契約書・規約 完全オフライン比較デモ

> **無料Liteと Pro の違い（先にお読みください）**
> このページは「差分ローカル」の無料Liteデモです。全処理はブラウザ内（CSP connect-src 'none'）で完結し、文書を外部送信しません。

## 無料Lite（¥0）vs Pro（¥3,980）— 比較表
| 項目 | 無料Lite（このデモ） | Pro（買い切り ¥3,980） |
|---|---|---|
| 価格 | ¥0 | ¥3,980（買い切り・月額なし） |
| 処理場所 | ブラウザ内・通信ゼロ | 同左（単一HTMLファイル） |
| 比較機能 | 先頭40段落まで | 段落数無制限・日本語2段階ハイライト |
| レポート | 画面表示のみ | 監査用HTMLレポート／変更チェックリストCSV出力 |
| 入手先 | このデモページ | [BOOTH Pro版](https://mg-ventures.booth.pm/items/9258937)（[無料Lite版](https://mg-ventures.booth.pm/items/9258868)） |

![差分ローカル Pro 実画面](assets/screenshot_sabun_local_jp.png)

社外秘の契約書・業務委託基本契約・利用規約・見積書（Word `.docx` / テキスト層付きPDF / テキスト混在OK）を、**クラウドへ一切アップロードせずに**ブラウザ内だけで瞬時に比較できるツール『差分ローカル』の無料1クリック体験版です。

- **今すぐブラウザで試す（登録不要・無料デモ）**：[https://mscsupport2026-lab.github.io/sabun-local-demo/](https://mscsupport2026-lab.github.io/sabun-local-demo/)
- **有料フル版 Pro（¥3,980 買い切り・無制限＋監査HTMLレポート＆チェックリストCSV）**：[https://mg-ventures.booth.pm/items/9258937](https://mg-ventures.booth.pm/items/9258937)
- **無料オフラインHTML版 Lite（¥0・BOOTH）**：[https://mg-ventures.booth.pm/items/9258868](https://mg-ventures.booth.pm/items/9258868)
- **解説記事（note）**：[https://note.com/hiroshima1989/n/n1a66de00a753](https://note.com/hiroshima1989/n/n1a66de00a753)

---

## 主な特徴

- **外部送信ゼロを技術的に強制**：`Content-Security-Policy: connect-src 'none'`＋純JS `.docx` 解析＋Mozilla PDF.js（Apache 2.0）＆日本語CMap 9種をローカル内蔵。
- **Word（`.docx`）↔ PDF の異形式比較に強い**：全角/半角・連続空白ノイズを自動吸収し、委託料（`100,000円` → `１２０，０００円`）や解約通知期限・賠償上限などの「こっそり書き換えられた条項」だけを精密ハイライト。
- **変更履歴の削除テキスト（`<w:del>`）を自動除外**：Word の変更履歴で消した古い文言がゴースト混入する事故を防止。
- **無料デモ（先頭40段落）vs フル版 Pro（¥3,980 買い切り）**：
  - 無料デモ：先頭40段落までの比較・サンプル契約書1クリック体験
  - フル版 Pro：段落数無制限 ＋ **そのままメール添付・PDF印刷できる差分監査HTMLレポート** ＋ **変更点チェックリストCSV** 出力

> **ご注意**：Word（`.docx`）、テキスト層付きPDF、`.txt`/`.md` に対応（スキャン画像PDF・旧 `.doc` は非対応）。
> **免責**：本ツールはテキスト差分抽出・レポート生成ツールであり、法的助言・リーガルレビュー代行は行いません。

---

## MG Ventures の他の無料オフラインデモ

- **クリ帳CSV ローカル**（BOOTH / ココナラ / FANBOX / Gumroad → 会計3社CSV）：[https://mscsupport2026-lab.github.io/kuricho-csv-demo/](https://mscsupport2026-lab.github.io/kuricho-csv-demo/)
- **明細ローカルCSV**（銀行・クレカ明細PDF/CSV → 残高照合＆会計3社CSV）：[https://mscsupport2026-lab.github.io/meisai-csv-demo/](https://mscsupport2026-lab.github.io/meisai-csv-demo/)
- ✍️ [国内電子契約4社 3年コスト＆送信従量シミュレーター（無料）](https://mscsupport2026-lab.github.io/jp-esign-cost-watch/)

- 国内PDF比較・編集ソフト4社「3年累計＆Adobe解約料」コスト比較：https://mscsupport2026-lab.github.io/jp-pdf-compare-watch/
