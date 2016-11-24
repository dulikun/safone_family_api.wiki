Welcome to the safone_family_api wiki!

文档说明

- 版本：3.1
- 更新说明：
    - 201600725-版本3.1:订单创建接口增加thirdPayType(第三方支付平台类型属性）（NO.1）
    - 201600725-版本3.0:增加订单删除接口（NO.21)、继续支付接口（NO.22)
    - 201600715-版本2.9:客户端注册接口增加clientType参数（NO.9)
    - 201600711-版本2.8:新增安卓版本检测接口（NO.20)
    - 201600703-版本2.7:消息推送接口（NO.6)sos类型消息增加address参数；查询消息列表接口（NO.10)增加status参数（用于按读状态过滤数据)
    - 20160630-版本2.6:增加查询服务时间接口（NO.19)
    - 20160627-版本2.5:增加（按终端编号) 清除所有消息（NO.18)
    - 20160627-版本2.4:订单创建接口（NO.1)中微信增加返回sysTradeNo参数；支付结果查询接口（NO.5）去掉tradeNo参数；
    - 20160627-版本2.3:获取支付基本信息接口去掉折扣、单价信息，返回产品信息（NO.13),订单创建接口（NO.1)去掉quantity参数，增加productId参数
    - 20160626-版本2.2:获取支付基本信息接口增加各产品折扣信息（NO.13)
    - 20160624-版本2.1:增加标记所有消息为已读接口-按终端（NO.16)，终端未读消息总数接口（NO.17)； 消息状态标记接口（NO.11)支持批量
    - 20160623-版本2.0:增加个人信息获取接口（NO.14)，考勤日志列表接口（NO.15)
    - 20160622-版本1.9:增加获取支付基本信息接口（适用于订单创建前)（NO.13)
    - 20160619-版本1.8:增加消息列表接口（NO.10)，消息状态标记接口（NO.11)，消息删除接口(NO.12)
    - 20160618-版本1.7:增加客户端信息注册接口（NO.9)
    - 20160616-版本1.6:增加头像上传(NO.7)、个人信息修改(NO.8)接口
    - 20160614-版本1.5:推送接口支持JSON参数
    - 20160608-版本1.4:增加推送接口增加关机消息类型
    - 20160530-版本1.3:增加推送接口，订单列表查询接口
    - 20160520-版本1.2:增加订单支付查询接口
    - 20160517-版本1.1:增加订单创建接口
    - 20160514-版本1.0:
统一定义说明

- 响应Code说明

响应码	描述
200	请求成功
500	服务器内部错误,错误原因见请获取message属性
- 消息类型说明

type属性定义：离开安全区（1）进入安全区（2）sos（3）低电量（4）到校通知（5）关机通知（6） 
1. 订单创建接口

- URL：http://120.76.43.225:8081/bizServer/service/payment/order/create

- 请求类型：POST

- Content-Type:application/json;charset=utf-8

- 其他说明：调用三方平台支付前需调此接口创建订单
- 请求参数

参数	参数名称	允许为空	参数说明
thirdPayType	支付渠道	N	第三方支付渠道，1:支付宝，2：微信
imei	终端号	N	当前需充值的终端号
productId	产品ID	N	
clientId	手机终端ID	Y	手机UUID>
- 参数格式

{
    imei:'135265354875'
    ,quantity: 6
    ,thirdPayType:1
    ,clientId:'DEFS8854WDFS895DWDI895'
}
- 请求响应数据格式

支付宝

{
    "code": "200",
    "description": "续费充值（RMB）：5.00",
    "notifyUrl": "",
    "price": "5.00",
    "quantity": 1,
    "sysTradeNo": "2016052010062258388",
    "totalAmount": "5.00",
    "thirdPayType":1//第三方支付渠道，1:支付宝，2：微信
}
微信

{
    "code":200,
    "appId": "wx8d3f622de14048a7",
    "appKey": "1bdbf839e71d6b6a8688714e3f449562",
    "code": "200",
    "nonceStr": "828752f77ada1b8badf688bb8be59f9d",
    "partnerId": "1345790901",
    "prepayId": "wx2016052014582599f51b95b60793380901",
    "sign": "DDB8DF5CFF700B57F3BD42BA7F3D511E",
    "timestamp": "1463727478",
    "sysTradeNo": "2016052010062258388",
    "message":"",
    "thirdPayType":2//第三方支付渠道，1:支付宝，2：微信
}
- 错误描述

请参考【统一描述：响应Code说明】
2. 支付宝支付异步通知接口

- URL：http://120.76.43.225:8081/bizServer/service/payment/order/notify/alipay
3. 微信支付异步通知接口

