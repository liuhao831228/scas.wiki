接口说明文档
# API
## 1 registger
### 1.1 发送短信验证码
> Path: /reg/sms

> Method: GET

> 请求参数

参数   | 字段类型 | 说明 
:-----|:------:|-----:
phone | string | 注册手机号码 

> 请求相应

返回字段|字段类型|说明                              
:-----   |:------|:-----------------------------   
code   |int    |返回结果状态。0：正常；1：错误。  
message   | string | 错误描述
data   | json string | 业务数据对象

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

### 1.3 注册团队
> Path: /reg/submit

> Method: POST

> 请求参数

参数   | 字段类型 | 说明 
:-----|:------:|-----:
name | string | 公司名称 
orgDomain | string | 域名
userName | string | 用户登录名
passwd | string | 密码
code | string | 验证码
phone | string | 注册手机号码

> 请求相应

返回字段|字段类型|说明                              
:-----   |:------|:-----------------------------   
code   |int    |返回结果状态。0：正常；1：错误。  
message   | string | 错误描述
data   | json string | 业务数据对象

### 1.4 用户登录
> Path: /signin

> Method: GET

> 请求参数

参数   | 字段类型 | 说明 
:-----|:------:|-----:
name | string | 注册用户名 
pwd | string | 密码

> 请求相应

返回字段|字段类型|说明                              
:-----   |:------|:-----------------------------   
code   |int    |返回结果状态。0：正常；1：错误。  
message   | string | 错误描述
data   | string | 用户会话sid
 
