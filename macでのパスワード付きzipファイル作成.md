## ■ UIでのzip圧縮は使えない
- UI上からzipファイルを右クリックで作成できるが、実際に作成してみると解凍時にエラーが出たり、パスワードが正しく機能しない
- コンソール上でzipコマンドを使って圧縮し、圧縮したzipファイルにzipcloakコマンドでパスワードを付ける
```
$ zip [圧縮ファイル名.zip] [元ファイル名]

$ zipcloak [圧縮ファイル名]
Enter password:
Verify password:
```