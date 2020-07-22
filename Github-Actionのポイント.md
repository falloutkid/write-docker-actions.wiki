## Step7:Add input parameters to Hello World's metadata

[該当コメント](https://github.com/falloutkid/write-docker-actions/pull/4#issuecomment-662174137)

>In our actions source code we can access the inputs as if they are environment variables. GitHub Actions takes every inputs: value and converts it by adding INPUT_ and making the value uppercase.

- Github Actionで入力値を設定すると環境変数に値が設定される
- 環境変数は次のルールで変数名が決まる
    - プレフィックスに`INPUT_`がつく
    - 設定した変数名がアッパーケースになる