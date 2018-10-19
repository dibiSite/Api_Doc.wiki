#### 返回信息中code为200表示请求正常，其他见异常信息列表；具体业务执行结果以Body解析后为准。



#### Tcp通信  请求协议
公共参数固定26字节[Length~RequestId];请求参数[Body]长度不限 
| 参数名称  | 类型 | 长度(字节) |说明|
| ---------|:-------------:| -----:| -----:|
|Length| int | 4 | 消息总长度  |
|SequenceId| long | 8 | 会话Token |
|Cmd | short | 2 | 请求指令 |
|Version| int | 4 | 接口版本|
|Terminal| string | 4 | 终端类型 |
|RequestId| int | 4 | 单次请求唯一标识(客户端自定义) |
|Body | byte[] | 不限 | 序列化Json字符串 |

#### Tcp通信  响应协议
公共参数固定22字节[Length~RequestId];请求参数[Body]长度不限
| 参数名称  | 类型 | 长度(字节) |说明|
| ---------|:-------------:| -----:| -----:|
|Length| int | 4 | 消息总长度  |
|SequenceId| long | 8 | 客户端唯一标识 |
|Cmd | short | 2 | 请求指令 |
|Code | int | 4 | 响应结果(表示本次请求是否成功,非具体业务执行结果) |
|RequestId| int | 4 | 单次请求唯一标识(客户端自定义) |
|Body | byte[] | 不限 | 序列化Json字符串 |


## 订阅盘口信息
**Cmd:20021**

***业务参数***

| 参数名称  | 类型           | 说明  |是否必须|
| ---------|:-------------:| -----:| -----:|
|symbol| String |   交易对| 是  |
|uid | String |   用户Id| 否  |

***即时返回实例 Cmd:20021[ProtoBuff]***

```

```

***接口推送 盘口信息 Cmd:20024[Json]***
```
{"minAmount":1.2350,"highestPrice":56820.00,"symbol":"BTC/ET","lowestPrice":30000.00,"maxAmount":20.0000,"items":[{"amount":10.1561,"price":56820.00},{"amount":10.0000,"price":48542.00},{"amount":1.2350,"price":48541.00},{"amount":12.9000,"price":47512.00},{"amount":6.2300,"price":47482.00},{"amount":10.2300,"price":47442.00},{"amount":20.0000,"price":30000.00}],"direction":"BUY"}
```
***接口推送 深度图息 Cmd:20029[Json]***
```
{"minAmount":1.2350,"highestPrice":56820.00,"symbol":"BTC/ET","lowestPrice":30000.00,"maxAmount":20.0000,"items":[{"amount":10.1561,"price":56820.00},{"amount":10.0000,"price":48542.00},{"amount":1.2350,"price":48541.00},{"amount":12.9000,"price":47512.00},{"amount":6.2300,"price":47482.00},{"amount":10.2300,"price":47442.00},{"amount":20.0000,"price":30000.00}],"direction":"BUY"}
```
***接口推送 k线 Cmd:20025[Json]***
```
{"closePrice":56820.00,"count":0,"highestPrice":56820.00,"lowestPrice":56820.00,"openPrice":56820.00,"period":"1min","time":1533290700000,"turnover":0,"volume":0}
```
***接口推送 成交记录 Cmd:20023[Json]***
```
{"amount":0.0061,"buyOrderId":"E153328821318858","buyTurnover":346.602000,"direction":"SELL","price":56820.00,"sellOrderId":"E153329103925327","sellTurnover":346.602000,"symbol":"BTC/ET","time":1533291039260}
```
***接口推送 当前委托完成 Cmd:20026[Json]***
```

```
***接口推送 当前委托取消 Cmd:20027[Json]***
```

```
***接口推送 当前委托变化 Cmd:20028[Json]***
```

```