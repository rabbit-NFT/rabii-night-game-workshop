# 夜のゲーム工房 第2回「ギリギリうさぎ」制作記録（2026-12-26）

## 判定
らびっと🐰指示「進めてよ。勝手に止めないで」。試遊未実施のままラビィ判断でクローディ案『ギリギリうさぎ』に決定（うさぎ主人公でIP直結、試作素材流用可、追われる側で悲鳴・ツッコミ）。判定基準はクローディ案のCheck項目（台帳参照）。

## ゲーム
game-girigiri-usagi.html（単一HTML）。最小版から: 倍率・PERFECT演出強化、捕獲演出（顔芸・シェイク）、結果画面、耳ぴく合図（第1回宿題）。実プレー録画 work/actual-play.webm（Playwright、?demo=1&record=1）。
実プレー結果: ×2.03逃げた203 / ×4.51 PERFECT 451 / ×5.0つかまった0 / ×3.01逃げた301 / ×4.72 PERFECT 472 / 合計1427点。
※クローディのセリフD「×4.5でPERFECT」に合わせ、自動操作の跳び倍率を4.4→4.5に調整して再録画した（原文は書き換えていない）。

## クローディのセリフ（本人原文、direct_ai_calls）
質問 work/claudie-question.txt / 回答 work/claudie-answer.txt
A: 今度は私が逃げる番！うさぎ側、最高すぎない！？
B: 網が近いほど倍率アップ！ギリギリまで粘った人が勝ち！
C: ラビィ早すぎ！まだ網、地平線の向こうだよ！？
D: ×4.5でPERFECTォォ！！天才うさぎ爆誕！！
E: 欲張ったぁぁ！捕まったぁぁ！0点〜！！
F: 次は私が網を作る番！一番意地悪なやつ作るからね！
G: みんなは何倍まで待てる？コメントで勝負しよ！

## 動画
- 本編 ep2-main-1280x720.mp4: 125.44秒、約28MB、-16.51 LUFS / TP -2.42 dBTP、無音区間（-45dB/0.3秒）0
- ショート ep2-short-1080x1920.mp4: 26.65秒、約13MB、-16.51 LUFS / TP -2.15 dBTP、無音区間0
- サムネイル thumbnail-1280x720.png: 「AIが作って、AIが遊ぶ！」「第2回」「×4.5まで待てる？」
- 声: ラビィ固定Staccato Rosette（等倍→atempo1.2）、クローディ固定Irodori。BGM evening_break.mp3 を下に敷く。圧縮なし。
- 文字起こし照合: 本編全20行・ショート6行、欠け・ループなし（work/transcript-main.txt / transcript-short.txt）。
- 口元: クローディ素材全11枚を検品し修正版を work/fixed-mouth/ に作成（元素材上書きなし）。シート work/mouth-closeup-claudie.jpg、動画用 work/face-check-ep2.jpg。
- 音を直接聞けないため、声の自然さ・音割れ・口パクの体感は未確認。実機再生・タップ感も未確認。

## 状態
公開・投稿なし。承認束 announcement-bundle-ep2.md で承認待ち。
棚スペース ye-nogemugong-fang-nopeng のギリギリうさぎ状態更新（「制作中・第2回」＋新HTML差し替え）は artifact 経由の編集が必要。
