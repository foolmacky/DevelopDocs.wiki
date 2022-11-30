## ■ Oracleの自動ロックの制御は甘くみない方が良い
- [Oracle Document](https://docs.oracle.com/cd/E82638_01/sqlrf/Automatic-Locks-in-DML-Operations.html)
- [参考ページ](https://www.shift-the-oracle.com/lock-event-enqueue/table-lock-matrix.html)
- 昔はストレージ(メモリ)のpage単位でロックされてたりしたが、現状のDMLの自動ロックはrow単位となっているようだ
- 多数のrowをバッチ的に更新したりするときには、（それが普通だが）ロックの開始はあくまでそのrowが「select」されたタイミングになるため、SQLの実行を開始した時点で、すべてのrowがロックされるわけではない。開放されるのはcommitがされた時点となる。