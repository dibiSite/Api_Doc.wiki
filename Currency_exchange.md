#### 返回信息中code为0表示请求合法，code为4000表示未登录，其他表示错误的请求，返回的message会有提示信息

#### 登录请求会返回token,后续接口的访问请在请求头里加上“x-auth-token”参数，否则没有权限访问

#### 请求都是用POST方式

## 登录
**/uc/login**

***业务参数***

| 参数名称  | 类型           | 说明  |是否必须|
| ---------|:-------------:| -----:| -----:|
|username| String|   手机号| 是  |
|password| String|   密码| 是  |

***实例返回***

```
{
    "data": {
        "username": "18856933267",
        "location": {
            "country": "中国",
            "province": null,
            "city": null,
            "district": null
        },
        "memberLevel": 0,
        "token": "03211d9f-252b-47bb-afc1-b8fd601a9966", //x-auth-token
        "realName": null,
        "country": {
            "zhName": "中国",
            "enName": "China",
            "areaCode": "86",
            "language": "zh_CN",
            "localCurrency": "CNY",
            "sort": 0
        },
        "avatar": null,
        "promotionCode": null,
        "id": 69,
        "isSet": 0
    },
    "code": 0,
    "message": "SUCCESS"
}
```

## 登出
**/uc/logout**

***业务参数***

无

***实例返回***

```
{
    "data": null,
    "code": 0,
    "message": "退出成功"
}
```

## 添加委托订单
**/exchange/order/add**

***业务参数***

| 参数名称  | 类型           | 说明  |是否必须|
| ---------|:-------------:| -----:| -----:|
|direction| String|   类型BUY、SELL| 是  |
|symbol| String|   币币交易对，如：BTC/USDT| 是  |
|price| String|   价格| 是  |
|type| String|   价格类型MARKET_PRICE(市场价格交易)、LIMIT_PRICE(限价交易)| 是  |
|amount| String|   交易数量| 是  |

***请求参数示例***

```
表示以1000usdt买一个btc的价格买0.01个btc
symbol: BTC/USDT
price: 1000.00000000
amount: 0.01
direction: BUY
type: LIMIT_PRICE
```
```
表示以7500个usdt买一个btc的价格卖出1个btc
symbol: BTC/USDT
price: 7500
amount: 1
direction: SELL
type: LIMIT_PRICE
```

```
表示以市场价格用10个USDT买入btc
symbol: BTC/USDT
price: 0
amount: 10
direction: BUY
type: MARKET_PRICE
```
```
表示以市场价格用卖出1个btc来换取usdt
symbol: BTC/USDT
price: 0
amount: 1
direction: SELL
type: MARKET_PRICE
```


***实例返回***

```
{
    "data": null,
    "code": 0,
    "message": "提交成功"
}
```

## 撤销订单
**/exchange/order/cancel/{orderId}**

***业务参数***

| 参数名称  | 类型           | 说明  |是否必须|
| ---------|:-------------:| -----:| -----:|
|orderId| String|   订单编号，放在请求路径上| 是  |


***实例返回***

```
{
    "data": null,
    "code": 0,
    "message": "提交成功"
}
```

## 当前委托
**/exchange/order/current**

***业务参数***

| 参数名称  | 类型           | 说明  |是否必须|
| ---------|:-------------:| -----:| -----:|
|pageNo| int|   页数从0开始| 是  |
|pageSize| int|   每页数量| 是  |
|symbol| String|   交易对| 是  |


***实例返回***

```
{
	"content": [{
		"orderId": "E153189609111752",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.01000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0,
		"turnover": 0E-8,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "TRADING",
		"direction": "BUY",
		"price": 1000.00000000,
		"time": 1531896091117,
		"completedTime": null,
		"canceledTime": null,
		"detail": [],
		"completed": false
	}],
	"last": true,
	"totalElements": 1,
	"totalPages": 1,
	"sort": [{
		"direction": "DESC",
		"property": "time",
		"ignoreCase": false,
		"nullHandling": "NATIVE",
		"ascending": false,
		"descending": true
	}],
	"first": true,
	"numberOfElements": 1,
	"size": 100,
	"number": 0
}
```

## 历史委托
**/exchange/order/history**

***业务参数***

| 参数名称  | 类型           | 说明  |是否必须|
| ---------|:-------------:| -----:| -----:|
|pageNo| int|   页数从0开始| 是  |
|pageSize| int|   每页数量| 是  |
|symbol| String|   交易对| 是  |


***实例返回***

