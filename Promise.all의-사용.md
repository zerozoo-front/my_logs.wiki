```ts
async function fn(){
   const temp = await Promise.all(
        [1,2,3].map(num=>{
            return thisIsAsyncFn(num);
        })
    )
    return temp;
}

const allSetteled = awiat fn();
```