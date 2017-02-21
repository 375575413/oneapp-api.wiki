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
| smsCode      | 验证码 |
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
| smsCode| 收到的验证码 |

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


### 修改个人资料

URL: `/user/editInfo`

METHOD: POST

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称       | 说明       |
| ------------- | :-----:    |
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


### 上传图片

URL: `/user/editIcon`

METHOD: POST

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称       | 说明       |

说明：接口可接受标准 form 表单的文件提交，Content-Type必须为multipart/form-data，因为只提供头像编辑，如果提交多个文件，只处理第一个文件。头像上传后，不会立刻生效，需要林外保存路径

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明    
    }，
  "data": {  // data只在成功是会有文件路径
    // 头像路径
    "path": "/123/2017/01/12/e5415b2d305d1f77f05a14eb3a0f46f7.jpg", 
    "info": null
  }
}
```


### 产品（项目）列表

URL: `/project/list`

METHOD: get

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称       | 说明       |
| ------------- | :-----:    |
| keyWord | 产品名模糊查找非必要   |
| page_size | 单页条数非必要   |
| page | 取第几页非必要   |
| pub_count | 要获取的公开产品条数（），非必要   |
| ee_count | 要获取的私有产品条数，非必要   |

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
    "pub_total_count": 9,  // 所有公有产品总数
    "ee_total_count": 6,   // 所有私有产品总数
    data: [{// 公开产品
      "id": 1407,
      "title": "又是一个产品",
      "device_count": 0,  // 设备总数
      "app_count": "0",  // 应用数
      "apikey_count": 1,  // appkey数
      "total_trigger": 0 // 触发器数
      "connection": http,  // 链接协议只有公开有
      "proType": 1,  // 公开1、私有2
      "dataPortTotal"：111  // 公有产品数据点数总和
    },{  
       "id": 1407,
       title:"私有的产品"
       proType:"2" 公开1、私有2
       sensordata_count:"1" 传感器数量
       device_count:"1" 设备数量
       event_count:"1" 事件数量
       member_count:"1" 成员数量
     
    }...]  // 产品详细信息
}
```



### 我的收藏列表

URL: `/favorite/list`

METHOD: get

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称       | 说明       |
| ------------- | :-----:    |
| type| 收藏类型   |
| page| 当前页数，可选   |
| page_size| page_size 每页显示数，可选   |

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

### 发现应用列表

URL: `/discover/app`

METHOD: get

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| page  | 分页数，可选 |
| page_size | 每页显示记录数，可选(默认20条) |
| uid |查询用户ID，可选|

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
    "data": {
      "total_count":3908  //应用列表总数  
      "data_count":20,    //返回列表数
      "list":[{
         "id": "2797",   //应用编号
         "uc_id": "23444",  //用户编号
         "proj_id": "37940",  //项目编号
         "name": "智能宿舍",    //应用名称
         "description": "智能宿舍控制",     //应用描述
         "logo_path": "http://www.getfile.com/123/device/2016/01/13/137358e3209876d3140eb78fb5187024.jpg", //应用图片
         "openid": "7e190cf0c523e447053f33b7102a1c55",    //应用访问参数
         "status": 10,  //应用状态，10：正常公开，20：正常私有，-10：删除
         "visit_count": "21479",  //访问次数
         "create_time": "2016-01-13T11:35:43.000Z", //创建时间
         "link": "/appview/p/7e190cf0c523e447053f33b7102a1c55",  //访问链接
         "user_info": {               
            "user_name": "dad***jia",    //用户昵称
            "avatar": "http://upfiles.heclouds.com/123/2016/01/14/53fccb1ea4617bb71f8c35f35b21b5de.jpeg" //用户头像
         },
         "comprai_info": {
            "praise_count": 0,   //点攒数
            "comment_count": 0,  //评论数
            "has_praise": 0      //当前用户是否点赞  0 未点赞 1 点赞
            "favo_count": 0      //收藏数  0 未收藏 1 收藏
         }
    },{}...]
   }  // 详细信息
}
```

### 发现应用列表详情

URL: `/discover/appview`

METHOD: post

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| openid  | 应用查询参数，必填|

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
    "data": {
       "id": "8814",  //应用编号
       "proj_id": "1357",  //项目编号
       "uc_id": "37554",   //用户编号
       "openid": "18f5c5608888831aea6bb3a93dbae66a", //应用查询参数
       "name": "公开应用",          //应用名称
       "description": "公开应用",   //应用描述
       "visit_count": "6",    //浏览次数
       "status": 10,          //应用状态
       "logo_path": "http://upfiles.heclouds.com/123/imgList/2016/09/01/e58cb210c8b86ef0416bbb00142d5f9c.jpg", //应用图片
       "public_link": "/appview/p/18f5c5608888831aea6bb3a93dbae66a", //发布链接
       "author_info": {      
         "uc_id": 37554,      //用户编号
         "username": "摩*豆豆豆",  //用户名
         "avatar": "http://www.onenetv3.com/passport/static/files/image_cliper/default-200.jpg" //头像信息
         "summary":  'asd asd ' //个人描述
       },
       "compraise_info": {
         "favo_count": 2,     //收藏数
         "has_favo": 0,       //当前用户是否收藏 0 未收藏 1收藏
         "praise_count": 0,   //点赞数  
         "has_praise": 0,      //当前用户是否点赞 0 未点赞 1 点赞
         "comment_count": 0   //评论数
      }
    }  // 详细信息
}
```

