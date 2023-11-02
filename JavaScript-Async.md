node.jsのエンジンは、ブラウザ上のJavaScriptエンジンに寄せた仕様になってはいるが、ブラウザのエンジンに備わってはいない機構ももつ
<img width="816" alt="スクリーンショット 2023-11-02 18 42 21" src="https://github.com/foolmacky/DevelopDocs/assets/67369945/01a5aa97-f287-424a-bae4-08dd8330b437">
- すべてのmicrotaskは次のmacrotaskが実行される前に完了する。実行環境の状態が「同じ」であることを保証する必要があるため。
- microtask間では連続ですべて処理され、間に他のイベントの処理などは挿入されない。
```
//コードが実行される順番
//1番目

setTimeout(() => {
  //5番目
});

Promise.resolve()
  .then(() => {
    //3番目
  })
  .then(() => {
    //4番目
  });

//2番目
```
## ■ 参考
- event loop https://ja.javascript.info/event-loop#ref-1256
- microtasks https://ja.javascript.info/microtask-queue
- promise, async/await https://ja.javascript.info/async
- engine and event loop https://www.youtube.com/watch?v=8aGhZQkoFbQ
