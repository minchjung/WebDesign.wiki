```js
function getLongestElement(arr) {
  if(arr.length === 0) return ""
  let ans = arr.reduce( (acc, string) => {
    return acc[0] < string.length ? [ acc[0], acc[1] ] = [ string.length, string ] : acc;
  }, [0,""])
  return ans[1];
}
```
```js
function getLongestElement(arr) {
  return arr.length === 0 ? "" : arr.reduce((prev, cur) => {
    return prev.length < cur.length ? cur : prev ;
  })
}
```
`reduce((Callback), initialVal)`      
`Callback(para1, para2, para3)`   
`Callback` recursive invoke that para1 is accumulated one like its origin parameter of the recursion