### 发现应用评论详情

URL: `/discover/comment`

METHOD: post

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| id  | 应用编号，必填|
| cursor | 评论记录定位参数，取上一次加载评论返回next_cursor,首次加载评论为0|
| limit | 每页显示记录数，可选|

返回值

```text
{
    "code": 0,       //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
    "data": {
      "next_cursor": 0,  //返回的记录定位，用于加载下一次请求。
      "data_count": 5,   //返回评论数
      "limit": "20",     //每页最大显示记录数
      "total_count": 5,  //总评论数
      "data": [
       {
          "id": 191,        //评论编号
          "proj_id": 6175,  //项目编号
          "obj_type": 13,   //评论的对象类型
          "obj_id": 61708,  //应用编号
          "uid": 39,  //用户编号
          "content": "回复：小红帽 cccc", //评论内容
          "ref_id": 190,     //关联评论编号
          "ref_route": "[187, 188, 189, 190]",  //当前评论的路径信息
          "remote_ip": "192.168.5.9",      //评论人IP地址
          "create_time": "2015-08-05 15:02:31",  //创建日期
          "status": 10,  //评论状态
          "praise_count": 0,  //点赞次数
          "praise_check":0,   //当前用户是否点赞  0 未点赞 1点赞
          "user":{  //评论用户信息
             "uid": 39,  //用户编号
             "user_type": 1,  //用户类型
             "nickname": "养猪**", //用户昵称
             "avatar": "http://www.onenetv3.com/passport/static/files/image_cliper/default-200.jpg" //用户头像
         }
       },{}......
      ],    
    }
}
```

### 发现应用评论增加

URL: `/discover/commentadd`

METHOD: post

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| obj_id  | 应用编号，必填 |
| content | 评论内容,必填|
| ref_id | 关联评论编号，可选|

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
    "data": {
       "id": "761"   //成功返回评论编号
     }  // 详细信息
}
```

### 点赞

URL: `/praise/add`

METHOD: post

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| obj_id  | 点赞的应用（设备、评论）ID，必填 |
| obj_type | 点赞类型,必填（设备点赞 1 应用点赞2 案例点赞3 评论点赞4）|


返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
}
```

### 取消点赞

URL: `/praise/cancel`

METHOD: post

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| obj_id  | 取消点赞的应用（设备、评论）ID，必填 |
| obj_type | 取消点赞类型,必填（设备点赞 1 应用点赞2 案例点赞3 评论点赞4）|


返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
}
```

### 收藏

URL: `/favorite/add`

METHOD: post

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| obj_id  | 收藏的应用（设备）ID，必填 |
| obj_type | 点赞类型,必填（设备收藏 1 应用收藏2）|
| proj_id |项目ID，只有收藏设备才需要|

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
}
```

###取消收藏

URL: `/favorite/cancel`

METHOD: post

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| obj_id  | 收藏的应用（设备）ID，必填 |
| obj_type | 点赞类型,必填（设备收藏 1 应用收藏2）|
| proj_id |项目ID，只有收藏设备才需要|

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
}
```

### 用户反馈

URL: `/user/contact`

METHOD: post

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| name  | 反馈者名,必填 |
| message | 反馈内容,必填|
| phone | 反馈人电话，可选|

返回值

```text
{
    "code": 0,    //错误号，0表示请求成功，非0表示失败
    "msg": "succ"，  // 失败有具体错误说明  
    "insertRet": {
       "": "761"   //成功返回评论编号
     }  // 详细信息
}
```


### 私有产品-设备事件列表

URL: `/private/product/device/event`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| did | 设备ID，必须 |
| page | 当前页, 默认1 |
| page_size | 每一页查询的数量，默认20 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "device": {     //设备信息
    "online": true,  //是否在线
    "modify_time": "2017-01-12 09:04:04",  //变更时间
    "created_time": "2017-01-06 09:45:51", //接入时间
    "device_id": "225106"  //设备ID
  },
  "data": {
    "items": [
      {
        "uuid": "83d4d0ff-d658-3524-b1f7-615e37f667ce", // 事件UUID
        "level": "DEBUG",   //事件类型
        "status": "READED",  //阅读状态，UNREAD|READED
        "device_id": 225106, //设备ID
        "at": "2017-01-11 16:56:32", //上传时间
        "schema_id": 1889 //事件模型ID
      },
	  ......
    ],
    "page_info": {
      "total_count": 7, //事件列表总数
      "data_count": 7,  //返回列表数
      "page": 1,        //当前页
      "page_size": 20   //页大小
    }
  }
}
```

