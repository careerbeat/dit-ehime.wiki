# たろうのお勉強ページ<br>セキュリティ関連用語 
[ディジタル署名](https://github.com/careerbeat/dit-ehime/wiki/%E3%83%87%E3%82%A3%E3%82%B8%E3%82%BF%E3%83%AB%E7%BD%B2%E5%90%8D)<br>
[ワンタイムパスワード](https://github.com/careerbeat/dit-ehime/wiki/%E3%83%AF%E3%83%B3%E3%82%BF%E3%82%A4%E3%83%A0%E3%83%91%E3%82%B9%E3%83%AF%E3%83%BC%E3%83%89)

## 「チャレンジレスポンス方式」と「ゼロ知識証明」
リモートアクセス時に用いるCHAP(ChallengeHandshakeAuthenticationProtocol)等の
認証プロトコルでは、認証される側が隠し持つパスワード文字列を平文で送信せずとも
認証する側はユーザを認証できる。
この時、認証する側が送付する乱数を「チャレンジコード」と呼ぶ。<br>
チャレンジレスポンス方式の一般的な手順
1. ユーザのパスワードを秘密鍵とみなし、対をなす公開鍵を認証する側に登録させる
2. ユーザ認証時は、認証する側が送付する乱数に署名をかけさせる
3. その返信を事前登録の公開鍵で復号し、送付した乱数と同じ値が得られれば真正なユーザであると判断する



<br><br><br><br><br><br><br><br><br>
[aso_hack](https://github.com/careerbeat/dit-ehime/wiki/aso_HACK_wiki)<br>
[前ページに戻る](https://github.com/careerbeat/dit-ehime/wiki/2017%E6%96%B0%E5%8D%92_SOC%E7%A0%94%E4%BF%AE)