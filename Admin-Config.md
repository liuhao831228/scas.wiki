# API
## 2 Department
### 2.1 新建部门
> Path: /orgn/department

> Method: POST

> 请求参数
```
{
	"deptName" : "研发部1",
	"code" : "RD-001",
	"orgDomain" : "abc",
	"enable" : true,
	"deptDesc" : "This is a rd dept"
}
```
> 请求相应

```                            
{
    "code": 0,
    "message": "ok",
    "data": {
        "deptName": "研发部2",
        "deptDesc": "This is a rd dept",
        "code": "RD-002",
        "id": 1,
        "pgid": -1,
        "enable": true,
        "orgDomain": "abc"
    }
}
```

### 1.2 短信验证码校验
> Path: /reg/next

> Method: GET

> 请求参数

参数   | 字段类型 | 说明 
:-----|:------:|-----:
phone | string | 注册手机号码 
token | string | 手机验证码，测试123456

> 请求相应

返回字段|字段类型|说明                              
:-----   |:------|:-----------------------------   
code   |int    |返回结果状态。0：正常；1：错误。  
message   | string | 错误描述
data   | json string | 业务数据对象