### 私有产品-设备事件详情

URL: `/private/product/device/event/detail`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| did | 设备ID，必须 |
| event_uuid | 事件UUID，必须 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "device": {     //设备信息
    "online": true,  //是否在线
    "modify_time": "2017-01-12 09:04:04",  //变更时间
    "created_time": "2017-01-06 09:45:51", //接入时间
    "device_id": "225106"  //设备ID
  },
  "data": {
    "schema": { // 模型
      "name": "multevent",  // 事件名称
      "type": "record",  //事件类型
      "fields": [  // 事件属性列表
        {
          "name": "multevent1", //　属性名称
          "type": "string",     //　属性类型, 不能为空
          "unit": "cm",         // 单位
          "range_desc": "event", // 取值说明
          "func_desc": "event"  // 功能说明
        },
        {
          "name": "multevent2",
          "type": [
            "null",  //属性可以为空
            "int"
          ],
          "min": "1",   // 最小值, 当类型为 int|long|double 时返回
          "max": "20000", // 最大值, 当类型为 int|long|double 时返回
          "unit": "cm",   // 单位
          "range_desc": "1-20000",
          "func_desc": "+测试事件"
        }
      ],
      "namespace": "com.onenet.regina.p1429.t2"
    },
    "body": {  // 事件值
      "multevent1": "29",  //事件属性值
      "multevent2": {      //属性值可以为空时，返回对象
        "int": 23
      }
    },
    "schema_id": 1899
  }
}
```

### 私有产品-产品全部事件列表

URL: `/private/product/event`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| page | 当前页, 默认1 |
| page_size | 每一页查询的数量，默认20 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "product": { // 产品信息
    "id": 1429,               //产品ID
    "name": "汽车净化系统",  // 产品名称
    "description": "自动净化车内环境", //产品描述
    "status": "UNVERIFIED",
    "favourite": false,
    "process": 1,
    "category": "E0107",
    "industry": 2,
    "os": "Android",
    "carrier": "1",
    "connection": 1,
    "protocol": 1,
    "rgcode": "NEIY2eJnXftqdBiq",
    "sb_rgcode": "SEycdpYm9SZjKOJd",
    "device_current_count": 1,
    "device_limit_count": 5000,
    "group_count": 0,
    "created_time": "2017-01-05 10:53:48" //创建时间
  },
  "data": {
    "items": [
      {
        "uuid": "83d4d0ff-d658-3524-b1f7-615e37f667ce", // 事件UUID
        "level": "DEBUG",   //事件级别
        "status": "READED",  //阅读状态，UNREAD|READED
        "device_id": 225106, //设备ID
        "at": "2017-01-11 16:56:32", //上传时间
        "schema_id": 1889 //事件模型ID
      },
	  ......
    ],
    "page_info": {
      "total_count": 7, //事件列表总数
      "data_count": 7,  //返回列表数
      "page": 1,        //当前页
      "page_size": 20   //页大小
    }
  }
}
```

### 私有产品-设备传感器上报数据列表

