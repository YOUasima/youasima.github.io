# website/（Metrotact の公開ページ・生成物）

このフォルダの中身は `npx tsx tools/web-gen.ts` が作ります（手で編集しない）。正本は docs/legal/（利用規約・プライバシーポリシー・特定商取引法に基づく表記）と docs/support/（サポートの FAQ）です。
公開先は GitHub Pages のユーザーサイト（https://youasima.github.io/）です。公開の手順は docs/plans/WEB1_plan.md にあります。

- app-ads.txt: 今は置いていません。AdMob の正式な行が決まったら、このフォルダの直下（website/app-ads.txt＝https://youasima.github.io/app-ads.txt）に置きます。
- .nojekyll: GitHub Pages の Jekyll の処理を止めるための空のファイルです（消さない）。
