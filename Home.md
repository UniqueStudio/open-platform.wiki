# Open platform api has several part:
1. [Third Party APP Access Key](./1.-Third-Party-APP-Access-Key)
2. [Third Party APP Login Process](./2.-Third-Party-APP-Login-Process)
3. [Third Party APP Get Unique Studio Info](./3.-Third-Party-APP-Get-Unique-Studio-Info)
4. [Third Party APP Push Message](./4.-Third-Party-APP-Push-Message)
6. [Third Party APP Short URL](./6.-Third-Party-APP-Short URL)
# ATTENTION

## 1. Auth Method
* Get your `Access Key` from [Third Part App Access Key](./1.-Third-Party-APP-Access-Key)
* When requesting, add `AccessKey: the AccessKey you got` in header

## 2. Internal Error Respond Example

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "code":400,
    "message":"Error Message"
}
```