- URL：http://120.76.43.225:8081/bizServer/service/payment/order/notify/tenpay
4. 订单列表接口

- URL：http://120.76.43.225:8081/bizServer/service/payment/order/list

- 请求类型：GET

- 其他说明：获取用户的订单列表
- 请求参数

参数	参数名称	允许为空	参数说明
page	页码	N	
pageSize	每页显示数	Y	允许空,默认10条
imei	终端号	N	当前查询的终端号
- 参数格式

page=1&pageSize=10&imei=135265354875
- 请求响应参数及格式

参数	参数名称
code	响应码,见Code说明
list	订单列表集合，见Order对象说明
{
    "code": "200",
    "list": [
        {
            "createTime": "2016-05-30 22:12:31",
            "description": "续费充值（RMB）：5.00",
            "imei": "1123123",
            "price": "5.00",
            "quantity": 1,
            "sysTradeNo": "2016053022123133595",
            "thirdPayType": "支付宝",
            "totalAmount": "5.00",
            "tradeStateResult": "待支付"
        },
        {
            "createTime": "2016-05-30 22:12:30",
            "description": "续费充值（RMB）：5.00",
            "imei": "1123123",
            "price": "5.00",
            "quantity": 1,
            "sysTradeNo": "2016053022123066297",
            "thirdPayType": "支付宝",
            "totalAmount": "5.00",
            "tradeStateResult": "待支付"
        }
    ]
}
- Order对象说明

属性	属性名称
sysTradeNo	内部订单号
imei	终端号
quantity	数量
price	单价
totalAmount	总金额
description	订单描述
thirdPayType	支付平台
createTime	订单创建时间
tradeNo	支付平台订单号
tradeStateResult	交易结果
5. 订单支付结果查询接口

- URL：http://120.76.43.225:8081/bizServer/service/payment/order/queryPayState

- 请求类型：GET

- 其他说明：查询订单的支付结果
- 请求参数

参数	参数名称	允许为空	参数说明
sysTradeNo	商户订单号	N	内部订单号
- 请求参数及格式

http://ip/service/payment/order/queryPayState?sysTradeNo=2016052014575836595
- 请求响应参数及格式

参数	参数名称	说明
code	响应码,见Code说明	
state	支付结果	true：支付成功, false：未支付或失败
{
    "code": "200",
    "state": false
}
- 错误描述

请参考【统一描述：响应Code说明】
6. 消息推送接口

- URL：http://120.76.43.225:8081/bizServer/service/push/toList

- 请求类型：POST

- Content-Type:application/json;charset=utf-8

- 其他说明：推消息到设备
- 请求参数

- 公用参数

参数	参数名称	允许为空	参数说明
notifyType	通知类型	N	leaveArea：离开安全区 comeArea: 进入安全区域 sos: sos通知 lowPower: 低电量通知 atSchool: 到校提醒 powerOff: 设备关机提醒
clientList	终端IMEI列表	N	多个IMEI使用分号隔开,如："1234567;2345678"
name	对象名称	N	学生名称或设备名称，如：小强、设备A
- 私有参数

参数	参数名称	允许为空	参数说明
address	安全区域名	N	仅leaveArea、comeArea或SOS通知类型时需要，如：重庆
time	指定的时间	N	仅atSchool通知类型时需要，如：08:20
- 参数格式

{
    "notifyType": "leaveArea", 
    "clientList": "135265354875;135265354876", 
    "name": "小强", 
    "address": "沙坪坝"
}
- 请求响应数据格式

{
    "code":200,
    "message":""
}
- 错误描述

请参考【统一描述：响应Code说明】
7. 用户头像上传接口

- URL：http://120.76.43.225:8081/bizServer/service/user/profile/uploadPhoto

- 请求类型：POST

- 其他说明：
    - Form表单需指定multipart/form-data
- 请求参数

参数	参数名称	允许为空	参数说明
file	图片数据	N	
imei	终端ID	N	
- 请求响应数据格式

{
    "code":"200"
    ,"message":""
    ,"path":"http://120.76.43.225:8081//pohto/20160616164405322.jpg"
}
- 请求响应参数及格式

参数	参数名称
code	响应码,见Code说明
path	图片的访问路径
- 错误描述

请参考【统一描述：响应Code说明】
8. 修改用户个人信息接口

- URL：http://120.76.43.225:8081/bizServer/service/user/profile/update

- 请求类型：POST

- Content-Type:application/json;charset=utf-8

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
imei	终端编号	N	
name	姓名	N	
nickname	昵称	N	
height	身高	N	
weight	体重	N	
schoolName	学校名称	N	
className	年级	N	
birthday	生日	N	格式：yyyy-MM-dd
stuNo	学籍号	N	
- 参数格式