URL: `/private/product/device/sensordata`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| did | 设备ID，必须 |
| page | 当前页, 默认1 |
| page_size | 每一页查询的数量，默认20 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "device": {     //设备信息
    "online": true,  //是否在线
    "modify_time": "2017-01-12 09:04:04",  //变更时间
    "created_time": "2017-01-06 09:45:51", //接入时间
    "device_id": "225106"  //设备ID
  },
  "data": {
    "items": [
      {
        "at": "2017-01-12 10:31:56",  // 上报时间
        "body": {   //  上报数据
          "multsand1": "333",   //不能为空的字段数据
          "multsand2": {        //可为空的字段数据
            "int": 555
          }
        },
        "schema": {
          "name": "multsand",  // 传感器名称
          "type": "record", // 传感器类型
          "fields": [
            {
              "name": "multsand1",  // 属性名称
              "type": "string",     // 属性类型
              "unit": "m",          //  单位
              "range_desc": "随机",  // 取值说明
              "func_desc": "测试事件" // 功能说明
            },
            {
              "name": "multsand2",
              "type": [
                "null",   // 可以为空
                "int"     // 属性类型
              ],
              "min": "1",   // 最小值, 当类型为 int|long|double 时返回
              "max": "100000",  // 最大值, 当类型为 int|long|double 时返回
              "unit": "cm",
              "range_desc": "cecece",
              "func_desc": "cececc"
            }
          ],
          "namespace": "com.onenet.regina.p1429.t4"
        },
        "schema_id": 1900
      },
      ......
    ],
    "page_info": {
      "total_count": 2,  //传感器数据列表总数
      "data_count": 2,   //返回列表数
      "page": 1,         //当前页
      "page_size": 20    //页大小
    }
  }
}
```

### 私有产品-产品所有传感器上报数据

URL: `/private/product/sensordata`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| limit | 数量限制，默认20 |

产品对应的传感器上报数据量可能非常大，不能查全部数据，APP端展示最新20条即可。

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "product": {
    "id": 1429,                  //产品ID
    "name": "汽车净化系统",      //产品名称
    "description": "自动净化车内环境",  //产品描述
    "status": "UNVERIFIED", 
    "favourite": false,
    "process": 1,
    "category": "E0107",
    "industry": 2,
    "os": "Android",
    "carrier": "1",
    "connection": 1,
    "protocol": 1,
    "rgcode": "NEIY2eJnXftqdBiq",
    "sb_rgcode": "SEycdpYm9SZjKOJd",
    "device_current_count": 1,
    "device_limit_count": 5000,
    "group_count": 0,
    "created_time": "2017-01-05 10:53:48"
  },
  "data": [
    {
      "at": "2017-01-12 10:31:56",  // 上报时间
      "body": {   //  上报数据
          "multsand1": "333",   //不能为空的字段数据
          "multsand2": {        //可为空的字段数据
            "int": 555
          }
      },
      "schema": {
          "name": "multsand",  // 传感器名称
          "type": "record", // 传感器类型
          "fields": [
            {
              "name": "multsand1",  // 属性名称
              "type": "string",     // 属性类型
              "unit": "m",          //  单位
              "range_desc": "随机",  // 取值说明
              "func_desc": "测试事件" // 功能说明
            },
            {
              "name": "multsand2",
              "type": [
                "null",   // 可以为空
                "int"     // 属性类型
              ],
              "min": "1",   // 最小值, 当类型为 int|long|double 时返回
              "max": "100000",  // 最大值, 当类型为 int|long|double 时返回
              "unit": "cm",
              "range_desc": "cecece",
              "func_desc": "cececc"
            }
          ],
          "namespace": "com.onenet.regina.p1429.t4"
      },
      "schema_id": 1900,
      "device_id": 237184    //设备ID
    },
	........
  ],
  "limit": 20,    //限制数据值
  "data_count": 5 //返回列表数量
}
```

### 私有产品-设备列表 

对应功能：[产品列表（主页）-> 产品--私有 -> 产品-设备（私有）]

