# 浅析STF消息系统
### 一、基础知识 
最近两个月一直在接触stf项目，自己也尝试在stf的基础上，扩展自己需要的功能。
* [zeromq](http://zeromq.org/) - 堪称史上最快的消息队列，在stf中主要用于消息的路由，分发，各模块之间传递。
* [socket.io](https://socket.io/) - nodejs编写的websocket框架，提供后端的socket server和前端的socket client，在stf中主要用于前后端消息传递。
* [protobuf](https://github.com/google/protobuf) - 消息交换协议，主要负责对消息序列化和反序列化，同时也起到压缩消息数据大小的作用。
### 二、消息架构
![官方消息架构图](https://github.com/Hao8816/stf/blob/master/vendor/images/main.jpg)
### 三、消息模块
由于stf基本各个模块之间都有消息流通，我们先来看看几个主要流通消息的模块
* [processor模块](https://github.com/openstf/stf/blob/master/lib/units/processor/index.js) 主要负责(app)前端消息和(dev)设备消息之间的转换。
```
// app收到消息，会传给dev处理一下
appDealer.on('message', function(channel, data) {
    devDealer.send([channel, data])
})

// 消息直接传给app
devDealer.on('message', wirerouter()
.on(wire.DevicePresentMessage, function(channel, message, data) {
    dbapi.setDevicePresent(message.serial)
    appDealer.send([channel, data])
})

// 消息及传给dev，又传给app
.on(wire.DeviceReadyMessage, function(channel, message, data) {
    dbapi.setDeviceReady(message.serial, message.channel)
        .then(function() {
          devDealer.send([
            message.channel
          , wireutil.envelope(new wire.ProbeMessage())
          ])
          appDealer.send([channel, data])
    })
})
```
* [provider模块](https://github.com/openstf/stf/blob/master/lib/units/provider/index.js) 通过adb连接设备，创建worker监听设备状态的改变

```
// 接受到设备注册消息
sub.on('message', wirerouter()
    .on(wire.DeviceRegisteredMessage, function(channel, message) {
        flippedTracker.emit(message.serial, 'register')
   }).handler()
)
// 发现设备消息
push.send([
    wireutil.global
    , wireutil.envelope(new wire.DeviceIntroductionMessage(
        device.id
        , wireutil.toDeviceStatus(device.type)
        , new wire.ProviderMessage(
            solo
          , options.name
       )
    ))
])
```
* [device模块](https://github.com/openstf/stf/blob/master/lib/units/device/index.js) 
```
./units/device/support/push.js  //  发送消息
./units/device/support/sub.js   //  接受消息
至于为什么要使用 push来发送消息，sub来接受消息，我猜测

provider(device)组件 在启动的时候是显式绑定了 push 和 pull 的 end point 地址的，但 Trixdev 和 processor 并没有显式绑定 provider，Tridev 不知道 provider 在哪，或者说不知道哪个设备挂在哪个 provider 上了
所以只好广播出去，让 provider 自己来认领设备。

```
* [reaper模块](https://github.com/openstf/stf/blob/master/lib/units/reaper/index.js) 主要管理设备的ttlset，当ttlset改变的时候，管理设备心跳信息和设备的状态。
```
.on(wire.DeviceIntroductionMessage, function(channel, message) {
    ttlset.drop(message.serial, TtlSet.SILENT)
    ttlset.bump(message.serial, Date.now())
})
.on(wire.DeviceHeartbeatMessage, function(channel, message) {
    ttlset.bump(message.serial, Date.now())
})
.on(wire.DeviceAbsentMessage, function(channel, message) {
    ttlset.drop(message.serial, TtlSet.SILENT)
})
```
* [websocket模块](https://github.com/openstf/stf/blob/master/lib/units/websocket/index.js) 主要负责和前端的socket.io 连接，将processor里面的消息映射到前端。
```
// 将设备添加消息传递到前端
.on(wire.DeviceIntroductionMessage, function (channel, message) {
    socket.emit('device.add', {
          important: true
          , data: {
              serial: message.serial
            , present: false
            , provider: message.provider
            , owner: null
            , status: message.status
            , ready: false
            , reverseForwards: []
        }
    })
})
```
* [control-service.js](https://github.com/openstf/stf/blob/master/res/app/components/stf/control/control-service.js)
```
// 发送普通的消息
function sendOneWay(action, data) {
    socket.emit(action, channel, data)
}
// 发送带回掉函数的消息
function sendTwoWay(action, data) {
   var tx = TransactionService.create(target)
   socket.emit(action, channel, tx.channel, data)
   return tx.promise
}
// 设备重启操作
this.reboot = function() {
   return sendTwoWay('device.reboot')
}
```
* [device-service.js](https://github.com/openstf/stf/blob/master/res/app/components/stf/device/device-service.js)
```
// 监听设备状态信息
var scopedSocket = socket.scoped($scope)
scopedSocket.on('device.add', addListener)
scopedSocket.on('device.remove', changeListener)
scopedSocket.on('device.change', changeListener)
```
### 四、消息流程


### 五、扩展消息


### 六、总结