{
    "imei":"863879020003979"
    ,"name":"小强"
    ,"nickname":"小强"
    ,"height":120
    ,"weight":60
    ,"schoolName":"实验小学"
    ,"stuNo":"8888888"
    ,"birthday":"2013-06-06"
    ,"className":"二年级"
}
- 请求响应数据格式

{
    "code":"200"
    ,"message":""
}
- 请求响应参数及格式

参数	参数名称
code	响应码,见Code说明
message	响应描述
- 错误描述

请参考【统一描述：响应Code说明】
9. 客户端信息注册

- URL：http://120.76.43.225:8081/bizServer/service/client/register

- 请求类型：POST

- Content-Type:application/json;charset=utf-8

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
imei	终端编号	N	
pushId	个推ID	N	
clientType	客户端类型	N	0-android,1-ios; 默认0
- 参数格式

{
    "imei":"863879020003979"
    ,"pushId":"f850dffeb4d2a4432b059f396163092e"
}
- 请求响应数据格式

{
    "code":"200"
    ,"message":""
}
- 请求响应参数及格式

参数	参数名称
code	响应码,见Code说明
message	响应描述
- 错误描述

请参考【统一描述：响应Code说明】
10. 查询消息列表接口

- URL：http://120.76.43.225:8081/bizServer/service/userMessage/list

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
page	页码	N	
pageSize	每页显示数	Y	允许空,默认10条;如果想取所有数据可传入999999
imei	终端号	N	当前查询的终端号
status	已读状态	N	用于按读状态过滤列表；未读：空或0，已读：1
- 参数格式

page=1&pageSize=10&imei=869876543210010
- 请求响应参数及格式

参数	参数名称
code	响应码,见Code说明
list	消息列表集合，见**消息对象**说明
{
    "code": "200",
    "list": [
        {
            "content": "小强发出SOS求救信号，请确认宝贝是否安全！",
            "createTime": "2016-06-19 01:36:52",
            "id": "1001",
            "imei": "869876543210010",
            "status": "0",
            "type": "3"
        }
    ]
}
- 消息对象说明

属性	属性名称
id	消息ID
content	消息内容
type	消息内容（见统一说明)
status	状态：未读（0）已读（1）
createTime	创建时间
11. 消息标记为已读接口(支持批量)

- URL：http://120.76.43.225:8081/bizServer/service/userMessage/read

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
id	消息ID	N	批量操作时，各ID间使用逗号分隔；如：1001;1002;1003
- URL样例

http://120.76.43.225:8081/bizServer/service/userMessage/read?id=1001;1002;1003
- 请求响应参数及格式

参数	参数名称
code	响应码,见Code说明
message	响应描述
12. 消息删除接口

- URL：http://120.76.43.225:8081/bizServer/service/userMessage/delete

- 请求类型：POST

- Content-Type:application/json;charset=utf-8

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
imei	终端编号	N	
ids	消息ID数组	N	
- 参数格式

{
    "ids":["1001","1002"]
    ,"imei":"869876543210010"
}
- 请求响应数据格式

{
    "code":"200"
    ,"message":""
}
- 请求响应参数及格式

参数	参数名称
code	响应码,见Code说明
message	响应描述
- 错误描述

请参考【统一描述：响应Code说明】
13. 获取支付基本信息（适用于订单创建前)

- URL：http://120.76.43.225:8081/bizServer/service/payment/order/getPayInfo

- 请求类型：GET

- 其他说明：在订单创建前获取
- 请求参数

参数	参数名称	允许为空	参数说明
-	-	-	
- URL样例

http://120.76.43.225:8081/bizServer/service/payment/order/getPayInfo
- 请求响应数据格式

{
    "code": "200", 
    "products": [
        {
            "productPrice": "0.01", 
            "productName": "1年", 
            "productId": "ONE-YEAR"
        }, 
        {
            "productPrice": "0.01", 
            "productName": "3年", 
            "productId": "THREE-YEAR"
        }, 
        {
            "productPrice": "0.01", 
            "productName": "5年", 
            "productId": "FIVE-YEAR"
        }
    ]
}
- 请求响应参数说明

参数	参数说明
code	响应码
price	单价：元/年
discounts	各产品折扣信息
折扣信息说明
参数	参数说明
product	套餐分类：product1表示1年套餐，2、3、4分别表示2年、3年、4年套餐
discount	折扣，默认为1（表示不打折)
14. 获取个人信息接口

- URL：http://120.76.43.225:8081/bizServer/service/user/profile/get

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
imei	终端编号	N	
- URL样例

