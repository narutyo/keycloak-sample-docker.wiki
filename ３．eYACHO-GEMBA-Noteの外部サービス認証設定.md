## 設定する値について
docker-composeで起動したKeycloakサーバーに認証する際にeYACHO/GEMBA Noteに設定する値は以下の通りです。
| パラメータ名 | 設定値 |
| --- | --- |
| サービス名 | 任意の名称（文字列） |
| サービスキー | ※変更不可（そのままにしておいてください） |
| 認可エンドポイント | http://localhost:1085/realms/master/protocol/openid-connect/auth |
| トークンエンドポイント | http://localhost:1085/realms/master/protocol/openid-connect/token |
| 失効エンドポイント | http://localhost:1085/realms/master/protocol/openid-connect/logout |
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

## eYACHO/GEMBA Noteへ認証情報の登録
docker-composeで起動したKeycloakサーバーに認証する際にeYACHO/GEMBA Noteに設定する値は以下の通りです。
| 操作 | 画面イメージ |
| --- | --- |
| 「三」＞「外部サービス認証設定の管理」を開きます。 | ![image](https://user-images.githubusercontent.com/75872607/230518806-e78222d4-4977-4672-a72d-ef891bf70d6b.png) |
| 「認証設定を追加」をクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/230534918-191156e4-22c5-4bd8-b304-c7581b749a80.png) |
| 各設定項目（参照：本ページ／設定する値について）を入力し、「認証」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/230535138-33404851-c17a-49c6-b731-414fbd41f082.png) |
| Keycloakに登録した「Username or email」「Password」を入力して「Sign in」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/230539474-764f4b6b-7bd3-4fdf-9c11-b9545e8b50a1.png) |

## eYACHO/GEMBA NoteからKeycloakサーバーへのログイン／ログアウト（２回目以降）
| 操作 | 画面イメージ |
| --- | --- |
| 「三」＞「システムオプション」を開きます。 | ![image](https://user-images.githubusercontent.com/75872607/230540022-83d8173c-b889-4cc3-9a23-cb99d4bc86fd.png) |
| 「他サービスのアカウント」を開きます。 | ![image](https://user-images.githubusercontent.com/75872607/230540187-806c46ab-76b4-4b28-83e6-55bd13084ccc.png) |
| 外部サービス認証の「サービス名」に対応する「ログイン」ボタンもしくは「ログアウト」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/230540319-d227fb59-a85c-4f6b-b1d9-83d9427863bf.png) |