URL: `/private/product/device`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| page | 设备通知当前页, 默认1 |
| page_size | 每一页通知查询的数量，默认20 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "product": { // 产品信息
    "id": 1429,               //产品ID
    "name": "汽车净化系统",  // 产品名称
    "description": "自动净化车内环境", //描述
    "status": "UNVERIFIED",
    "favourite": false,
    "process": 1,
    "category": "E0107",
    "industry": 2,
    "os": "Android",
    "carrier": "1",
    "connection": 1,
    "protocol": 1,
    "rgcode": "NEIY2eJnXftqdBiq",
    "sb_rgcode": "SEycdpYm9SZjKOJd",
    "device_current_count": 1,
    "device_limit_count": 5000,
    "group_count": 0,
    "created_time": "2017-01-05 10:53:48" //创建时间
  },
  "data": {
    "device": [
      {
        "online": false,   //是否在线
        "device_id": 225106,   //设备ID
        "modified_time": "2017-01-12 10:30:39",  // 更新时间
        "registered_time": "2017-01-06 09:45:51"  // 注册时间
      },
      ......
    ],
    "page_info": {
      "data_count": 2,   //返回列表数量
      "total_count": 2,  //设备总数
      "page": "1",        //当前页
      "page_size": "20"   //分页大小
    }
  }
}
```

### 私有产品-设备详情

URL: `/private/product/device/detail`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| did  | 设备ID，必须 |
| page | 设备通知当前页, 默认1 |
| page_size | 每一页通知查询的数量，默认20 |

设备档案全部获取；默认设备通知获取前20条，分页信息为page=1, per_page=20，更多设备通知使用通知接口获取。

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "device": {     //设备信息
    "online": true,  //是否在线
    "modify_time": "2017-01-12 09:04:04",  //变更时间
    "created_time": "2017-01-06 09:45:51", //接入时间
    "device_id": "225106"  //设备ID
  },
  "profile": {  //设备档案
    "schema": {
      "name": "multevent", //档案名称
      "type": "record",
      "fields": [    //档案属性
        {
          "name": "mult1",  //属性名称
          "type": "string", //属性类型
          "unit": "kg",     //单位
          "range_desc": "大于10", //取值说明
          "func_desc": "测试多个属性" //功能说明
        },
        {
          "name": "mult2",
          "type": "int",
          "min": "1",
          "max": "100000",  //最小值, 当类型为 int|long|double 时返回
          "unit": "米",     //最小值, 当类型为 int|long|double 时返回
          "range_desc": "1-100000",
          "func_desc": "测试多个属性"
        }
      ],
      "namespace": "com.onenet.regina.p1429.t0"
    },
    "body": {  // 属性值
      "mult1": "10",
      "mult2": 20
    },
    "schema_id": 1896
  },
  "notification": {  // 设备通知
    "items": [
      {
        "uuid": "a8bff00d-74d1-4079-92ad-57e0a4a5b84a",  //通知UUID
        "created_time": "2017-01-12 14:24:59",       //创建或发送时间
        "acked_time": "2017-01-12 14:25:05",         //
        "confirm_time": null                         // 确认时间
      },
      ......
    ],
    "page_info": {
      "total_count": 6,
      "data_count": 6,
      "page": 1,
      "page_size": 20
    }
  }
}
```

### 私有产品-设备通知列表

URL: `/private/product/device/notification`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| did  | 设备ID，必须 |
| page | 当前页, 默认1 |
| page_size | 每一页查询的数量，默认20 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "device": {     //设备信息
    "online": true,  //是否在线
    "modify_time": "2017-01-12 09:04:04",  //变更时间
    "created_time": "2017-01-06 09:45:51", //接入时间
    "device_id": "225106"  //设备ID
  },
  "data": {
    "items": [
      {
        "uuid": "2720fd81-96d2-40c0-8a14-aaa1816dc04c",  //通知UUID
        "created_time": "2017-01-11 15:26:23",      //创建或发送时间
        "acked_time": "2017-01-11 15:26:34",        //
        "confirm_time": null                        //确认时间
      },
      ......
    ],
    "page_info": {
      "total_count": 3,
      "data_count": 3,
      "page": 1,
      "page_size": 20
    }
  }
}
```

### 私有产品-设备通知详情

URL: `/private/product/device/notification/detail`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| did  | 设备ID，必须 |
| notification_uuid  | 通知UUID，必须 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "device": {     //设备信息
    "online": true,  //是否在线
    "modify_time": "2017-01-12 09:04:04",  //变更时间
    "created_time": "2017-01-06 09:45:51", //接入时间
    "device_id": "225106"  //设备ID
  },
  "data": {
    "schema": { //模型
      "name": "multnotice",   // 通知名称
      "type": "record",
      "fields": [ //属性列表
        {
          "name": "multnotice1", //属性名称
          "type": "string",      //属性类型，不能为空
          "unit": "m",           //单位
          "range_desc": "mmmm",  //取值说明
          "func_desc": "mmmmm"   //功能说明
        },
        {
          "name": "multnotice2",
          "type": [
            "null",  // 属性可以为空
            "int"    // 属性类型
          ],
          "min": "1",       // 最小值, 当类型为 int|long|double 时返回
          "max": "100000",  // 最大值, 当类型为 int|long|double 时返回
          "unit": "cm",
          "range_desc": "mmmmm",
          "func_desc": "mmmmm"
        }
      ],
      "namespace": "com.onenet.regina.p1429.t3"
    },
    "body": {  //通知属性值
      "multnotice1": "23",
      "multnotice2": {
        "int": 25
      }
    },
    "schema_id": 1898
  }
}
```

### 私有产品-产品团队成员

