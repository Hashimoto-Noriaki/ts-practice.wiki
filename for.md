forの条件
```ts
for (初期化; 条件; 更新) {
    // 繰り返し実行される処理
}
```


```ts
// for文を使って二乗を求める関数
function square(n: number): number {
    let result = 0;
    for (let i = 0; i < n; i++) {// n回ループを回す
      result += n;// result に n を加算
    }
    return result;// 最終的な二乗の値を返す
}

  // 実行例
  console.log("実行結果:");
  console.log(`3の二乗: ${square(3)}`); // 9
  console.log(`5の二乗: ${square(5)}`); // 25
  console.log(`10の二乗: ${square(10)}`); // 100
```
```
npx ts-node src/index.ts 

実行結果:
3の二乗: 9
5の二乗: 25

```


