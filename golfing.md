## ■expert GO
https://www.slideshare.net/takuyaueda967/go-77689475
## ■go-sqlmock proc outparam対応
何をしたいのか？
* mockに対して、期待するAction, 期待されるParam0がセットされる
* db.Execが実行され、Param1が与えられる
* 与えられたパラメータがチェックされるが無視される
* param1の内容がparam0に置き換えられる

```
ExpectExec{
	queryBasedExpectation{
		commonExpectation{
			sync.Mutex
			triggered bool
			err       error
		}
	}
		expectSQL string
		converter driver.ValueConverter
		args      []driver.Value
	}
	result driver.Result
	delay  time.Duration
}

db, mock, err := New()

mock.ExceptExec("").WithArgs(param0).WithOutArgs(param1)
db.ExecOut("", param0)
	--param0の値がparam1に置換される
	db.Exec("", param0)
	param0 = param1
```