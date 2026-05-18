# 公众号智能管理系统 API 接口文档

## 1. 基础信息

| 项 | 值 |
| --- | --- |
| 服务端口 | `8102` |
| 基础路径 | `/api` |
| 接口文档 | Knife4j/OpenAPI |
| 认证方式 | Session Cookie |
| 通用响应 | `BaseResponse<T>` |

通用 JSON 响应：

```json
{
  "code": 0,
  "data": {},
  "message": "ok"
}
```

错误码：

| code | message |
| --- | --- |
| `0` | ok |
| `40000` | 请求参数错误 |
| `40100` | 未登录 |
| `40101` | 无权限 |
| `40300` | 禁止访问 |
| `40400` | 请求数据不存在 |
| `50000` | 系统内部异常 |
| `50001` | 操作失败 |

分页请求公共参数：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `current` | long | `1` | 当前页 |
| `pageSize` | long | `10` | 每页数量，最大 20 |
| `sortField` | string | - | 排序字段 |
| `sortOrder` | string | `ascend` | 排序方向 |
| `sorterList` | array | - | 多字段排序，元素为 `{ field, asc }` |

## 2. 用户接口 `/user`

### 2.1 用户注册

`POST /api/user/register`

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `userAccount` | string | 是 | 账号，4-16 位 |
| `userPassword` | string | 是 | 密码，8-128 位 |
| `checkPassword` | string | 是 | 确认密码，8-128 位 |

返回：`BaseResponse<Long>`，用户 id。

### 2.2 用户登录

`POST /api/user/login`

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `userAccount` | string | 是 | 账号，4-16 位 |
| `userPassword` | string | 是 | 密码，8-128 位 |

返回：`BaseResponse<LoginUserVO>`，并写入 Session。

### 2.3 用户退出登录

`POST /api/user/logout`

返回：`BaseResponse<Boolean>`。

### 2.4 获取当前登录用户

`GET /api/user/get/login`

返回：`BaseResponse<LoginUserVO>`。

### 2.5 管理员新增用户

`POST /api/user/add`

权限：管理员。

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `userName` | string | 否 | 用户昵称 |
| `userAccount` | string | 否 | 账号 |
| `userAvatar` | string | 否 | 头像 |
| `userRole` | string | 否 | `user`、`admin` |

返回：`BaseResponse<Long>`。

### 2.6 管理员删除用户

`POST /api/user/delete`

权限：管理员。

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | long | 是 | 用户 id |

返回：`BaseResponse<Boolean>`。

### 2.7 管理员更新用户

`POST /api/user/update`

权限：管理员。

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | long | 是 | 用户 id |
| `userName` | string | 否 | 用户昵称 |
| `userAvatar` | string | 否 | 头像 |
| `userProfile` | string | 否 | 简介 |
| `userRole` | string | 否 | `user`、`admin`、`ban` |

返回：`BaseResponse<Boolean>`。

### 2.8 管理员按 id 获取用户

`GET /api/user/get?id={id}`

权限：管理员。

返回：`BaseResponse<User>`。

### 2.9 按 id 获取用户脱敏信息

`GET /api/user/get/vo?id={id}`

返回：`BaseResponse<UserVO>`。

### 2.10 管理员分页获取用户

`POST /api/user/list/page`

权限：管理员。

请求体：`UserQueryRequest`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | long | 用户 id |
| `unionId` | string | 微信开放平台 id |
| `mpOpenId` | string | 公众号 openId |
| `userName` | string | 用户昵称，模糊查询 |
| `userProfile` | string | 简介，模糊查询 |
| `userRole` | string | 用户角色 |
| `current/pageSize/sortField/sortOrder/sorterList` | - | 分页排序参数 |

返回：`BaseResponse<Page<User>>`。

### 2.11 分页获取用户脱敏列表

`POST /api/user/list/page/vo`

请求体同 `UserQueryRequest`。

返回：`BaseResponse<Page<UserVO>>`。

### 2.12 更新个人信息

`POST /api/user/update/my`

请求体：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `userName` | string | 用户昵称 |
| `userAvatar` | string | 头像 |
| `userProfile` | string | 简介 |

返回：`BaseResponse<Boolean>`。

## 3. 公众号账号接口 `/wx/account`

### 3.1 获取随机 token

`GET /api/wx/account/token`

返回：`BaseResponse<String>`，32 位 md5 token。

### 3.2 分页查询公众号

`GET /api/wx/account/page`

Query 参数：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `appId` | string | 公众号 appId |
| `name` | string | 公众号名称，模糊查询 |
| `verified` | boolean | 认证状态 |
| `secret` | string | appSecret，模糊查询 |
| `token` | string | token |
| `aesKey` | string | aesKey，模糊查询 |
| `current/pageSize/sortField/sortOrder` | - | 分页排序参数 |

返回：`BaseResponse<Page<WxAccountVO>>`。

### 3.3 查询公众号详情

`GET /api/wx/account/get/vo?id={id}`

返回：`BaseResponse<WxAccountVO>`。

### 3.4 新增公众号

