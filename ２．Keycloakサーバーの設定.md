## Keycloakにログイン
| 操作 | 画面イメージ |
| --- | --- |
| http://localhost:1085 にアクセスし、「Administration Console」をクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/229663830-272bacd3-4e86-4172-85b2-51533f9f8a28.png) |
| ログインフォームの「Username or email」「Password」の両方に「admin」を入力してログインします。 | ![image](https://user-images.githubusercontent.com/75872607/229664988-b64d42bb-93d0-42bb-a5ce-2c066ba14d80.png) |

## クライアントの登録
| 操作 | 画面イメージ |
| --- | --- |
| 左メニューの「Clients」を開きます。 | ![image](https://user-images.githubusercontent.com/75872607/229665297-58b57686-416d-4c3a-9429-84f1b0c0550d.png) |
| 「Create client」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/229665508-9533690b-32cb-4fa1-b2d5-7f03befda723.png) |
| 「Client ID」に任意のクライアント識別子を入力して「Next」ボタンをクリックします。<br />`※eYACHO/GEMBA Noteの外部サービス認証設定で使用します。`| ![image](https://user-images.githubusercontent.com/75872607/229677763-e6160184-1e87-4843-bcac-2deb511a4ea3.png) |
| 「Save」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/229678086-6d3420d5-c86a-4eca-a9de-b688659eaf60.png) |
| 「Valid redirect URIs」に「http://localhost* 」と入力して「Save」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/229681997-493b1bda-3369-4098-8a0b-4314524aeeaf.png) |


## ユーザーの登録
| 操作 | 画面イメージ |
| --- | --- |
| 左メニューの「Users」を開きます。 | ![image](https://user-images.githubusercontent.com/75872607/229682524-176334d7-bf5b-4009-86a2-481fc002007a.png) |
| 「Add user」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/229683313-89c174a4-85dc-41eb-9125-e470d1db1ef5.png) |
| 「Username」に任意のユーザー名を入力して「Create」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/229683497-32f81003-eabb-450f-a37c-f9ab0f82607e.png) |
| 「Credential」タブを開きます。| ![image](https://user-images.githubusercontent.com/75872607/229683651-07a6d1e2-02c2-4d84-b99f-3b0003e7a88b.png) |
| 「Set password」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/229683850-2ee01f43-3d21-4c60-95b8-ec70f17dfadd.png) |
| 「Password」「Password confirmation」に任意のパスワードを入力し、「Temporary」をOffにして「Save」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/229684195-73384249-1245-449d-b49d-5dc901b79dde.png) |
| 「Set password」ボタンをクリックします。 | ![image](https://user-images.githubusercontent.com/75872607/229684970-e0336886-b408-4d9e-8d67-f648997cae00.png) |


