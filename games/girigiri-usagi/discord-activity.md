# ギリギリうさぎ Discordアクティビティ試作（2026-12-27）

## できたもの
- activity.html: 本体ゲーム＋Discord Embedded App SDK組み込み（CDNから読み込み、失敗したら通常プレイにフォールバック）
- Discord内（frame_id付き）でのみSDKを起動し、参加者名を上部に表示。参加者取得はスコープ不要のため認証なしで試す形
- 秘密情報（client secret・bot token）は入れていない
- 通常ブラウザでは今まで通り遊べる（検品済み）

## アプリ選択の判断材料
- 既存アプリ「にゃむ」(Client ID 1578080178331193394) を使う: 登録が速い。ただし名前・アイコンがにゃむのままアクティビティ一覧に出る。会議記録ボットと同居するので、設定変更の影響範囲が広い
- 新規アプリ「ラビィの夜のゲーム工房」を作る（推し）: 名前・アイコンを工房に合わせられ、今後のゲーム追加も同じアプリで済む。作成は数分
- activity.html の DISCORD_CLIENT_ID は現在にゃむのID。新規アプリにしたら1行差し替え

## ポータル承認束（らびっと🐰が押すだけ）
1. https://discord.com/developers/applications を開く
2. （新規の場合）New Application → 名前「ラビィの夜のゲーム工房」→ Create
3. 左メニュー Activities → Enable Activities をオン
4. URL Mappings に追加:
   - Prefix `/` → Target `rabbit-nft.github.io/rabii-night-game-workshop/games/girigiri-usagi`
   - Prefix `/cdn` → Target `cdn.jsdelivr.net`（SDK読み込み用。activity.html側の読み込み先調整が要る場合はラビィが直す）
5. Installation → User Install / Guild Install を有効化
6. 自分のサーバーのボイスチャンネル → アクティビティ（ロケット）→ 工房アプリを選んで開く

※ 4のCDNマッピングはDiscordのプロキシ制約（未登録ホストへの通信は遮断）対策。実機でSDKが読めない場合は、SDKをリポジトリ同梱に切り替える。

## 未確認点
- Discord実機で開けるか、参加者名が出るか（ポータル登録後に確認）
- 認証なしで参加者名が取れるか（取れなければ人数表示か非表示にフォールバック済み）
