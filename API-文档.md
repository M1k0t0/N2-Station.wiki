# N2 Station API
分为三个大类，`INFO`,`USER`,`AUTH`, 下方是对于接口的详细说明。

**请求API时，数据提交为x-www-form-urlencoded形式**

### INFO
> /api/info

* GET `/api/info/room` - 返回json格式的房间列表

```
{
    “流名称”:{
        “title”: “房间标题”,
        “desc”: “房间描述”,
        “image”: ”图片url”,
        “tag”: [
                {
                “id”: ”tag的id”,
                “type”: “tag的内容”,
                ”room_num“: “同样tag的房间数”
                },
                { ... }
                ],
        “status”: “几个状态 暂定open / close”,
        “user”: {
            “id”: “用户uuid”,
            ”name”: “用户名”
        }
    },
    “流名称”: { ... },
    “action”: “getRoomList”
}
```

POST `/api/info/room` - 单独返回该房间的信息
```
data: { “id”: “流名称” }
```
```
{
    “title”: “房间标题”,
    “desc”: “房间描述”,
    “image”: “图片url”,
    “tag”: [
            {
            “id”: ”tag的id”,
            “type”: “tag的内容”,
            ”room_num“: “同样tag的房间数”
            },
            { ... }
            ],
    “status”: “几个状态 暂定open / close”,
    “user”: {
        “id”: “用户uuid”,
        ”name”: “用户名”
    },
    “action”: “searchRoom”
}
不存在即返回 {}
```

GET `/api/info/tag` - 返回所有tag的信息
```
{
data: [
       {
       “id”: ”tag的id”,
       “type”: “tag的内容”,
       ”room_num“: “同样tag的房间数”
       },
       { ... }
       ],
    “action”: “getTagList”
}
```

POST `/api/info/tag` - 返回特定tag的信息
```
data: { “id”: “tag的id”, “type”: “tag的内容” }
```
```
{
    “id”: ”tag的id”,
    “type”: “tag的内容”,
    ”room_num“: “同样tag的房间数”,
    “creator”: “用户uuid”,                    // 仅在此处获取
    “action”: “searchTag”
}
不存在即返回 {}
```

GET `/api/info/user` - 获取用户列表
```
{
    “data”: [
             {
             “id”: “账号的uuid”,
             “name”: “用户名”,
             “email”: “邮箱”    //代替avatar
             },
             { ... }
             ],
    “action”: “getUserList”
}
```

POST `/api/info/user` - 搜索特定用户
```
data: { “id”: “账号的uuid”, “name”: “用户名” }
```
```
{
    “id”: “账号的uuid”,
    “name”: “用户名”,
    “email”: “邮箱”,
    “action”: “searchUser”
}
```

### USER
> /api/user/

> 此部分API都需要通过 Cookie 验证Token，如果失败返回HTTP403
> Cookie格式为 Authorization: <token>

GET `/api/user/rooms` - 返回json格式的用户已创建的房间列表
```
{
    “title”: “房间标题”,
    “desc”: “房间描述”,
    “tag”: [
            {
            “id”: ”tag的id”,
            “type”: “tag的内容”,
            ”room_num“: “同样tag的房间数”
            },
            { ... }
            ],
    “status”: “几个状态 暂定open / close”,
    “action”: “getRoomList”
}
```

POST `/api/user/createTag` - 创建Tag
```
data: { type: “tag的内容” }
```
```
{
    “action”: “createTag”,
    “status”: “暂定 0成功 -1已存在 -2未知错误 -10参数不全”
}
```

POST `/api/user/createRoom` - 创建房间
```
data: {
    “id”: “流名称”,
    “title”: “房间标题”,
    “desc”: “房间描述”,
    “image”: “图片url”,
    “tag”: [tag的id数组]
}
```
```
{
    “action”: “createRoom”,
    “status”: “暂定 0成功 -1已存在 -2已到达创建数量上限 -3未知错误 -10参数不全”
}
```

POST `/api/user/deleteRoom` - 删除房间
```
data: { “id”: “流名称” }
```
```
{
    “action”: “deleteRoom”,
    “status”: “暂定 0成功 -1房间不存在 -2未知错误 -10参数不全”
}
```

POST `/api/user/openRoom` - 房间开始直播
```
data: { “id”: “流名称” }
```
```
{
    “action”: “openRoom”,
    “status”: “暂定 0成功 -1房间不存在 -2已到达开启数量上限 -3未知错误 -10参数不全”
}
```

POST `/api/user/closeRoom` - 房间停止直播
```
data: { “id”: “流名称” }
```
```
{
    “action”: “closeRoom”,
    “status”: “暂定 0成功 -1房间不存在 -2未知错误 -10参数不全”
}
```

POST `/api/user/editRoom` - 修改房间信息
```
data: { 要修改的项: “要修改的值” }
```
```
{
    “action”: “editRoom”,
    “status”: “暂定0成功 -1存在错误”,
    “data”: [ { “action”: “操作”, status: “原操作的返回” }, { ... } ]
}
```

### AUTH
> /api/auth/

> 密码复杂度要求？
> 暂定8位以上 有字母+数字
> 尽量前端验证

POST `/api/auth/register` - 注册用户
```
data:{
    "email": "邮箱",
    "user": "账户名",
    "pass": "密码（原文）"
}
```
```
{
    "action": "register",
    "status": "暂定0成功 -1邮箱已存在 -2用户名已存在 -3密码强度不足 -4未知错误 -10参数不全",
    "token": "",
    "id": ""
}
```

POST `/api/auth/getToken` - 获取Token（登录）
> 将会自动把 token 写进 cookie
```
data:{
    "email": "邮箱",    // 三
    "user": "账户名",   // 选
    "id": "uuid"       // 一
    “key”: “明文(密码)”
}
```
```
{
    “action”: ”getToken”,
    “status”: “暂定0成功 -1账号或密码错误 -2未知错误 -10参数不全”
    “token”: “”
}
```

GET /api/auth/destroyToken - 使Token失效（登出）
```
在Cookie提供有效token
```
```
{
    “action”: ”destroyToken”,
    “status”: “暂定0成功 -1存在错误 -10参数不全”
}
```

POST `/api/auth/changePassword` - 更改密码
```
在Cookie提供有效token

data: {
    “oldPass”: “明文(密码)”,
    “newPass”: “明文(原文)”
}
```
```
{
    “action”: “changePassword”,
    “status”: “暂定0成功 -1旧密码错误 -2未知错误 -10参数不全”
}
```

`Reset太麻烦 先设计成人工`