`POST /api/wx/account/add`

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `appId` | string | 是 | 公众号 appId |
| `name` | string | 是 | 公众号名称 |
| `secret` | string | 是 | appSecret |
| `token` | string | 是 | 服务器配置 token |
| `aesKey` | string | 是 | 消息加解密 aesKey |

返回：`BaseResponse<Long>`。

业务规则：

1. `appId` 不能重复。
2. 保存成功后广播同步到 WxJava 运行时配置。

### 3.5 更新公众号

`POST /api/wx/account/update`

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | long | 是 | 公众号记录 id |
| `appId` | string | 否 | 新 appId；为空则沿用旧 appId |
| `name` | string | 否 | 公众号名称 |
| `secret` | string | 否 | appSecret |
| `token` | string | 否 | token |
| `aesKey` | string | 否 | aesKey |

返回：`BaseResponse<Boolean>`。

### 3.6 删除公众号

`POST /api/wx/account/delete`

请求体：

```json
["wx_app_id_1", "wx_app_id_2"]
```

返回：`BaseResponse<Boolean>`。

## 4. 自动回复接口 `/wx/reply`

### 4.1 获取回复规则类型

`GET /api/wx/reply/get/reply/type`

返回枚举：

| value | label |
| --- | --- |
| `0` | 关键字回复 |
| `1` | 收到消息回复 |
| `2` | 被关注回复 |
| `3` | 菜单栏点击事件回复 |

### 4.2 获取关键字匹配类型

`GET /api/wx/reply/get/match/type`

返回枚举：

| value | label |
| --- | --- |
| `0` | 全匹配 |
| `1` | 半匹配 |

### 4.3 获取回复内容类型

`GET /api/wx/reply/get/content/type`

返回枚举：

| value | label |
| --- | --- |
| `0` | 文字 |
| `1` | 图片 |
| `2` | 音频 |
| `3` | 视频 |

### 4.4 分页查询回复规则

`GET /api/wx/reply/page`

Query 参数：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `appId` | string | 公众号 appId |
| `ruleName` | string | 规则名称，模糊查询 |
| `matchValue` | string | 关键字，模糊查询 |
| `eventKey` | string | 菜单点击事件 key，模糊查询 |
| `replyContent` | string | 回复内容，模糊查询 |
| `ruleDescription` | string | 规则描述，模糊查询 |
| `replyType` | integer | 规则类型 |
| `current/pageSize/sortField/sortOrder` | - | 分页排序参数 |

返回：`BaseResponse<Page<WxReplyRuleVO>>`。

### 4.5 查询回复规则详情

`GET /api/wx/reply/get/vo?id={id}`

返回：`BaseResponse<WxReplyRuleVO>`。

### 4.6 新增回复规则

`POST /api/wx/reply/add`

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `appId` | string | 是 | 公众号 appId |
| `ruleName` | string | 是 | 规则名称 |
| `matchValue` | array | 关键字规则必填 | 匹配配置列表 |
| `eventKey` | string | 菜单事件规则必填 | 菜单栏点击事件 key |
| `replyContent` | object | 是 | 回复内容配置 |
| `ruleDescription` | string | 否 | 规则描述 |
| `replyType` | integer | 是 | 规则类型 |

`matchValue` 元素：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `matchType` | integer | `1` | `0` 全匹配，`1` 半匹配 |
| `matchKeyWords` | string | - | 关键字 |

`replyContent`：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `contentType` | integer | `0` | 回复内容类型 |
| `articleId` | string | - | 图文消息 id，当前主要为预留字段 |
| `mediaId` | string | - | 素材 id |
| `textContent` | string | - | 文本内容 |

返回：`BaseResponse<Long>`。

业务规则：

1. 关键字回复必须传 `matchValue`。
2. 菜单事件回复必须传 `eventKey`。
3. 同一公众号下 `eventKey` 不能重复。
4. `matchValue` 和 `replyContent` 入库时序列化为 JSON 字符串。

### 4.7 更新回复规则

`POST /api/wx/reply/update`

请求体同新增，额外必填：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | long | 是 | 规则 id |

返回：`BaseResponse<Boolean>`。

业务规则：如修改 `eventKey`，需保证同公众号内唯一。

### 4.8 删除回复规则

`POST /api/wx/reply/delete`

请求体：

```json
[1, 2, 3]
```

返回：`BaseResponse<Boolean>`。

## 5. 素材接口 `/wx/material`

### 5.1 获取素材类型

`GET /api/wx/material/get/type`

返回枚举：

| value | label |
| --- | --- |
| `image` | 图片 |
| `voice` | 音频 |
| `video` | 视频 |

### 5.2 上传素材

`POST /api/wx/material/{appId}/upload`

请求类型：`multipart/form-data`

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `appId` | path | 是 | 公众号 appId |
| `file` | file | 是 | 素材文件 |
| `materialType` | string | 是 | `image`、`voice`、`video` |

返回：`BaseResponse<Boolean>`。

文件限制：

| 类型 | 后缀 | 大小 |
| --- | --- | --- |
| `image` | `bmp`、`png`、`jpeg`、`jpg`、`gif` | <= 10MB |
| `voice` | `mp3`、`wma`、`wav`、`amr` | <= 2MB |
| `video` | `mp4` | <= 10MB |