URL: `/private/product/member_list`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| pid  | 私有产品ID，必须 |
| page | 当前页, 默认1 |
| page_size | 每一页查询的数量，默认20 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "product": { // 产品信息
    "id": 1429,               //产品ID
    "name": "汽车净化系统",  // 产品名称
    "description": "自动净化车内环境", //描述
    "status": "UNVERIFIED",
    "favourite": false,
    "process": 1,
    "category": "E0107",
    "industry": 2,
    "os": "Android",
    "carrier": "1",
    "connection": 1,
    "protocol": 1,
    "rgcode": "NEIY2eJnXftqdBiq",
    "sb_rgcode": "SEycdpYm9SZjKOJd",
    "device_current_count": 1,
    "device_limit_count": 5000,
    "group_count": 0,
    "created_time": "2017-01-05 10:53:48" //创建时间
  },
  "data": {
    "items": [
      {
        "user_id": 37564,   //用户ID
        "role": "ADMIN",    //角色
        "accepted": true,
        "data": {
          "id": 37564,
          "username": "yuz",               //用户名
          "email": "zhuchunyu_14a@163.com", //邮箱
          "tel": null,
          "tel_app": null,
          "nickname": "google",           //昵称
          "avatar": "http://www.onenetv3.com/passport/static/files/image_cliper/default-200.jpg",
          "user_type": 1,
          "status": "{\"APP\": 0, \"ONENET\": 0}",
          "tags": "[]",
          "detail": "{\"addr\": \"无\", \"user_addr\": \"重庆市 江北区\"}",
          "reg_time": "2017-01-05 10:38:11",
          "reg_ip": "192.168.8.57",
          "reg_from": 1,
          "reg_way": 2,
          "last_login_time": null,
          "last_login_ip": null,
          "find_skey": null,
          "find_time": null,
          "uc_id": 37564
        }
      },
	  ......
    ],
    "page_info": {
      "total_count": 2,  //团队成员数据列表总数
      "data_count": 2,   //返回列表数
      "page": 1,         //当前页
      "page_size": 20    //页大小
    }
  }
}
```

### 通知页-设备消息

对应功能：[通知页->  设备消息]

URL: `/notice/message`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| page | 当前页, 默认1 |
| page_size | 每一页查询的数量，默认20 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "data": {
    "items": [
      {
        "at": "2017-01-19 14:36:31",       // 触发时间
        "_id": "58805e74686bb7247b60c5ab",  // 触发器信息ID
        "value": 54,                  // 触发器值
        "did": 237192,               // 设备ID
        "device_name": "打印机",    //设备名称
        "tid": 546,                  // 触发器ID
        "product_name": "共有产品",  // 产品名称
        "product_id": 1453,         // 产品ID
        "data_type": "trigger"      // 数据类型 触发器数据
      },
      {
        "uuid": "17499843-c4f0-3d34-96e3-5a97197b4875",   // 事件UUID
        "level": "DEBUG",                              // 事件级别
        "status": "READED", 
        "device_id": 237184,        // 设备ID
        "at": "2017-01-12 10:31:33",  // 触发时间
        "schema_id": 1899, 
        "product_id": 1429,        // 产品ID
        "product_name": "汽车净化系统",   // 产品名称
        "data_type": "device"          // 数据类型 事件数据
      },
      ......
    ],
    "page_info": {
      "page": "1",        //当前页
      "page_size": "20",  //页大小
      "total_count": 10,  //团队成员数据列表总数
      "data_count": 10   //返回列表数
    }
  }
}
```

### 私有产品-产品列表

对应功能：[产品列表（主页）-> 产品--私有]

URL: `/private/product/list`

METHOD: GET

header：{token: '登录时返回的 token，附带在 header 里面作为登录凭证'}

参数

| 参数名称  | 说明 |
| ------------- | :-----:      |
| page | 设备通知当前页, 默认1 |
| page_size | 每一页通知查询的数量，默认20 |

返回值

```text
{
  "code": 0,    //错误号，0表示请求成功，非0表示失败
  "msg": "succ",  // 失败有具体错误说明  
  "data": {
    "items": [
      {
        "id": 1429,                       //产品ID
        "name": "汽车净化系统",           //产品名称
        "description": "自动净化车内环境", //产品描述
        "status": "UNVERIFIED",        //产品状态
        "favourite": false,
        "process": 1,
        "industry": 2,
        "device_current_count": 2,
        "device_limit_count": 5000,
        "group_count": 0,
        "created_time": "2017-01-05 10:53:48"
      },
      ......
    ],
    "page_info": {
      "total_count": 2,    //设备总数
      "data_count": 2,     //返回设备数
      "page": "1",         //当前页
      "page_size": "20"    //分页大小
    }
  }
}
```

###  私有产品-产品详情

URL : `/private/projInfo`

METHOD : GET

参数

|  参数名称 | 说明 |
| --- | --- |
| pid | 产品id（必须）|

