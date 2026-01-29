# 心の安らぎ - PWAインストールガイド

## 📱 スマホにアプリとしてインストールする方法

### iPhone（Safari）
1. Safariでサイトを開く
2. 画面下の「共有」ボタン（□に↑）をタップ
3. 「ホーム画面に追加」を選択
4. 「追加」をタップ
5. ホーム画面にアイコンが表示されます

### Android（Chrome）
1. Chromeでサイトを開く
2. 画面右上のメニュー（⋮）をタップ
3. 「ホーム画面に追加」または「アプリをインストール」を選択
4. 「インストール」をタップ
5. ホーム画面にアイコンが表示されます

## 🌐 GitHub Pagesでの公開方法

1. GitHubアカウントを作成（無料）
2. 新しいリポジトリを作成
   - リポジトリ名: `meditation-app`（または任意）
   - Public を選択
3. 以下のファイルをアップロード：
   - `meditation-v2.html` → `index.html`にリネーム
   - `manifest.json`
   - `service-worker.js`
   - `icon-192.png`
   - `icon-512.png`
4. Settings → Pages → Source を `main` ブランチに設定
5. 5分後、`https://あなたのユーザー名.github.io/meditation-app/` で公開

## 💡 PWAの特徴

✅ **オフラインで動作** - インターネットなしでも使える
✅ **アプリのように動作** - 全画面表示、ホーム画面から起動
✅ **軽量** - インストールサイズが小さい
✅ **即座にアップデート** - アプリストアの審査不要
✅ **クロスプラットフォーム** - iPhone、Android、PCで動作

## 🚀 次のステップ（収益化）

1. **Google AdSense申請**
   - HTMLに広告コードを追加
   - 承認まで1-2週間

2. **有料機能の追加**
   - Stripe/PayPalで決済
   - プレミアム機能のロック解除

3. **SNSでの拡散**
   - Twitter、Instagram、TikTokで紹介
   - ハッシュタグ: #瞑想アプリ #メンタルヘルス

4. **アプリストア公開（オプション）**
   - Capacitorでラップ
   - App Store/Google Playに申請
