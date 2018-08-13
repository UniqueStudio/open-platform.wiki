# Open platform api has several part:
1. [Third Party APP Access Key](./1.-Third-Party-APP-Access-Key)
2. [Third Party APP Login Process](./2.-Third-Party-APP-Login-Process)
3. [Third Party APP Get Unique Studio Info](./3.-Third-Party-APP-Get-Unique-Studio-Info)
4. [Third Party APP Push Message](./4.-Third-Party-APP-Push-Message)
# ATTENTION

## 1. Auth Method
* Get your `token` from [Third Part App Token](./1.-Third-Part-App-Token)
* When requesting, add `TOKEN: the token you got` in header

## 2. Internal Error Respond Example

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "code":400,
    "message":"Error Message"
}
```