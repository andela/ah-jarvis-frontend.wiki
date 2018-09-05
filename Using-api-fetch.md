## Using api

example
```js
import api from "./utils"

api({
 method:"POST",
 data:{
   name:"data"
 },
 endpoint:"/users"
}).then(res=>console.log).catch(console.log)