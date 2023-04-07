## 設定する値について
docker-composeで起動したKeycloakサーバーに認証する際にeYACHO/GEMBA Noteに設定する値は以下の通りです。
| パラメータ名 | 設定値 |
| --- | --- |
| サービス名 | 任意の名称（文字列） |
| サービスキー | ※変更不可（そのままにしておいてください） |
| 認可エンドポイント | http://localhost:1085/auth/realms/master/protocol/openid-connect/auth |
| トークンエンドポイント | http://localhost:1085/auth/realms/master/protocol/openid-connect/token |
| 失効エンドポイント | http://localhost:1085/auth/realms/master/protocol/openid-connect/logout |
| ユーザ情報エンドポイント | ※入力不要 |
| クライアント識別子 | 「２．Keycloakサーバーの設定」で設定したクライアント識別子 |
| リダイレクトURI | http://localhost:1080 |
| スコープ | ※入力不要 |

## UWPアプリケーションからlocalhostに接続を許可するための設定
eYACHO/GEMBA Noteからdocker-compose環境にアクセスするための設定です。<br />
使用したいアプリに対応するコマンドをコマンドプロンプトで実行してください。

| アプリ | 実行するコマンド |
| --- | --- |
| eYACHO for Business 6 | CheckNetIsolation.exe LoopbackExempt -a -n=MetaMoJiCorporation.GEMBANoteforBusiness6_dprdgbsyk6pq |
| eYACHO Viewer 6 | CheckNetIsolation.exe LoopbackExempt -a -n=MetaMoJiCorporation.eYACHOViewer6_dprdgbsyk6pqc |
| GEMBA Note for Business 6 | CheckNetIsolation.exe LoopbackExempt -a -n=MetaMoJiCorporation.eYACHOforBusiness6_dprdgbsyk6pqc |
| GEMBA Note Viewer 6 | CheckNetIsolation.exe LoopbackExempt -a -n=MetaMoJiCorporation.GEMBANoteViewer6_dprdgbsyk6pqc |