### 5.3 删除素材

`POST /api/wx/material/{appId}/delete`

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `materialId` | string | 是 | 微信素材 mediaId |

返回：`BaseResponse<Boolean>`。

### 5.4 查询素材列表

`GET /api/wx/material/{appId}/list`

Query 参数：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `materialType` | string | 是 | `image`、`voice`、`video` |
| `current` | long | 否 | 当前页，默认 1 |
| `pageSize` | long | 否 | 每页数量，默认 10 |

返回：`BaseResponse<WxMpMaterialFileBatchGetResult>`。

### 5.5 查询视频详情

`GET /api/wx/material/{appId}/video/info?materialId={materialId}`

返回：`BaseResponse<WxMpMaterialVideoInfoResult>`。

### 5.6 下载图片或音频

`GET /api/wx/material/{appId}/img_voice/download?materialId={materialId}&fileName={fileName}`

返回：文件流 `application/octet-stream`。

## 6. 菜单接口 `/wx/menu`

### 6.1 获取菜单类型

`GET /api/wx/menu/get/type`

返回枚举：

| value | label |
| --- | --- |
| `view` | 网页类型 |
| `click` | 点击类型 |
| `miniprogram` | 小程序 |

### 6.2 获取公众号菜单

`GET /api/wx/menu/get/{appId}`

返回：`BaseResponse<WxMpMenu>`。

### 6.3 创建或更新菜单

`POST /api/wx/menu/update/{appId}`

请求体：`WxMenuButton[]`，字段遵循 WxJava/微信菜单结构。

常用字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `name` | string | 菜单名称 |
| `type` | string | `view`、`click`、`miniprogram` |
| `url` | string | 网页链接 |
| `key` | string | 点击事件 key |
| `appId` | string | 小程序 appId |
| `pagePath` | string | 小程序页面路径 |
| `subButtons` | array | 子菜单 |

返回：`BaseResponse<Boolean>`。

### 6.4 删除公众号菜单

`POST /api/wx/menu/delete/{appId}`

返回：`BaseResponse<Boolean>`。

## 7. 微信消息回调接口 `/wx/msg/{appId}`

该接口供微信服务器调用，不使用 `BaseResponse`。

### 7.1 微信服务器认证

`GET /api/wx/msg/{appId}`

Query 参数：

| 字段 | 类型 | 必填 |
| --- | --- | --- |
| `signature` | string | 是 |
| `timestamp` | string | 是 |
| `nonce` | string | 是 |
| `echostr` | string | 是 |

返回：校验成功返回 `echostr`，失败返回 `非法请求`。

### 7.2 微信消息推送

`POST /api/wx/msg/{appId}`

Query 参数：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `signature` | string | 是 | 微信签名 |
| `timestamp` | string | 是 | 时间戳 |
| `nonce` | string | 是 | 随机串 |
| `openid` | string | 是 | 用户 openid |
| `encrypt_type` | string | 否 | 为 `aes` 时表示加密消息 |
| `msg_signature` | string | 否 | 加密消息签名 |

请求体：微信 XML 消息体。

返回：微信 XML 回复，或空字符串。

当前路由：

| 微信消息 | 处理器 | 行为 |
| --- | --- | --- |
| 文本消息 | `MessageHandler` | 关键字回复、默认回复、AI 回复 |
| 关注事件 | `SubscribeHandler` | 被关注回复 |

## 8. 主要 VO 结构

### LoginUserVO

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | long | 用户 id |
| `userName` | string | 昵称 |
| `userAvatar` | string | 头像 |
| `userProfile` | string | 简介 |
| `userRole` | string | 角色 |
| `createTime` | timestamp | 创建时间 |
| `updateTime` | timestamp | 更新时间 |

### UserVO

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | long | 用户 id |
| `userName` | string | 昵称 |
| `userAvatar` | string | 头像 |
| `userProfile` | string | 简介 |
| `userRole` | string | 角色 |
| `createTime` | timestamp | 创建时间 |

### WxAccountVO

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | long | 主键 |
| `appId` | string | 公众号 appId |
| `name` | string | 公众号名称 |
| `verified` | boolean | 认证状态 |
| `secret` | string | appSecret |
| `token` | string | token |
| `aesKey` | string | aesKey |
| `userId` | long | 创建用户 id |
| `user` | UserVO | 创建人信息 |
| `createTime` | timestamp | 创建时间 |
| `updateTime` | timestamp | 更新时间 |

### WxReplyRuleVO

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | long | 主键 |
| `appId` | string | 公众号 appId |
| `ruleName` | string | 规则名称 |
| `matchValue` | WxReplyMatchValueDTO[] | 匹配配置 |
| `replyContent` | WxReplyContentDTO | 回复内容 |
| `ruleDescription` | string | 规则描述 |
| `replyType` | integer | 回复规则类型 |
| `userId` | long | 创建用户 id |
| `user` | UserVO | 创建人信息 |
| `createTime` | timestamp | 创建时间 |
| `updateTime` | timestamp | 更新时间 |
