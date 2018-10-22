# 4.1 Update User Info

Get department users info.

**URL** : `https://open.hustunique.com/weixin/department/:departmentID`

**Method** : `GET`

**Auth required** : AccessKey


## Success Response

**Code** : `200 OK`

**Content example**

```json
{
   "code":200,
   "data":[
      {
         "userid":"XXX",
         "name":"XXX",
         "department":[
            3
         ],
         "mobile":"17371266552",
         "email":"",
         "status":1,
         "avatar":"http://wx.qlogo.cn/mmopen/WdWvfOpYBnN8yyBUkpicErF54dLCbYMDHjC1XFMXeRO031uOGHoChUN2uE6V/0",
         "telephone":"",
         "english_name":""
      }
   ],
   "msg":"Done"
}
```

# 3.2 Get Department List

Get wexin work department list.

**URL** : `https://open.hustunique.com/weixin/department`

**Method** : `GET`

**Auth required** : AccessKey


## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "code": 200,
    "data": [{
		"id": 1,
		"name": "UniqueStudio",
		"parentid": 0,
		"order": 100000000
	    }],
    "message": "OK"
}
```

