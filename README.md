# website/（Metrotact の公開ページ・生成物）

このフォルダの中身は `npx tsx tools/web-gen.ts` が作ります（手で編集しない）。正本は docs/legal/（利用規約・プライバシーポリシー・特定商取引法に基づく表記）と docs/support/（サポートの FAQ）です。
公開先は GitHub Pages のユーザーサイト（https://youasima.github.io/）です。公開の手順は docs/plans/WEB1_plan.md にあります。

- app-ads.txt: AdMob の発行者の 1 行（`google.com, pub-…, DIRECT, f08c47fec0942fa0`）＝生成物（発行者 ID は src/ads/adUnits.ts の本番の広告 ID から）・公開の URL＝https://youasima.github.io/app-ads.txt（このフォルダの直下）。AdMob のクロールは、App Store の掲載と App Store Connect のマーケティング URL（https://youasima.github.io/）の設定の後（反映まで最大 24 時間）。
- .nojekyll: GitHub Pages の Jekyll の処理を止めるための空のファイルです（消さない）。
