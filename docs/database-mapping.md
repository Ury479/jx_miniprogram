# 公众号智能管理系统数据库映射文档

## 1. 数据库概览

| 项 | 值 |
| --- | --- |
| 数据库 | `wx_mp_manage` |
| 数据库类型 | MySQL |
| ORM | MyBatis-Plus |
| 建表脚本 | `ai-gzh-backend/sql/create_table.sql` |
| 实体包 | `com.yuyuan.wxmp.model.entity` |
| Mapper XML | `ai-gzh-backend/src/main/resources/mapper` |
| 逻辑删除字段 | `isDelete`，`0` 未删除，`1` 已删除 |

核心表：

| 表名 | 说明 |
| --- | --- |
| `user` | 系统用户 |
| `wx_account` | 微信公众号账号配置 |
| `wx_reply_rule` | 微信公众号自动回复规则 |
| `ai_reply_record` | AI 回复记录 |

## 2. 表关系

```mermaid
erDiagram
    user ||--o{ wx_account : creates
    user ||--o{ wx_reply_rule : creates
    wx_account ||--o{ wx_reply_rule : "appId"
    wx_account ||--o{ ai_reply_record : "appId"
```

说明：

1. `wx_account.userId` 关联 `user.id`，表示公众号配置创建人。
2. `wx_reply_rule.userId` 关联 `user.id`，表示回复规则创建人。
3. `wx_reply_rule.appId` 通过业务字段关联 `wx_account.appId`。
4. `ai_reply_record.appId` 通过业务字段关联 `wx_account.appId`。
5. SQL 中未声明外键，关联由业务代码维护。

## 3. `user` 用户表

表说明：保存系统登录用户、角色与个人资料。

实体：`com.yuyuan.wxmp.model.entity.User`

| 数据库字段 | 类型 | 约束/默认值 | Java 字段 | Java 类型 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `id` | bigint | PK, auto_increment | `id` | Long | 用户 id |
| `userAccount` | varchar(256) | not null | `userAccount` | String | 账号 |
| `userPassword` | varchar(512) | not null | `userPassword` | String | 加密密码 |
| `unionId` | varchar(256) | null | `unionId` | String | 微信开放平台 id |
| `mpOpenId` | varchar(256) | null | `mpOpenId` | String | 公众号 openId |
| `userName` | varchar(256) | null | `userName` | String | 用户昵称 |
| `userAvatar` | varchar(1024) | null | `userAvatar` | String | 用户头像 |
| `userProfile` | varchar(512) | null | `userProfile` | String | 用户简介 |
| `userRole` | varchar(256) | default `user` | `userRole` | String | 用户角色：`user`、`admin`、`ban` |
| `createTime` | datetime | default CURRENT_TIMESTAMP | `createTime` | Date | 创建时间 |
| `updateTime` | datetime | default CURRENT_TIMESTAMP on update | `updateTime` | Date | 更新时间 |
| `isDelete` | tinyint | default `0` | `isDelete` | Integer | 是否删除 |

索引：

| 索引 | 字段 |
| --- | --- |
| `idx_unionId` | `unionId` |

相关 DTO/VO：

| 类型 | 说明 |
| --- | --- |
| `UserRegisterRequest` | 注册请求，包含账号、密码、确认密码 |
| `UserLoginRequest` | 登录请求 |
| `UserAddRequest` | 管理员新增用户 |
| `UserUpdateRequest` | 管理员更新用户 |
| `UserUpdateMyRequest` | 用户更新个人信息 |
| `UserQueryRequest` | 用户查询条件 |
| `LoginUserVO` | 当前登录用户脱敏信息 |
| `UserVO` | 用户脱敏信息 |

## 4. `wx_account` 微信公众号账号表

表说明：保存公众号接入配置，系统启动和账号变更时同步到 WxJava 运行时配置。

实体：`com.yuyuan.wxmp.model.entity.WxAccount`

| 数据库字段 | 类型 | 约束/默认值 | Java 字段 | Java 类型 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `id` | bigint | PK, auto_increment | `id` | Long | 主键 |
| `appId` | char(20) | not null | `appId` | String | 公众号 appId |
| `name` | varchar(50) | not null | `name` | String | 公众号名称 |
| `verified` | bit | default false | `verified` | Boolean | 微信服务器认证状态 |
| `secret` | char(32) | not null | `secret` | String | appSecret |
| `token` | varchar(32) | null | `token` | String | 微信服务器配置 token |
| `aesKey` | varchar(43) | null | `aesKey` | String | 消息加解密密钥 |
| `userId` | bigint | not null | `userId` | Long | 创建用户 id |
| `createTime` | datetime | default CURRENT_TIMESTAMP | `createTime` | Date | 创建时间 |
| `updateTime` | datetime | default CURRENT_TIMESTAMP on update | `updateTime` | Date | 更新时间 |
| `isDelete` | tinyint | default `0` | `isDelete` | Integer | 是否删除 |

