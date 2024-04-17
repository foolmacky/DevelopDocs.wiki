## ■ Oracleのスクリプトのレイヤー
- わかりにくいのだが、Oracleのスクリプティングには2つのレイヤーがあり、コマンドや変数の扱いが異なっている
- 一番外側はSQL Plusのスクリプトで、当然ながらSQL Plus上でしか処理できない。
- その下にPL/SQLのスクリプティングがある。
- コマンド類や制約が異なっているのは、当然だが、ついつい混乱するのはそれぞれのレイヤーで定義される変数と、スクリプト内での参照の仕方、更新方法だ。
- コマンドはそれぞれの環境上でしか使えないが、変数については、SQL Plusで定義した変数をPL/SQLでも参照できてしまうのが、混乱の元だ。
## ■ SQL Plusの変数
- defineコマンドを使って設定する変数。参照するには変数名に\&をつけて使う。単純なテキストの置換機能に過ぎないため、SQLの中で、文字列変数として利用するには参照の前後にクオーテーションをつけなくてはならない。
```
def temp=12
select * from scot where month = '&temp';
```
- 値に再度代入するのもdefineコマンドを使う。
- この変数はPL/SQLブロックでもそのまま参照することができ、使い方もSQL Plusレイヤーと同じ。ただし、PL/SQLレイヤーでは値を更新することはできない。
## ■ variable変数
- variableコマンドを使って定義する。型の概念を持つちゃんとした変数。SQL Plusのスクリプト上で定義し参照もできるが、値の代入はPL/SQLブロック内でのみ可能。
- なのでSQL Plusスクリプトで代入する場合は、無名ブロックを使って行う。
- 参照するときは、SQL Plusスクリプト上ではそのまま参照するが、PL/SQLブロックでは「:」をつける必要がある。
```
variable v_table_name varchar2(128)

begin
    for i in 0..10 loop
        :v_limit := i;
        @sqls/&table_name
        commit;
    end loop;
    :v_table_name := '&table_name';
    dbms_output.put_line(:v_table_name || ' executed.');
    end;
/
```