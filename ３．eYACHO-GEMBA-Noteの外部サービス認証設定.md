## 設定する値について
docker-composeで起動した環境の設定値は以下の通りです。
| パラメータ名 | 設定値 |
| --- | --- |
| サービス名 | 任意の文字列 |
| 認可エンドポイント | http://localhost:1085/auth/realms/master/protocol/openid-connect/auth |
| トークンエンドポイント | http://localhost:1085/auth/realms/master/protocol/openid-connect/token |
| 失効エンドポイント | http://localhost:1085/auth/realms/master/protocol/openid-connect/logout |
| ユーザ情報エンドポイント | ※入力不要 |
| クライアント識別子 | 「２．Keycloakサーバーの設定」で設定したクライアント識別子 |
| リダイレクトURI | http://localhost:1080 |
| スコープ | ※入力不要 |