索引：

| 索引 | 字段 |
| --- | --- |
| `idx_appId` | `appId` |
| `idx_userId` | `userId` |

业务映射：

| 字段 | 使用位置 | 说明 |
| --- | --- | --- |
| `appId` | `SwitchAppIdAop`、`WxMpPortalController`、素材/菜单接口 | 作为公众号运行时配置切换 key |
| `secret/token/aesKey` | `WxAccount.toWxMpConfigStorage()` | 转换为 WxJava 配置 |
| `verified` | `WxMpPortalController#wxServiceAuth` | 微信服务器认证成功后置为 true |
| `userId` | `WxAccountServiceImpl#getPage` | 查询创建人信息 |

相关 DTO/VO：

| 类型 | 说明 |
| --- | --- |
| `WxAccountAddDTO` | 新增公众号 |
| `WxAccountUpdateDTO` | 更新公众号 |
| `WxAccountPageQueryDTO` | 分页查询公众号 |
| `WxAccountVO` | 公众号详情/列表展示 |

## 5. `wx_reply_rule` 微信公众号回复规则表

表说明：保存关键字回复、默认回复、被关注回复、菜单点击事件回复配置。

实体：`com.yuyuan.wxmp.model.entity.WxReplyRule`

| 数据库字段 | 类型 | 约束/默认值 | Java 字段 | Java 类型 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `id` | bigint | PK, auto_increment | `id` | Long | 主键 |
| `appId` | char(20) | not null | `appId` | String | 公众号 appId |
| `ruleName` | varchar(50) | not null | `ruleName` | String | 规则名称 |
| `matchValue` | text | null | `matchValue` | String | 匹配值 JSON |
| `eventKey` | varchar(50) | null | `eventKey` | String | 菜单点击事件 key |
| `replyContent` | text | not null | `replyContent` | String | 回复内容 JSON |
| `ruleDescription` | varchar(1024) | null | `ruleDescription` | String | 规则描述 |
| `replyType` | tinyint | not null | `replyType` | Integer | 回复规则类型 |
| `userId` | bigint | not null | `userId` | Long | 创建用户 id |
| `createTime` | datetime | default CURRENT_TIMESTAMP | `createTime` | Date | 创建时间 |
| `updateTime` | datetime | default CURRENT_TIMESTAMP on update | `updateTime` | Date | 更新时间 |
| `isDelete` | tinyint | default `0` | `isDelete` | Integer | 是否删除 |

索引：

| 索引 | 字段 |
| --- | --- |
| `idx_appId` | `appId` |
| `idx_userId` | `userId` |

`replyType` 枚举：

| 值 | 枚举 | 说明 |
| --- | --- | --- |
| `0` | `KEYWORDS` | 关键字回复 |
| `1` | `DEFAULT` | 收到消息回复 |
| `2` | `SUBSCRIBE` | 被关注回复 |
| `3` | `EVENT` | 菜单栏点击事件回复 |

`matchValue` JSON 结构：

