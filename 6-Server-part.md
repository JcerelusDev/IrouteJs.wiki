To prevent cannot get and to be able to copy any routing page in a browser and get the specific content do as follow in your express server : 

```javascript
var express = require ("express")
const app = express()
var path = require("path")
app.use(express.static(path.join(__dirname,"public")))

require("dotenv").config()


app.get(/.*/, (req, res) => {//Regex pattern
  res.sendFile(path.join(__dirname, "public", "index.html"));
});

port = process.env.PORT 




app.listen(port,()=>{
console.log("server is running on " +port )
})
```

### Here is the link to example folder :

https://github.com/JcerelusDev/IrouteJs/tree/master/Example
