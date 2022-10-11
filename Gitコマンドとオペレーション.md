## ■ 基本的な流れ
- 更新したいremote共通リポジトリを自分のremote privateリポジトリにforkする(GitHub UI上で）
- remote privateリポジトリをoriginとしてローカルに取得、ブランチを作成して編集、更新、テスト
- git cloneした時点で、自動的にorigin設定される
- remote共通リポジトリは upsteamとしてnetwork設定する。直接更新しないので、httpsでのURLで。
- originに対してlocalのブランチをpush
- upstreamに対してoriginのブランチからPull Requestを作成（GitHub UI上で）
```
git clone git@github.com/hoge/hoge.git
cd hoge
git remote add upsteam git://github.com/hoge/hoge.git

//ごちゃごちゃしてわけわかになったら、再度矯正取得・更新
git checkout master && git fetch upstream && git reset --hard upstream/master && git push origin master

git checkout -b [branch name]

git add -u
git push origin hoge
//remote共通リポジトリでPull Requestを作成

//設定値の参照
git config --list

//remote設定の確認
git remote -v

//remoteの他人のブランチを指定してローカルに取得する場合
git clone -b [branch name] git@github.com:[他の誰か]/hoge.git -b [branch name]

//特定のコミットをローカルに取得する場合、一旦masterをcloneし、コミットIDでcheckoutする
git clone https://github.com/hoge/hoge.git
cd hoge
git checkout [commit ID]
//すでにclone済みだったら、git pullで取得する。localのブランチは存在していなくてOK
git pull upstream [remote branch:local branch]

//pullはfetchとmergeを同時に実行する。実行するとマージした内容が表示される
git pull upstream hoge

//remote branchを削除する。コロンの左辺は通常はローカルのブランチを指定するが、それをブランクにする
git push origin :tmp
//または--delete optionをつける
git push --delete origin hoge

```
- 基本的にgitコマンドはローカル側は現在のカレントが自動的に選択されるので、指定するのはあくまでリモート側
- 特定のブランチでソースを更新すると、コミットするまではそのファイルはlocalのすべてのブランチで更新後の内容で見える。コミットすると初めてそのブランチのファイルとしてfixされ、他のブランチでは更新前のファイルが見えるようになる
- ファイルの削除も同様で、削除をコミットするまではどのブランチでも削除されているように見え、コミットすると他のブランチでは存在していることになる
- branchから更にbranchを生成することも可能。git branchする際のカレントが、元ブランチになる
- originに、pushする際は、基本的にローカルのブランチ名と、リモートのブランチ名は合致させる。ローカルのカレントを別のブランチとしてpushする事はできない。