```json
[
  {
    "matchType": 1,
    "matchKeyWords": "关键词"
  }
]
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `matchType` | integer | `0` 全匹配，`1` 半匹配 |
| `matchKeyWords` | string | 关键字 |

`replyContent` JSON 结构：

```json
{
  "contentType": 0,
  "articleId": null,
  "mediaId": null,
  "textContent": "回复内容"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `contentType` | integer | `0` 文字，`1` 图片，`2` 音频，`3` 视频 |
| `articleId` | string | 图文消息 id，当前主要为预留字段 |
| `mediaId` | string | 图片/音频/视频素材 mediaId |
| `textContent` | string | 文本回复内容 |

业务映射：

| 方法 | 使用字段 | 说明 |
| --- | --- | --- |
| `WxReplyRuleAddRequest#toWxReplyRule` | `matchValue`、`replyContent` | DTO 转实体时序列化 JSON |
| `WxReplyRuleUpdateRequest#toWxReplyRule` | `matchValue`、`replyContent` | 更新时序列化非空 JSON 字段 |
| `WxReplyRuleVO#obj2VO` | `matchValue`、`replyContent` | 查询展示时反序列化 JSON |
| `WxReplyRuleServiceImpl#receiveMessageReply` | `appId`、`replyType`、`matchValue`、`replyContent` | 文本消息回复匹配 |
| `WxReplyRuleServiceImpl#replySubscribe` | `appId`、`replyType`、`replyContent` | 关注回复匹配 |

相关 DTO/VO：

| 类型 | 说明 |
| --- | --- |
| `WxReplyRuleAddRequest` | 新增回复规则 |
| `WxReplyRuleUpdateRequest` | 更新回复规则 |
| `WxReplyRulePageQueryRequest` | 分页查询回复规则 |
| `WxReplyMatchValueDTO` | 关键字匹配配置 |
| `WxReplyContentDTO` | 回复内容配置 |
| `WxReplyRuleVO` | 回复规则展示对象 |

## 6. `ai_reply_record` AI 回复记录表

表说明：记录用户消息和 DeepSeek AI 回复内容，用于超时后的二次发送取回结果，也用于追踪 AI 回复状态。

实体：`com.yuyuan.wxmp.model.entity.AiReplyRecord`

| 数据库字段 | 类型 | 约束/默认值 | Java 字段 | Java 类型 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `id` | bigint | PK, auto_increment | `id` | Long | 主键 |
| `appId` | char(20) | not null | `appId` | String | 接收到消息的公众号 appId |
| `fromUser` | varchar(50) | not null | `fromUser` | String | 发送用户 openId |
| `message` | varchar(2048) | not null | `message` | String | 用户发送消息 |
| `replyMessage` | varchar(2048) | null | `replyMessage` | String | AI 回复消息 |
| `replyStatus` | tinyint | default `0` | `replyStatus` | Integer | 回复状态 |
| `createTime` | datetime | default CURRENT_TIMESTAMP | `createTime` | Date | 创建时间 |
| `updateTime` | datetime | default CURRENT_TIMESTAMP on update | `updateTime` | Date | 更新时间 |

索引：

| 索引 | 字段 |
| --- | --- |
| `idx_appId` | `appId` |
| `idx_fromUser` | `fromUser` |

`replyStatus` 枚举：

| 值 | 枚举 | 说明 |
| --- | --- | --- |
| `0` | `NOT_REPLY` | 未回复 |
| `1` | `REPLIED` | 已回复 |

业务映射：

| 方法 | 说明 |
| --- | --- |
| `MessageHandler#handle` | 未命中配置回复时创建 AI 回复记录，或查询未回复记录 |
| `AiReplyRecordServiceImpl#aiReply` | 异步调用 DeepSeek，写入 `replyMessage`，成功同步回复时标记为已回复 |

## 7. 枚举映射

### 用户角色 `UserRoleEnum`

| text | value |
| --- | --- |
| 用户 | `user` |
| 管理员 | `admin` |
| 被封号 | `ban` |

### 素材类型 `WxMaterialTypeEnum`

| label | value |
| --- | --- |
| 图片 | `image` |
| 音频 | `voice` |
| 视频 | `video` |

### 菜单类型 `WxMenuButtonTypeEnum`

| label | value |
| --- | --- |
| 网页类型 | `view` |
| 点击类型 | `click` |
| 小程序 | `miniprogram` |

### 回复内容类型 `WxReplyContentTypeEnum`

| label | value |
| --- | --- |
| 文字 | `0` |
| 图片 | `1` |
| 音频 | `2` |
| 视频 | `3` |

### 关键字匹配类型 `WxReplyMatchTypeEnum`

| label | value |
| --- | --- |
| 全匹配 | `0` |
| 半匹配 | `1` |

### 回复规则类型 `WxReplyRuleTypeEnum`

| label | value |
| --- | --- |
| 关键字回复 | `0` |
| 收到消息回复 | `1` |
| 被关注回复 | `2` |
| 菜单栏点击事件回复 | `3` |

### AI 回复状态 `WxAiReplyStatusEnum`

| label | value |
| --- | --- |
| 未回复 | `0` |
| 已回复 | `1` |

## 8. Mapper 映射文件

| Mapper XML | namespace | 实体 |
| --- | --- | --- |
| `UserMapper.xml` | `com.yuyuan.wxmp.mapper.UserMapper` | `User` |
| `WxAccountMapper.xml` | `com.yuyuan.wxmp.mapper.WxAccountMapper` | `WxAccount` |
| `WxReplyRuleMapper.xml` | `com.yuyuan.wxmp.mapper.WxReplyRuleMapper` | `WxReplyRule` |
| `AiReplyRecordMapper.xml` | `com.yuyuan.wxmp.mapper.AiReplyRecordMapper` | `AiReplyRecord` |

当前 XML 主要定义 `BaseResultMap` 和 `Base_Column_List`，复杂查询由 MyBatis-Plus `QueryWrapper` 在 Service 中动态构造。

## 9. 注意事项

1. `user.id`、`wx_account.id`、`wx_reply_rule.id` 的 SQL 是 `auto_increment`，实体上部分使用 `IdType.ASSIGN_ID`；若线上依赖数据库自增，建议统一实体 id 策略。
2. `wx_reply_rule.matchValue` 与 `replyContent` 在 SQL 中是 `text`，Mapper XML 中标注为 `VARCHAR`；实际 MyBatis 通常可处理，但建议统一为 `LONGVARCHAR` 或移除手写 jdbcType。
3. `wx_account.secret`、`token`、`aesKey` 会在 VO 中返回给前端，若生产环境对密钥敏感，建议增加脱敏策略。
4. `ai_reply_record` 未配置逻辑删除字段，历史 AI 记录会持续保留。
