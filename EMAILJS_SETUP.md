# EmailJS設定手順

このポートフォリオサイトのお問い合わせフォームからメールを送信するために、EmailJSの設定が必要です。

## 1. EmailJSアカウント作成

1. [EmailJS](https://www.emailjs.com/) にアクセス
2. アカウントを作成（無料プランで十分です）

## 2. Email Service設定

1. EmailJSダッシュボードで「Email Services」をクリック
2. 「Add New Service」をクリック
3. Gmailを選択
4. Gmailアカウント（ppo048970@gmail.com）でログイン
5. Service IDをコピー（例：service_xxxxxxx）

## 3. Email Template作成

1. 「Email Templates」をクリック
2. 「Create New Template」をクリック
3. 以下のテンプレートを作成：

**件名**: ポートフォリオサイトからのお問い合わせ

**本文**:
```
お名前: {{from_name}}
メールアドレス: {{from_email}}

お問い合わせ内容:
{{message}}
```

4. Template IDをコピー（例：template_xxxxxxx）

## 4. Public Key取得

1. 「Account」→「API Keys」をクリック
2. Public Keyをコピー

## 5. コードの更新

`index.html`の以下の部分を実際の値に置き換えてください：

```javascript
// EmailJS初期化
(function() {
  emailjs.init("YOUR_PUBLIC_KEY"); // ← 実際のPublic Keyに変更
})();

// メール送信部分
emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams) // ← 実際のService IDとTemplate IDに変更
```

## 6. 動作確認

1. サイトを開く
2. Contactタブをクリック
3. フォームにテストデータを入力
4. 送信ボタンをクリック
5. ppo048970@gmail.comにメールが届くことを確認

## 注意事項

- 無料プランでは月100通まで送信可能
- 本番環境では適切なセキュリティ対策を検討してください
- スパム対策のため、reCAPTCHAの追加も推奨します 