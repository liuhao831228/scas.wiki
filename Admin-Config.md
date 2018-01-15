# API
**以下接口请求的header中需要添加sid:{token}, 其中{token}代表用户登录接口返回的token.**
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

### 2.2 修改部门信息
> Path: /orgn/department

> Method: PUT

> 请求参数
```
{
	"id" : 2,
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
        "deptName": "研发部1",
        "deptDesc": "This is a rd dept",
        "code": "RD-001",
        "id": 2,
        "pgid": -1,
        "enable": true,
        "orgDomain": "abc"
    }
}
```

### 2.3 禁用部门
> Path: /orgn/department

> Method: DELETE

> 请求参数
```
{
	"id" : 2
}
```
> 请求相应
```
{
    "code": 0,
    "message": "ok",
    "data": {
        "deptName": "",
        "deptDesc": "",
        "code": "",
        "id": 2,
        "pgid": -1,
        "enable": true,
        "orgDomain": ""
    }
}
```

### 2.4 查询部门信息
> Path: /orgn/department/{id}

> Method: GET

> 请求参数

参数   | 字段类型 | 说明 
:-----|:------:|-----:
id    | int    | 部门id


> 请求相应
```
{
    "code": 0,
    "message": "ok",
    "data": {
        "deptName": "",
        "deptDesc": "",
        "code": "",
        "id": 2,
        "pgid": -1,
        "enable": true,
        "orgDomain": ""
    }
}
```

### 2.5 查询所有部门信息
> Path: /orgn/department/list?domain={domain}

> Method: GET

> 请求参数

参数   | 字段类型 | 说明 
:-----|:------:|-----:
domain | String | 组织域名

> 请求相应
```
{
    "code": 0,
    "message": "ok",
    "data": [
        {
            "deptName": "产品部",
            "deptDesc": "",
            "code": "",
            "id": -1,
            "pgid": -1,
            "enable": true,
            "orgDomain": "abc"
        },
        {
            "deptName": "产品部",
            "deptDesc": "",
            "code": "PD-001",
            "id": 1,
            "pgid": -1,
            "enable": true,
            "orgDomain": "abc"
        },
        {
            "deptName": "研发部2",
            "deptDesc": "This is a rd dept",
            "code": "RD-002",
            "id": 3,
            "pgid": -1,
            "enable": true,
            "orgDomain": "abc"
        },
        {
            "deptName": "研发部1",
            "deptDesc": "This is a rd dept",
            "code": "RD-001",
            "id": 2,
            "pgid": -1,
            "enable": true,
            "orgDomain": "abc"
        }
    ]
}
```