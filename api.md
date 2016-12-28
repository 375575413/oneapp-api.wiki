# 设备云 app3.0 接口说明

## 调用方式
直接发送请求到 服务器地址 + 端口 + 接口URL（如调开发机登录接口：http://172.19.3.65:5003/user/login）
，主要请求类型


### 登录
URL: `/user/login`

METHOD: POST

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| username  | 用户名 |
| password | 密码 |

返回值

```text
成功：
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ",  
    "data": {
        "token": "888888888888888",    //登录成功后获得的会话token，后续请求可直接使用该token验证
        "session": "",  // 还不确定是否有需要
        "expire": 86400  //token有效期，考虑到期后如何刷新token避免重新登录，现在的有效期默认是30天
    }
}
失败：
{
    code: 500,  // 返回非 0 的值
    msg: '无法获取您的登录IP' // 错误信息
}
```


### 注册
URL: `/user/register`

METHOD: POST

参数

| 参数名称       | 说明       |
| ------------- | :-----:    |
| username      | 用户名 |
| password      | 密码 |
| user_type     | 用户类型 1：个人，2： 企业|
| company_name  | 公司名（仅企业注册需要）|
| company_contacter| 企业联系人（仅企业注册需要）|
| company_tel| 企业联系电话（仅企业注册需要）|

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ" // 失败有具体错误说明
}
```


### 发送手机验证码

URL: `/sendSmsCode`

METHOD: POST

有效时间15分钟，60内同一号码不能重复发送验证码

参数

| 参数名称       | 说明       |
| ------------- | :-----:    |
| phone| 接收手机号码 |

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "验证信息发送成功" // 失败有具体错误说明
}
```

### 找回密码第一步验证手机验证码

URL: `/user/checkResetCode`

METHOD: POST

手机号码为在‘安全设置’里面绑定了的手机号，否则无法重置密码

参数

| 参数名称       | 说明       |
| ------------- | :-----:    |
| phone| 接收手机号码 |
| smsCod| 收到的验证码 |

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "xxx"  // 失败有具体错误说明
}
```

### 找回密码第二步，设置新密码

URL: `/user/resetPassword`

METHOD: POST

手机号码为在‘安全设置’里面绑定了的手机号，否则无法重置密码

参数

| 参数名称       | 说明       |
| ------------- | :-----:    |
| password| 密码|
| password_confirm| 确认密码 |
| reg_phone| 手机，即第一步发送验证码的手机 |

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "xxx"  // 失败有具体错误说明
}
```


### 获取个人资料

URL: `/user/getInfo`

METHOD: POST

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称       | 说明       |
| ------------- | :-----:    |

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "xxx"，  // 失败有具体错误说明
    "data": { 
         avatar:"http://www.getfile.com/123/2016/12/20/ee103aa5a45633c71147f963349667c8.jpg",
     email:null,
     find_skey:null,
     find_time:null,
     id:32454,
     last_login_ip:"192.168.28.8",
     last_login_time:"2016-07-07 16:59:23",
     nickname:"123321",
     reg_from:4,
     reg_ip:"192.168.28.12",
     reg_time:"2016-06-12 09:53:55",
     reg_way:1,
     status:"{"APP": 1, "ONENET": 1}",
     tags:null,
     tel:"",
     tel_app:null,
     uc_id:32454,
     user_type:1,
     username:"",
     detail: {内容参照数据库}      
    }
}
```


### 获取个人资料

URL: `/user/editInfo`

METHOD: POST

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称       | 说明       |
| nickname | 用户昵称    |
| avatar | 头像路劲  |
| detail | 详细    |

detail中可包括以下参数{nickname：'',avatar:'', tel: '', email:''}

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明    
    }
}
```




### 产品（项目）列表

URL: `/project/list`

METHOD: get

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称       | 说明       |
| page_size| 单页条数非必要   |
| page| 取第几页非必要   |
| pub_count| 要获取的公开产品条数（），非必要   |
| ee_count| 要获取的私有产品条数，非必要   |

         *  page_size: 一页多少条信息（默认20），page: 获取第几页的信息（默认 1），
         *  pub_count:需要获取的公有产品数（默认 10）， ee_count:需要获取的私有产品数（默认 10）
         *  因现有的接口公开产品跟私有产品是分开获取的，如果列表需要同时分列出两者，则一样区 10 条再按时间排序，如果上面
         *  pub_count + ee_count 应该等于 page_size，前两者如果有一个为 0 时则不进行该类的查询，例如：发现返回的数据已经
         *  不足，说明该类的数据已经没有更多了，则可以传入 0,表示不再提取该类的数据
返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明   
    ee_pro_count：ee_pro_count，// 本次获取到的实际私有产品数量
    pub_pro_count： pub_pro_count，// 本次获取到的实际公开产品数量
    data_count:2，
    info:"testAPI"，
    page_size:20，
    status:"success"，
    total_count:"2" ,
    data: [{// 公开产品
         "id": 1407,
      "title": "又是一个产品",
      "device_count": 0,  // 设备总数
      "app_count": "0",  // 应用数
      "apikey_count": 1,  // appkey数
      "total_trigger": 0 // 触发器数
    },{        //  私有的产品有 特定的countsData 属性，可用来判断是否是私有产品
      "countsData": {  // 统计信息
        "member": {  // 团队成员数
          "total": 2
        },
        "event": {  // 事件
          "total": 0,
          "new_today": 0,
          "new_yestoday": 0
        },
        "device": {  // 设备
          "total": 0,
          "new_today": 0,
          "new_yestoday": 0,
          "online": 0
        },
        "sensordata": { // 传感器
          "total": 0,
          "new_today": 0,
          "new_yestoday": 0
        }
      },
       "id": 1407,
       name:"私有的产品"

    }...]  // 产品详细信息
}
```


### 我的收藏列表

URL: `/favorite/list`

METHOD: get

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称       | 说明       |
| type| 收藏类型   |

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
    data: [{
      "id": 950,
      "uc_id": 32454,
      "favo_type": 3,
      "create_time": "2016-12-20T09:06:51.000Z",
      "data": {
        "obj_id": 8824
      },
      "detail": {    // 具体收藏的信息，设计中只有（应用、设备）名字，所有暂时只提供名字
        "id": "8824",
        "name": "花都不得了"
      }
    },{}...]  // 详细信息
}
```
