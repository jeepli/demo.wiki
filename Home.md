# 直播间设计

## 索引
* [Domain Object](#1)
	- [主播 (anchor)](#1.1)
	- [工会 (guild)](#1.2)
	- [直播间 (room)](#1.3)
	- [直播信息 (live)](#1.4)
	- [房间成员 (member)](#1.5)
	- [打赏用户 (rewarder)](#1.6)
	- [直播信息概要 (live-summary)](#1.7)
* [Rest API](#2)
	- [主播工会相关](#2.1)
		- [提交主播认证](#2.1.1)
		- [获取认证信息](#2.1.2)
		- [根据工会长用户ID查询工会资料](#2.1.3)
		- [芝麻认证](#2.1.4)
	- [房间静态信息管理](#2.2)

<h2 id="1"> Domain Object </h2>

<h3 id="1.1"> 主播 (anchor) </h3>


```
{
  "id": "anchor id", // 同用户ID
  "guildId": "guild id",
  "name": "real name",
  "credentials": {
    "id": "110101200801011111",
    "type": "idCard"
  },
  "status":"default|pending|verified|rejected",
  "type": "anchor"
}
```

<h3 id="1.2"> 工会（guild） </h3>

```
{
  "id": "guild Id",
  "name": "guild name",
  "ownerId": "owner user id",		// 工会长用户ID
  "ownerName": "owner name",		// 工会长昵称
  "type": "guild"
}
```

<h3 id="1.3"> 直播间 (room) </h3>

```
{
  "id": "room id",
  "anchorId": "123456",
  "tittle": "room tittle",
  "cover": {
    "media": {
      "url": "http://cloud.growth.dev.p1staff.com/v1/images/eyJpZCI6IkNRVVFTQ01NR1pYNlZCVVo1NVFUTUgyMkNTQURXRSIsInciOjYwMCwiaCI6NjAwLCJkIjowLCJtdCI6ImltYWdlL2pwZWciLCJkaCI6MTMxMDAxODk5MjgwMjg1NDYwMDV9",
      "mediaType": "image/jpeg",
      "size": [
        600,
        600
      ],
      "duration": 0,
      "parameters": [],
      "attachments": []
    },
    "status": "pending|default|rejected"
  },
  "state": "onlive|pause|stop",
  "liveOrder": , 10 // 非在播状态liveOrder为0
  "type": "room"
}
```

<h3 id="1.4"> 直播信息（live）</h3>

与房间信息的区别是房间描述的是静态数据，直播反应的是直播实时数据

```
{
  "roomId": “1234”, // 房间
  "order": 10,		 // 第几次直播
  "streamUrl": "https://tancdn.com/123456",
  "receivedlikes": 8765,
  "memberCount": 100,
  "startTime": "2019-04-13 22:22:00.0000",
  "endTime": "2019-04-13 23:38:12.0000",
  "snapshot": {
    "url": "http://cloud.growth.dev.p1staff.com/v1/images/eyJpZCI6IkNRVVFTQ01NR1pYNlZCVVo1NVFUTUgyMkNTQURXRSIsInciOjYwMCwiaCI6NjAwLCJkIjowLCJtdCI6ImltYWdlL2pwZWciLCJkaCI6MTMxMDAxODk5MjgwMjg1NDYwMDV9",
    "mediaType": "image/jpeg",
    "size": [
      600,
      600
    ],
    "duration": 0,
    "parameters": [],
    "attachments": []
  },
  "type":"live"
}

```

<h3 id="1.5"> 房间成员（member）</h3>


```
{
  "id": "123456", 		// 即用户id
  "role":"anchor|admin|audience",	// anchor 主播；admin 管理员；audience 普通观众
  "type":"member"
}
```

<h3 id="1.6"> 打赏用户 (rewarder) </h3>

```
{
  "id": "123456",				// 即用户id
  "rewardAmount": 8888,		// 打赏金额
  "type": "rewarder"
}
```

<h3 id="1.6"> 直播信息概要 （live-summary）</h3>

```
{
  "roomId": "1234",
  "liveOrder": 10,
  "startTime": "2019-04-13 22:22:00.0000",
  "endTime": "2019-04-13 23:38:12.0000",
  "duration": 4572,	// endTime-startTime
  "receivedLikes": 6666,
  "rewardAmount": 8888,
  "rewarderCount": 10,
  "newFollowCount": 100,
  "type": "liveSummary"
}
```

<h2 id="2">Rest API</h2>

<h3 id="2.1"> 主播工会相关 </h3>

<h4 id="2.1.1"> 提交主播认证 (复用真人认证接口) </h4>

* PATCH /users/:id/verifications/:id

* 请求

```
{
  "id": "1234",
  "user_id": "1234",
  "anchor": {	// 扩展verification
    "guildId": "123456",
    "name": "real name",
    "credentials": {
      "id": "110101200801011111",
      "type": "idCard|passport"
    }
  },
  "type": "verification",
  "subType":"anchor"		// 增加subType字段，用于区分真人认证
}
```

* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "verifications": [
      {
        "id": "1234",
        "user_id": "1234",
        "anchor": {
          "guildId": "123456",
          "name": "real name",
          "credentials": {
            "id": "110101200801011111",
            "type": "idCard|passport"
          }
        },
        "type": "verification",
        "subType": "anchor"
      }
    ]
  }
}
```

<h4 id="2.1.2"> 获取认证信息(复用真人认证接口) </h4>

* GET /users/:id/verifications/:id

* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "verifications": [
      {
        "id": "1234",
        "user_id": "1234",
        "anchor": {
          "guildId": "123456",
          "name": "real name",
          "credentials": {
            "id": "110101200801011111",
            "type": "idCard|passport"
          }
        },
        "type": "verification",
        "subType": "anchor"
      }
    ]
  }
}
```

<h4 id="2.1.3">  根据工会长用户ID查询工会资料 </h4>

* GET /users/:id/guilds (GET /guilds/:owner_user_id)

* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "guilds": [
      {
        "id": "guild Id",
        "name": "guild name",
        "ownerId": "owner user id",
        "ownerName": "owner name",
        "type": "guild"
      }
    ]
  }
}
```

<h4 id="2.1.3"> 芝麻认证 </h4>

复用[钱包接口](https://confluence.p1staff.com/pages/viewpage.action?pageId=11731200)

* GET /users/me/alipay/certification/initialize?cert_name=张三&cert_no=260104197909275964
* GET /users/me/alipay/auth
* PATCH /users/me/wallet?intent=certificate


<h3 id="2.2"> 房间静态信息管理 </h3>

#### 主播拉自己的房间信息

* GET /users/:id/rooms
* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "rooms": [
      {
        "id": "room id",
        "anchorId": "123456",
        "tittle": "room tittle",
        "cover": {
          "media": {
            "url": "http://cloud.growth.dev.p1staff.com/v1/images/eyJpZCI6IkNRVVFTQ01NR1pYNlZCVVo1NVFUTUgyMkNTQURXRSIsInciOjYwMCwiaCI6NjAwLCJkIjowLCJtdCI6ImltYWdlL2pwZWciLCJkaCI6MTMxMDAxODk5MjgwMjg1NDYwMDV9",
            "mediaType": "image/jpeg",
            "size": [
              600,
              600
            ],
            "duration": 0,
            "parameters": [],
            "attachments": []
          },
          "status": "default"
        },
        "state": "stop",
        "liveOrder": 0,
        "type": "room"
      }
    ]
  }
}
```

#### 创建房间

* POST /rooms

* 请求

```
{
  "tittle": "room tittle",
  "cover": {
    "url": "http://cloud.growth.dev.p1staff.com/v1/images/eyJpZCI6IkNRVVFTQ01NR1pYNlZCVVo1NVFUTUgyMkNTQURXRSIsInciOjYwMCwiaCI6NjAwLCJkIjowLCJtdCI6ImltYWdlL2pwZWciLCJkaCI6MTMxMDAxODk5MjgwMjg1NDYwMDV9",
    "mediaType": "image/jpeg",
    "size": [
      600,
      600
    ],
    "duration": 0,
    "parameters": [],
    "attachments": []
  }
}
```

* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "rooms": [
      {
        "id": "room id",
        "anchorId": "123456",
        "tittle": "room tittle",
        "cover": {
          "media": {
            "url": "http://cloud.growth.dev.p1staff.com/v1/images/eyJpZCI6IkNRVVFTQ01NR1pYNlZCVVo1NVFUTUgyMkNTQURXRSIsInciOjYwMCwiaCI6NjAwLCJkIjowLCJtdCI6ImltYWdlL2pwZWciLCJkaCI6MTMxMDAxODk5MjgwMjg1NDYwMDV9",
            "mediaType": "image/jpeg",
            "size": [
              600,
              600
            ],
            "duration": 0,
            "parameters": [],
            "attachments": []
          },
          "status": "pending"
        },
        "state": "stop",
        "liveOrder": "0",
        "type": "room"
      }
    ]
  }
}
```

#### 获取房间信息

* GET /rooms/:id
* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "rooms": [
      {
        "id": "room id",
        "anchorId": "123456",
        "tittle": "room tittle",
        "cover": {
          "media": {
            "url": "http://cloud.growth.dev.p1staff.com/v1/images/eyJpZCI6IkNRVVFTQ01NR1pYNlZCVVo1NVFUTUgyMkNTQURXRSIsInciOjYwMCwiaCI6NjAwLCJkIjowLCJtdCI6ImltYWdlL2pwZWciLCJkaCI6MTMxMDAxODk5MjgwMjg1NDYwMDV9",
            "mediaType": "image/jpeg",
            "size": [
              600,
              600
            ],
            "duration": 0,
            "parameters": [],
            "attachments": []
          },
          "status": "pending"
        },
        "state": "stop",
        "liveOrder": "0",
        "type": "room"
      }
    ]
  }
}
```

#### 更改直播间信息

* 备注
	- 封面需要审核
	- 标题脏词过滤

* PATCH /rooms/:id

* 请求

```
{
  "tittle": "room tittle",
  "cover": {
    "media": {
      "url": "http://cloud.growth.dev.p1staff.com/v1/images/eyJpZCI6IkNRVVFTQ01NR1pYNlZCVVo1NVFUTUgyMkNTQURXRSIsInciOjYwMCwiaCI6NjAwLCJkIjowLCJtdCI6ImltYWdlL2pwZWciLCJkaCI6MTMxMDAxODk5MjgwMjg1NDYwMDV9",
      "mediaType": "image/jpeg",
      "size": [
        600,
        600
      ],
      "duration": 0,
      "parameters": [],
      "attachments": []
    }
  }
}
```

* 应答

同上

### 直播状态管理

#### 开播|停播|暂停|恢复直播

* 备注
	- 开播推送单独接口实现
	- 暂停直播超时处理
	- 恢复直播需要通知客户端重新拉流
	- 停止直播是否需要通知客户端？？

* PUT /rooms/:id?intent="state"

* 请求

```
{
	"action":"start|stop|pause|recover",
	"streamUrl":"https://tancdn.com/123456"
}
```

* 应答

空

#### 推送 (p1)

* POST /rooms/:id?intent="push"

```
{
	"relationship":"matched|followedby|likedby"
}
```



#### 获取直播动态信息


### 房间人员管理
#### 加入|退出直播间

* 细节
	- 客户端与房间服务和长连接服务的交互流程
* PUT /rooms/:id?intent="inout"
* 请求

```
{
	"action":"in|out"
}
```

* 应答
empty


#### 踢人|禁言|拉黑

* 细节
	- 踢出房间和禁言需定时解除
	- 踢出和禁言需通知用户

* PUT /rooms/:id?intent="manage"

* 请求 

```
{
	"action":"jail|boot|block", //jail 禁言；boot 踢出房间；block 拉黑
	"userId":"123456"
}
```


* 应答

#### 解除踢人（optional）
#### 解除禁言（optional）

#### 拉在线用户列表

* 细节
* GET /rooms/:id/members?liveOrder=XXX&with=users,relationships&limit=XXX&until=XXX
* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "members": [
      {
        "id": "123",
        "role": "anchor",
        "type": "member"
      },
      {
        "id": "234",
        "role": "audience",
        "type": "member"
      }
    ],
    "users": [
      {
        "id": "123",
        ...
      },
      {
        "id": "234",
        ...
      }
    ],
    "relationships": [
      {
        "id": "123",
        "state": "followed",
        ...
      },
      {
        "id": "234",
        "state": "default",
        ...
      }
    ]
  },
  "pagination":{}
}

```

#### 拉被踢列表（optional）
#### 拉禁言用户列表（optional）

### 房间动态信息
#### 拉本场直播统计信息（在线人数|心动值...）

* 细节
	- 定时推送当前值
	- 计算在线逻辑
	- 与长连接的配合
* GET /rooms/:id/liveInfo?liveOrder=XXX
* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "lives": [
      {
        "roomId": "1234",
        "order": 10,
        "streamUrl": "https://tancdn.com/123456",
        "receivedlikes": 8765,
        "memberCount": 100,
        "startTime": "2019-04-13 22:22:00.0000",
        "endTime": "2019-04-13 23:38:12.0000",
        "snapshot": {
          "url": "http://cloud.growth.dev.p1staff.com/v1/images/eyJpZCI6IkNRVVFTQ01NR1pYNlZCVVo1NVFUTUgyMkNTQURXRSIsInciOjYwMCwiaCI6NjAwLCJkIjowLCJtdCI6ImltYWdlL2pwZWciLCJkaCI6MTMxMDAxODk5MjgwMjg1NDYwMDV9",
          "mediaType": "image/jpeg",
          "size": [
            600,
            600
          ],
          "duration": 0,
          "parameters": [],
          "attachments": []
        },
        "type": "live"
      }
    ]
  }
}
```

#### 拉本场榜单
* GET /rooms/:id/rewarders?liveOrder=XXX&with=users,relationships&until=userId&limit=100
* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "rewarders": [
      {
        "id": "123",
        "rewardAmount": 8888,
        "type": "rewarder"
      },
      {
        "id": "234",
        "rewardAmount": 6666,
        "type": "rewarder"
      }
    ],
    "users": [
      {
        "id": "123"
        ...
      },
      {
        "id": "234"
         ...
      }
    ],
    "relationships": [
      {
        "id": "123",
        "state": "followed"
         ...
      },
      {
        "id": "234",
        "state": "default"
        ...
      }
    ]
  },
  "pagination": {}
}

```

#### 本场数据总结

* 数据项
	- 心动值
	- 直播时长
	- 观看人数
	- 新增关注
	- 送礼人数
	- 直播场次

* GET /rooms/:id/liveSummary?liveOrder=XXX

* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "liveSummaries": [
      {
        "roomId": "1234",
        "liveOrder": 10,
        "startTime": "2019-04-13 22:22:00.0000",
        "endTime": "2019-04-13 23:38:12.0000",
        "duration": 4572,
        "receivedLikes": 6666,
        "rewardAmount": 8888,
        "rewarderCount": 10,
        "newFollowCount": 100,
        "type": "liveSummary"
      }
    ]
  }
}
```


### 房间列表
#### 推荐列表
* GET /rooms?search="suggested"

* 应答

```
{
  "meta": {
    "code": 200,
    "message": "OK"
  },
  "data": {
    "rooms": [
      {
        "id": "room id",
        "anchorId": "123456",
        "tittle": "room tittle",
        "cover": {
          "media": {
            "url": "http://cloud.growth.dev.p1staff.com/v1/images/eyJpZCI6IkNRVVFTQ01NR1pYNlZCVVo1NVFUTUgyMkNTQURXRSIsInciOjYwMCwiaCI6NjAwLCJkIjowLCJtdCI6ImltYWdlL2pwZWciLCJkaCI6MTMxMDAxODk5MjgwMjg1NDYwMDV9",
            "mediaType": "image/jpeg",
            "size": [
              600,
              600
            ],
            "duration": 0,
            "parameters": [],
            "attachments": []
          },
          "status": "default"
        },
        "state": "onlive",
        "liveOrder": 10,
        "type": "room"
      }
    ]
  }
}
```

#### 根据关键字搜索
* GET /rooms?search="keywords"&keywords=XXX,XXX

* 应答
同上

## 事件
## 推送消息

#### 开播推送
#### 停播推送
#### 恢复直播推送
#### 中断推送（强制干预）
#### 直播动态信息
人数/心动值/礼物榜单/拉流地址/成员流动

## 整体架构

### 架构图

### 模块划分

## 外部依赖

### 主播资料服务
### 用户中心
### relationship
### follow
### 聊天系统
### 长连接

## DB设计

### pg

### redis