```
{
	"content": [{
		"orderId": "E153189563009749",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.01000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0E-8,
		"turnover": 0E-8,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "CANCELED",
		"direction": "BUY",
		"price": 1000.00000000,
		"time": 1531895630097,
		"completedTime": null,
		"canceledTime": 1531895782956,
		"detail": [],
		"completed": true
	}, {
		"orderId": "E153189547355557",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.01000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0E-8,
		"turnover": 0E-8,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "CANCELED",
		"direction": "BUY",
		"price": 1000.00000000,
		"time": 1531895473555,
		"completedTime": null,
		"canceledTime": 1531895531715,
		"detail": [],
		"completed": true
	}, {
		"orderId": "E153148851448694",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.20000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0.20000000,
		"turnover": 1260.00000000,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "COMPLETED",
		"direction": "BUY",
		"price": 6900.00000000,
		"time": 1531488514486,
		"completedTime": 1531488514497,
		"canceledTime": null,
		"detail": [{
			"orderId": "E153148851448694",
			"price": 6300.00000000,
			"amount": 0.20,
			"turnover": 1260.0000000000,
			"fee": 0.000400,
			"time": 1531488514500
		}],
		"completed": true
	}, {
		"orderId": "E153148571998788",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.02000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0.02000000,
		"turnover": 122.00000000,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "COMPLETED",
		"direction": "SELL",
		"price": 6100.00000000,
		"time": 1531485719987,
		"completedTime": 1531485719999,
		"canceledTime": null,
		"detail": [{
			"orderId": "E153148571998788",
			"price": 6100.00000000,
			"amount": 0.02,
			"turnover": 122.0000000000,
			"fee": 0.24400000000000,
			"time": 1531485720007
		}],
		"completed": true
	}, {
		"orderId": "E153148502012265",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.02000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0.02000000,
		"turnover": 122.00000000,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "COMPLETED",
		"direction": "SELL",
		"price": 6100.00000000,
		"time": 1531485020122,
		"completedTime": 1531485020135,
		"canceledTime": null,
		"detail": [{
			"orderId": "E153148502012265",
			"price": 6100.00000000,
			"amount": 0.02,
			"turnover": 122.0000000000,
			"fee": 0.24400000000000,
			"time": 1531485020150
		}],
		"completed": true
	}, {
		"orderId": "E153148486495389",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.01000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0.01000000,
		"turnover": 61.00000000,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "COMPLETED",
		"direction": "SELL",
		"price": 6100.00000000,
		"time": 1531484864953,
		"completedTime": 1531484864966,
		"canceledTime": null,
		"detail": [{
			"orderId": "E153148486495389",
			"price": 6100.00000000,
			"amount": 0.01,
			"turnover": 61.0000000000,
			"fee": 0.12200000000000,
			"time": 1531484864979
		}],
		"completed": true
	}, {
		"orderId": "E153148469306238",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.01000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0.01000000,
		"turnover": 61.00000000,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "COMPLETED",
		"direction": "SELL",
		"price": 6100.00000000,
		"time": 1531484693062,
		"completedTime": 1531484693073,
		"canceledTime": null,
		"detail": [{
			"orderId": "E153148469306238",
			"price": 6100.00000000,
			"amount": 0.01,
			"turnover": 61.0000000000,
			"fee": 0.12200000000000,
			"time": 1531484693082
		}],
		"completed": true
	}, {
		"orderId": "E153148455262467",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.01000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0.01000000,
		"turnover": 61.00000000,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "COMPLETED",
		"direction": "SELL",
		"price": 6100.00000000,
		"time": 1531484552624,
		"completedTime": 1531484552636,
		"canceledTime": null,
		"detail": [{
			"orderId": "E153148455262467",
			"price": 6100.00000000,
			"amount": 0.01,
			"turnover": 61.0000000000,
			"fee": 0.12200000000000,
			"time": 1531484552645
		}],
		"completed": true
	}, {
		"orderId": "E153148436855990",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.01000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0.01000000,
		"turnover": 61.00000000,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "COMPLETED",
		"direction": "SELL",
		"price": 6000.00000000,
		"time": 1531484368559,
		"completedTime": 1531484368572,
		"canceledTime": null,
		"detail": [{
			"orderId": "E153148436855990",
			"price": 6100.00000000,
			"amount": 0.01,
			"turnover": 61.0000000000,
			"fee": 0.12200000000000,
			"time": 1531484368582
		}],
		"completed": true
	}, {
		"orderId": "E153148430264690",
		"memberId": 15,
		"type": "LIMIT_PRICE",
		"amount": 0.01000000,
		"symbol": "BTC/USDT",
		"tradedAmount": 0.01000000,
		"turnover": 61.00000000,
		"coinSymbol": "BTC",
		"baseSymbol": "USDT",
		"status": "COMPLETED",
		"direction": "SELL",
		"price": 6100.00000000,
		"time": 1531484302646,
		"completedTime": 1531484302660,
		"canceledTime": null,
		"detail": [{
			"orderId": "E153148430264690",
			"price": 6100.00000000,
			"amount": 0.01,
			"turnover": 61.0000000000,
			"fee": 0.12200000000000,
			"time": 1531484302670
		}],
		"completed": true
	}],
	"last": false,
	"totalElements": 30,
	"totalPages": 3,
	"sort": [{
		"direction": "DESC",
		"property": "time",
		"ignoreCase": false,
		"nullHandling": "NATIVE",
		"ascending": false,
		"descending": true
	}],
	"first": true,
	"numberOfElements": 10,
	"size": 10,
	"number": 0
}
```
