# 6.1 Generate Short Url

Generate Short Url

**URL**：`https://open.hustunique.com/genurl`

**Method**:`Get`

**Auth required** : AccessKey

## Request Json

**content example**:

```json
{
    "number":3,
     "urllist":[
         "www.google.com",
         "www.github.com",
         "https://www.bilibili.com/video/BV18E41177zQ?from=search&seid=472887671426257925"
     ]
}
```

## Success Response

**Code**:`200 OK`

**Content example**:

```json
{
    "urls":{
        "https://www.bilibili.com/video/BV18E41177zQfrom=search\\u0026seid=472887671426257925":"http:/127.0.0.1:7073/v/1",
        "www.github.com":"http:/127.0.0.1:7073/v/l",
        "www.google.com":"http:/127.0.0.1:7073/v/v"
    }
}
```