http://120.76.43.225:8081/bizServer/service/user/profile/get?imei=863879020003979
- 请求响应数据格式

{
    "code": "200", 
    "data": {
        "birthday": "2013-06-06", 
        "className": "一年约一班", 
        "height": "", 
        "id": "602017", 
        "imei": "863879020003979", 
        "name": "", 
        "nickname": "", 
        "photoImage": "http://120.76.43.225:8081/photo/20160616180854712.png", 
        "schoolName": "内江小学", 
        "stuNo": "", 
        "weight": ""
    }, 
    "message": ""
}
- 响应参数说明

参数	参数名称
imei	终端编号
name	姓名
nickname	昵称
height	身高
weight	体重
schoolName	学校名称
className	年级
birthday	生日,格式：yyyy-MM-dd
stuNo	学籍号
photoImage	头像地址
- 错误描述

请参考【统一描述：响应Code说明】
15. 考勤记录查询接口

- URL：http://120.76.43.225:8081/bizServer/service/user/checkin/list

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
page	页码	N	
pageSize	每页显示数	Y	允许空,默认10条
imei	终端号	N	当前查询的终端号
- 参数格式

page=1&pageSize=10&imei=869876543210010
- 请求响应参数及格式

参数	参数名称
code	响应码,见Code说明
list	消息列表集合，见**考勤对象**说明
{
    "code": "200", 
    "list": [
        {
            "id": "1002", 
            "imei": "869876543210010", 
            "time": "2017-01-01 12:00:00", 
            "type": "0"
        }, 
        {
            "id": "1005", 
            "imei": "869876543210010", 
            "time": "2001-01-02 11:31:11", 
            "type": "1"
        }

    ]
}
- 考勤对象说明

属性	属性名称
id	记录ID
imei	终端编号
type	考勤类型：0=进校,1= 出校,3= 危险区域
time	考勤时间
16. 标记所有消息为已读（按终端)

- URL：http://120.76.43.225:8081/bizServer/service/userMessage/readAll

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
imei	终端编号	N	
- URL样例

http://120.76.43.225:8081/bizServer/service/userMessage/readAll?imei=135265354876
- 请求响应参数及格式

参数	参数名称
code	响应码,见Code说明
message	响应描述
17. 获取终端未阅读消息总数

- URL：http://120.76.43.225:8081/bizServer/service/userMessage/unReadCount

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
imei	终端编号	-	
- URL样例

http://120.76.43.225:8081/bizServer/service/userMessage/unReadCount?imei=135265354876
- 请求响应数据格式

{"code":"200","count":8,"message":""}
18. 清除所有消息（按终端编号)

- URL：http://120.76.43.225:8081/bizServer/service/userMessage/clearAll

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
imei	终端编号	-	
- URL样例

http://120.76.43.225:8081/bizServer/service/userMessage/clearAll?imei=135265354876
- 请求响应数据格式

{"code":"200","message":""}
19. 获取服务时间接口

- URL：http://120.76.43.225:8081/bizServer/service//user/profile/getServTime

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
imei	终端编号	-	
- URL样例

http://120.76.43.225:8081/bizServer/service/user/profile/getServTime?imei=863879020003979
- 请求响应数据格式

{"code":"200","serviceTime":"2024-12-12","message":""} 
20. 安卓版本检测接口

- URL：http://120.76.43.225:8081/bizServer/service/common/checkVersion

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
-	-	-	
- URL样例

http://120.76.43.225:8081/bizServer/service/common/checkVersion
- 请求响应数据格式

{"code":"200","downloadUrl":"http://www.safphone.com:8081/download/version_4.apk ","version":"4"}
21. 订单删除接口

- URL：http://120.76.43.225:8081/bizServer/service/payment/order/deleteOrder

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
sysTradeNo	内部订单编号	N	
- URL样例

http://120.76.43.225:8081/bizServer/service/payment/order/deleteOrder?sysTradeNo=1234567899877664
- 请求响应数据格式

{"code":"200","message":"具体原因"}
- 错误描述

请参考【统一描述：响应Code说明】
22. 继续支付接口

- URL：http://120.76.43.225:8081/bizServer/service/payment/order/repay

- 请求类型：GET

- 其他说明：
- 请求参数

参数	参数名称	允许为空	参数说明
sysTradeNo	内部订单编号	N	
- URL样例

http://120.76.43.225:8081/bizServer/service/payment/order/repay?sysTradeNo=1234567899877664
- 请求响应数据格式

请参考接口【1】的响应格式
- 错误描述

请参考【统一描述：响应Code说明】
