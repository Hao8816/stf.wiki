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
* [provider模块](https://github.com/openstf/stf/blob/master/lib/units/provider/index.js)
```
// Tell others we found a device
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
* [reaper模块](https://github.com/openstf/stf/blob/master/lib/units/reaper/index.js)
* [websocket模块](https://github.com/openstf/stf/blob/master/lib/units/websocket/index.js)
* [control-service.js](https://github.com/openstf/stf/blob/master/res/app/components/stf/control/control-service.js)

### 四、消息流程


### 五、扩展消息


### 六、总结