返回值
```text
{
  "code": 200,
  "msg": "sucssful",
  "data": {
    "proj_name": "私有经济的诞生",
    "proj_id": 1416,
    "normol_code": "NEauqvcYErLk9r2d",
    "sandBox_code": "SEWQ1wJjiPF316xf",
    "industry": "IT服务（系统/数据/维护）",
    "type": [
      "蓝牙设备",
      "车载电器",    //汽车用品>车载电器>蓝牙设备
      "汽车用品"
    ],
    "descrip": "地方服个软东方华润单位大概",
    "os": "Linux",
    "net": "移动",
    "connection": "WIFI",     //联网方式
    "protocol": "HTTP"        //设备接入方式
  }
}
```


###  产品详情-公有产品  

URL : `/project/detail`

METHOD : GET

参数

|  参数名称 | 说明 |
| --- | --- |
| pid | 产品id（必须）|

返回值
```text
{
    "code": 0,　　//错误号，0表示请求成功，非0表示失败
    "msg": "succ"　 // 失败有具体错误说明
    "data": {
        "info": {
            "pid": 123,　　//产品id
            "proj_name": "产品名",　　//产品名
            "reg_code": "FDSJKGREG",　　//产品注册码
            "master_key": "GFSDGFDGER",　　//产品masterkey
            "industry": "行业",　　//产品属于哪个行业
            "category": "分类>分类",　　//产品所属分类
            "desc": "简介"  //产品简介
        },
        "tech_info": {
            "system": "Linux",   //操作系统
            "carrier": "移动",   //网络运营商
            "connection": "WIFI",   //联网方式
            "protocol": "HTTP",   //接入设备方式
        }
    }
}
```
### 设备列表-公有产品

URL : `/device/list`

METHON : GET

| 参数名称 | 说明 |
| --- | --- |
| pid | 产品id(必须) |
| page | 分页参数，默认为1（可选）|
| page_size | 分页大小，默认为10（可选）|

返回值
```text
{
   "code": 0,　　//错误号，0表示请求成功，非0表示失败
   "msg": "succ"　 // 失败有具体错误说明
   "data": {
           "thumb_severs": "http://upfiles.heclouds.com", //设备头像服务地址
           "device": [
               {
                   "did": 123,　　//设备id
                   "device_name": "设备名",   //设备名
                   "thumb": "http://xxxx",   //设备logo地址
                   "create_time" : "1483601023000"  //创建时间
               },{}...
           ]
           "page_info": {
               "page": 1,  //当前页码
               "page_size": 10,  //当前分页大小
               "total_count": 666   //总数
           }
       }
}
```
### 触发器列表-公有产品

URL : `/trigger/list`

METHOD : GET 

| 参数名称 | 说明 |
| --- | --- |
| pid | 产品id（必须） |
| page | 分页参数，默认为1(可选) |
| page_size | 分页大小，默认为10（可选） |

返回值
```text
{
    "code": 0,　　//错误号，0表示请求成功，非0表示失败
    "msg": "succ"　 // 失败有具体错误说明
    "data": {
            "trigger":[
                {
                    "create_time" : "1484295397000"  //触发器创建时间
                    "id": 1234,　　//触发器id
                    "title": "一碰就触发的触发器",　　//触发器名称
                    "ds_name" ： "数据流名称"，  //数据流名称
                    "device_name"[   //当设备为全部设备时，返回空数组'
                        //该触发器关联的设备，最多显示20个
                        {
                            "did": 1234,　//设备范围id
                            "device_name": "设备名称" 　//设备范围id　                       
                        },{}...
                    ]
                },{}...
            ]
            "page_info": {
                "page": 1,　　//当前页码
                "page_size": 10,　　//当前分页大小
                "total_count": 666 //总数　　//总数
            }
        }
}
```

### 触发器详情（事件列表）-公有产品

URL : `/trigger/event`

METHON : GET

| 参数名称 | 说明 |
| --- | --- |
| pid | 产品id(必须) |
| tid | 触发器id(必须) |
| page | 分页参数，默认为1（可选）|
| page_size | 分页大小,默认为10（可选）|

返回值

```text
{
     "code": 0,　　//错误号，0表示请求成功，非0表示失败
     "msg": "succ"　 // 失败有具体错误说明
     "data" : {
         "page_info": {
                     "page": 1,  //当前页码
                     "page_size": 10,  //当前页码大小
                     "total_count": 666 //总数
                 }
         "event":[
                     {
                         "did": "设备id",  //设备id
                         "device_name": "设备名称",  //设备名称
                         "at_time": "2016-12-12 12:12:12",  //触发时间
                         "value": "666", //触发值
                     },
                     {}...
                 ]
     }
}
```

### 设备详情-公有产品

