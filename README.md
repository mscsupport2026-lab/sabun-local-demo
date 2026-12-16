# 差分ローカル — Word (.docx) ↔ PDF 契約書・規約 完全オフライン比較ツール

![差分ローカル Pro 6秒デモ](https://raw.githubusercontent.com/mscsupport2026-lab/sabun-local-demo/main/assets/demo_sabun_local_jp.gif)

> **▶ まずは無料でお試し（外部通信ゼロ）**：[1クリックWebデモ](https://mscsupport2026-lab.github.io/sabun-local-demo/) ／ [BOOTH 上段「¥0 無料お試し版 Lite」（Pro 先着20名 ¥1,980）](https://mg-ventures.booth.pm/items/9258937)

**社外秘の契約書・業務委託基本契約・利用規約・見積書（Word `.docx` / テキスト層付きPDF / テキスト混在OK）を、クラウドへ一切アップロードせずブラウザだけで精密比較。買い切り・月額サブスクなし。**

- 🚀 **[今すぐ試す：1クリック無料デモ（登録不要・先頭40段落）](https://mscsupport2026-lab.github.io/sabun-local-demo/)**
- 🆓 **[無料オフラインHTML版 Lite（¥0・BOOTH）](https://mg-ventures.booth.pm/items/9258868)**
- 💼 **[フル版 Pro（先着20名モニター特価 ¥1,980・通常¥3,980・無制限＋監査HTMLレポート＆チェックリストCSV）](https://mg-ventures.booth.pm/items/9258937)**

![差分ローカル 実行プレビュー](assets/sabun-local-preview.png)

---

## 外部送信ゼロを「5秒で自分で検証」できます

単なる「クライアント側処理」のうたい文句ではなく、単一 HTML（約 3.3 MB・純 JS PKZIP `.docx` パーサー＋Mozilla PDF.js＆日本語 CMap 9 種内蔵）へ厳格な CSP を強制しています。

```html
<meta http-equiv="Content-Security-Policy"
  content="default-src 'none'; script-src 'unsafe-inline' blob:; worker-src blob:; style-src 'unsafe-inline'; img-src data:; connect-src 'none'; base-uri 'none'; form-action 'none';">
```

1. **[無料デモ](https://mscsupport2026-lab.github.io/sabun-local-demo/)**（またはダウンロードしたローカル HTML）を開く。
2. ブラウザの **DevTools → Network → Clear** を押す（または機内モードにする）。
3. サンプル契約書またはお手元の `.docx` / `.pdf` で比較を実行し、**外部通信 0 件（0 bytes）** を確認。

---

## 買い切り ¥3,980 が選ばれる理由（2026年12月公式実測比）

- Adobe Acrobat Standard にはファイル比較機能がなく、**Acrobat Pro（年間月払 2,530円・3年累計 91,080円／月々プラン 3年 138,600円税込＋50%早期解約料）** が必要です。
- 契約書の Word ↔ PDF 差分比較だけなら、買い切り **差分ローカル Pro（¥3,980・月額0円）** で 3 年累計 **87,100円〜134,620円節約** できます（購入後 14 日以内の不具合無償修正対応・v1.x 無料アップデート付）。

---

## 無料デモ / Lite（¥0） vs. フル版 Pro（¥3,980 買い切り）

| 機能 | 無料デモ / Lite（¥0） | 差分ローカル Pro（¥3,980 買い切り） |
| :--- | :---: | :---: |
| 外部通信ゼロ（CSP `connect-src 'none'`・機内モード動作） | ○ | ○ |
| Word（`.docx`）↔ PDF ↔ テキスト混在比較 | ○ | ○ |
| Word 変更履歴 `<w:del>` 幽霊テキスト自動除外＆全角半角ノイズ吸収 | ○ | ○ |
| 比較できる段落数 | 先頭 40 段落まで | **無制限** |
| **差分監査 HTML レポート出力**（そのまま共有・PDF印刷対応） | — | **○** |
| **レビューチェックリスト CSV 出力**（Excel / スプレッドシート対応） | — | **○** |
| 単一ポータブル HTML（Win / Mac / Linux 永続利用・v1.x 無料更新） | Lite 版（¥0） | **Pro 版（14日不具合無償修正対応）** |

---

## 正直な制限事項・免責

- Word（`.docx`）、テキスト層付き PDF、`.txt` / `.md` に対応。スキャン画像のみの PDF（OCR 必須）および旧バイナリ `.doc` は非対応です（テキスト層のない PDF は「変更0件」と誤判定せず明示エラーを返します）。
- フル PDF 編集ソフトではありません。本ツールはテキスト差分抽出補助であり、法的助言・リーガルレビュー代行を行うものではありません。

---

## 関連する無料シミュレーター・技術解説（全14ツール）

- 📄 **[国内PDF比較・編集ソフト4社「3年累計＆Adobe解約料」コスト比較シミュレーター（無料）](https://mscsupport2026-lab.github.io/jp-pdf-compare-watch/)**
- ✍️ **[国内電子契約4社「3年累計＆1通従量課金」コスト比較シミュレーター（無料）](https://mscsupport2026-lab.github.io/jp-esign-cost-watch/)**
- 📘 **[技術解説：Word `.docx` ↔ PDF 契約書差分チェッカーの純JS実装（Zenn）](https://zenn.dev/mg_ventures/articles/4853760c4f2352)**
- 📝 **[実務ガイド：契約書のこっそり書き換えを外部送信ゼロで見抜く方法（note）](https://note.com/hiroshima1989/n/n1a66de00a753)**
- 🛠️ **[MG Ventures 無料ローカルツール館（全14ツール一覧）](https://mscsupport2026-lab.github.io/)**
