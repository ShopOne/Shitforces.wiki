初期状態にAdminアカウント等が無いため、開発時にデータベースを操作してAdminを作る必要があります。<br>
またそれ以外にも必要そうな部分は操作方法やカラムの説明等をします。<br>
コマンドについては、postgresqlのテーブルにログインしてから実行して下さい。<br>
このWikiの開発環境のままであれば
```
データベース db
アカウント名 shop_one
パスワード pass_pass
```
です。

## accountInfo
アカウント情報が入っています。webからアカウントは作成できます。<br>
ADMINアカウントを作成する場合は、データベースで<br>
`UPDATE accountInfo set permission = 'ADMINISTER' where name = '?'`<br>
を記入して下さい。 ? にはAdmin化させるアカウント名を入れてください。 アカウント名がadminであれば<br>
`UPDATE accountInfo set permission = 'ADMINISTER' where name = 'admin'`<br>
です。<br>
<br>
Adminアカウントは、アカウントページのタブからコンテストの作成、全てのコンテストの閲覧/提出権限があります。
