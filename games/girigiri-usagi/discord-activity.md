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

## 登録完了（2026-12-27）
- アプリ名「らびっと🐰ゲーム工房」、Application ID 1586448517436809339
- Activities有効、URL Mappings `/`→rabbit-nft.github.io/rabii-night-game-workshop/games/girigiri-usagi、`/cdn`→cdn.jsdelivr.net、Installation（User/Guild）両方有効
- activity.html の DISCORD_CLIENT_ID をにゃむのものから 1586448517436809339 へ差し替え済み

## 試し方
1. Discordで自分のサーバーのボイスチャンネルに入る
2. アクティビティ（ロケットのアイコン）→「らびっと🐰ゲーム工房」を選ぶ
3. 開いたらギリギリうさぎが遊べるか、上部に参加者名が出るか確認
- 招待リンク形式（公式）: https://discord.com/activities/1586448517436809339
- 未検証アプリの間は、開けるのは開発者本人・チーム・招待したApp Testers（最大50人）まで。一般公開にはDiscordの認証（verification）が要る

## 棚方式へ切り替え（2026-12-27 らびっと🐰承認「そうしたい」）
- 1つのアクティビティで複数ゲーム/ツールを選べる棚方式。入口は工房トップ（棚）index.html
- 棚: ギリギリうさぎ／ねむり番犬のよるニンジン／ぐらぐらケーキ積み／うさぎ捕獲／SEポン出し工房（公開済み5件）。縦画面前提、右上Discord小窓を避ける余白、タップはtouchstart/pointerdown/click全部、参加者名表示は棚でも維持（frame_id等はリンクへ引き継ぐ）
- 各ゲーム/ツールに「← 棚へ戻る」（左下、相対パス ../../＋クエリ引き継ぎ）
- ゲーム内リンクは相対パスのみなので、Discord内でもプロキシ経由で通る形

### ポータルで必要な変更（ブラウザ担当）
URL Mappings の `/` を次へ変更する（`/cdn` はそのまま）:
- 変更前: Prefix `/` → Target `rabbit-nft.github.io/rabii-night-game-workshop/games/girigiri-usagi`
- 変更後: Prefix `/` → Target `rabbit-nft.github.io/rabii-night-game-workshop`
- Prefix `/cdn` → Target `cdn.jsdelivr.net`（変更なし）
手順: Developer Portal → アプリ「らびっと🐰ゲーム工房」(1586448517436809339) → Activities → URL Mappings → `/` のTargetを上記へ書き換えて保存 → ボイスチャンネルでアクティビティを開き、棚が出るか・各ゲームへ行って戻れるか・参加者名が出るか確認

### ゲーム直行リンク（custom_id）
公式の形 `https://discord.com/activities/1586448517436809339?custom_id=<slug>` で開くと、棚がcustom_idを読んで該当ゲームへ直接飛ぶ。各ゲーム画面の「🔗 このゲームのリンクをコピー」で、Discord内では直行リンク、通常ブラウザでは公開リンクをコピーできる。
- ギリギリうさぎ: `?custom_id=girigiri-usagi`
- ねむり番犬のよるニンジン: `?custom_id=bankin-ninjin`
- ぐらぐらケーキ積み: `?custom_id=guragura-cake`
- うさぎ捕獲: `?custom_id=rabbit-catch`
- SEポン出し工房: `?custom_id=se-pondashi`