URL : `/device/detail`

METHOD : GET

| 参数名称 | 说明 |
| --- | --- |
| pid | 产品id(必须) |
| did | 设备id(必须) |

返回值
```text
{
    "code": 0,　　//错误号，0表示请求成功，非0表示失败
    "msg": "succ"　 // 失败有具体错误说明
    "data": {
            "did": 123,   //设备id
            "device_name": "设备名",  //设备名
            "thumb": "http://xxxx", //设备logo地址
            "create_time": "2016-01-01", //创建时间
            "protocol": "HTTP",  //接入方式
            "point_count": 666, //数据点总数
            "point_count_yesterday": 22, //昨日数据点数量
            "location":{    //设备地址
                "lat": 17.609991828964787,
                "lon": 177.03402996826173
            },
            "tags":[ "天上的" , "飞的" ]    //设备标签
        }
}
```

### 设备关联应用-公有产品

URL : `/device/refapp` 

METHODM : GET

| 参数名称 | 说明 |
| --- | --- |
| did | 设备id(必须) |
| page | 分页参数，默认为1（可选）|
| page_size | 分页大小，默认为10（可选）|

返回值
```text
{
     "code": 0,　　//错误号，0表示请求成功，非0表示失败
     "msg": "succ"　 // 失败有具体错误说明
         "data": {
             "refapp": [
                 {
                     "id": 11, //应用id
                     "name": "应用名称",
                 },{...}...
             ],
             "page_info": {
                 "page": 1,   //当前页码
                 "page_size": 10,   //当前分也大小
                 "total_count": 666 //总数
             }
             
         }
}
```

### 应用详情-公有产品

URL : `/app/detail`

METHOD : GET

| 参数名称 | 说明 |
| --- | --- |
| app_id | 应用id(必须) |

返回值
```text
{
    "code": 0,　　//错误号，0表示请求成功，非0表示失败
    "msg": "succ"　 // 失败有具体错误说明
    "data": {
            "app_id": 1234,  //应用id
            "app_name": "应用名称",  //应用名称
            "description": "xxxx",   //应用介绍
            "logo_path": "",  //应用Logo地址
        }
}
```

### 设备数据流

URL : `/device/datastream`

METHON : GET

| 参数名称 | 说明 |
| --- | --- |
| pid | 产品id(必须) |
| did | 设备id(必须) |
| page | 分页参数，默认为1（可选） |
| page_size | 分页大小，默认为10 |

返回值
```text
{
    "code": 0,　　//错误号，0表示请求成功，非0表示失败
    "msg": "succ"　 // 失败有具体错误说明
    "data": {
            "datastream": [
                {
                    "name": "streamxxxx", //数据流id
                    "create_time" : "1484796343000"
                },{}....
            ],
            "page_info": {
                "page": 1,  //当前页码
                "page_size": 10,  //当前分页大小
                "total_count": 666   //总数
            }
        }
}
```

### 公有产品数据流

URL : `/datastream/list`

METHOD : GET 

| 参数名称 | 说明 |
| --- | --- |
| pid | 产品（必须） |
| page | 分页参数，默认为1（可选） |
| page_size | 分页大小，默认为10（可选） |

返回值
```text
{
    "code": 0,　　//错误号，0表示请求成功，非0表示失败
    "msg": "succ"　 // 失败有具体错误说明
    "data": {
            "datastream": [
                {
                    "name": "streamxxxx", //数据流id
                    "create_time" : "1484796343000"
                },{}....
            ],
            "page_info": {
                "page": 1,  //当前页码
                "page_size": 10,  //当前分页大小
                "total_count": 666   //总数
            }
        }    
}
```

### 应用列表-公有产品

URL : `/app/list`

METHOD : GET 

| 参数名称 | 说明 |
| --- | --- |
| pid | 产品id(必须) |
| page | 分页参数，默认为1（可选） |
| page_size | 分页大小，默认为20（可选） |
| app_type | 应用类型（可选），默认为独立应用，-1为独立应用，0为所有应用，1为模板应用 |

返回值
```text
{
    "code" : 0,　　//错误号，0表示请求成功，非0表示失败
    "msg" : "succ"　 // 失败有具体错误说明
    "data" : {
        app_list :[
        {
            "id" : "8829",  //应用id
            "name" : "dhasjkldjask" , //应用名称
            "create_time" : "1484705347000" , //创建时间
            "type": "1"   //1为模板应用，-1为独立应用
        }{……}
        ] ,
        page_info : {
            page : 1 ,   //当前页码
            page_size : 20 , //当前分页大小
            "total_count": "2"  //总数
        }
    }
}
```