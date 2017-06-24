# 浅析STF消息系统
### 一、基础知识 
一开始接触stf项目的时候，就对stf的消息系统产生了兴趣。整个系统各个模块消息繁多，错综复杂，感觉无从下手。经过多天的学习和了解，每走一步，思路愈加清晰，真是应证了“山重水复疑无路，柳暗花明又一村”这句诗。在不断的了解stf的过程中，自己也尝试在stf的基础上，扩展自己需要的功能。下面就来谈谈我的一些经验，想了解stf消息系统，首先我们需要了解如下知识：
> [zeromq](http://zeromq.org/) - 堪称史上最快的消息队列，在stf中主要用于消息的路由，分发，各模块之间传递。stf中使用到zeromq中消息模式有下面几种 :
* push-pull: push/pull是单向模式，消息只能由push端发出，由pull端进行拉取。

![官方结构图](https://github.com/imatix/zguide/raw/master/images/fig5.png)
* publish-subscribe: 这属于发布订阅模式，pub会向所有已经连接的sub发消息，如果没有sub连接，消息会被丢弃。

![官方结构图](https://github.com/imatix/zguide/raw/master/images/fig4.png)

* dealer-router: dealer/router是路由模式，适用于有多个发送端和多个接收端的情况，这样可以实现负载均衡。

![官方结构图](https://github.com/imatix/zguide/raw/master/images/fig38.png)
> [socket.io](https://socket.io/) - nodejs编写的websocket框架，提供后端的socket server和前端的socket client，在stf中主要用于前后端消息传递。
```
// 后端部分
var server = http.createServer()
  var io = socketio.listen(server, {
    serveClient: false
    , transports: ['websocket']
  })

// 前端部分
var socket = io(websocketUrl, {
    reconnection: false, transports: ['websocket']
  })
```
> [protobuf](https://github.com/google/protobuf) - 消息交换协议，主要负责对消息序列化和反序列化，同时也起到压缩消息数据大小的作用。
```
// 日志消息结构
message DeviceLogMessage {
  required string serial = 1;
  required double timestamp = 2;
  required uint32 priority = 3;
  required string tag = 4;
  required uint32 pid = 5;
  required string message = 6;
  required string identifier = 7;
}
```
### 二、消息架构
stf在消息架构上的设计，解决了N个用户和M个设备之间的通信的问题。
##### 官方消息架构图
![官方消息架构图](https://github.com/Hao8816/stf/blob/master/vendor/main.jpg)
* 下面来讲讲我对这个图的理解：
1. 在APP端和Processors之间存在一个triproxy，它的作用如下图所示：
![APP](https://github.com/Hao8816/stf/blob/master/vendor/app.png)

2. 在DEV端和Processors之间也存在一个triproxy，它的作用如下图所示：
![DEV](https://github.com/Hao8816/stf/blob/master/vendor/dev.png)

3. APP端和DEV端之间的消息都要经过processor，它的作用如下图所示：
![DEV](https://github.com/Hao8816/stf/blob/master/vendor/processor.png)

系统初始化的时候，打印信息如下：
```
INF/triproxy 27371 [app001] PUB socket bound on tcp://127.0.0.1:7111
INF/triproxy 27371 [app001] DEALER socket bound on tcp://127.0.0.1:7112
INF/triproxy 27371 [app001] PULL socket bound on tcp://127.0.0.1:7113
INF/triproxy 27372 [dev001] PUB socket bound on tcp://127.0.0.1:7114
INF/triproxy 27372 [dev001] DEALER socket bound on tcp://127.0.0.1:7115
INF/triproxy 27372 [dev001] PULL socket bound on tcp://127.0.0.1:7116
```

### 三、消息模块
由于stf基本各个模块之间都有消息流通，我们先来看看几个主要流通消息的模块
* [processor模块](https://github.com/openstf/stf/blob/master/lib/units/processor/index.js) 主要负责(app)前端消息和(dev)设备消息的处理，stf提供了processor水平扩展的方式，通过zeromq的dealer/router路由模式来实现负载均衡，保证了消息高效快速的处理。stf中大部分消息都会经过processor处理，在processor中也可以做一些数据库操作，如果想自己扩展一些功能，涉及到操作数据库的情况，也建议写到processor中来处理，虽然nodejs是异步IO，但是如果IO操作过多并且耗时，也会影响系统的吞吐量，但是如果使用多进程来处理，不仅能充分发挥多核cpu的优势，也能提供对消息的处理能力。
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
* [provider模块](https://github.com/openstf/stf/blob/master/lib/units/provider/index.js) 通过adb和设备建立连接，创建worker监听设备状态的改变，和provider模块直接打交道的就是device模块。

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
* [device模块](https://github.com/openstf/stf/blob/master/lib/units/device/index.js) 主要负责处理和设备相关的操作，同时和processor通信。通过push消息到triproxy处理，triproxy通过dealer将消息分发到processor处理。
```
./units/device/support/push.js  //  发送消息
./units/device/support/sub.js   //  接受消息
```

* [websocket模块](https://github.com/openstf/stf/blob/master/lib/units/websocket/index.js) 主要负责和前端的socket.io 连接，将processor里面的消息映射到前端。前端socket.io client接受到消息之后，做相应的渲染操作。下面的这个DeviceIntroductionMessage映射到前端就是device.add的消息，前端收到device.add消息之后，会设备列表渲染新加入的设备信息。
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
* [control-service.js](https://github.com/openstf/stf/blob/master/res/app/components/stf/control/control-service.js) 主要为前端向websocket发送消息提供方法，sendOneWay向指定的channel发送消息，消息到websocket之后，将会push出去，交给processor处理。sendTwoWay这个时候就有两个channel，channel同样是为了发消息所用，tx.channel会在消息处理之后，按照这个channel返回消息，告诉消息的发送者，消息处理完成。就像给快递单子一样，一个收件人地址，一个发件人地址，收件人收到快递之后，如果想回复寄件人，只需要按照寄件人提供的地址回复就行。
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
* [device-service.js](https://github.com/openstf/stf/blob/master/res/app/components/stf/device/device-service.js) 和后端reaper模块相对应，当后端的设备状态改变的时候，前端接受到这些消息，并在这里对应的处理。
```
// 监听设备状态信息
var scopedSocket = socket.scoped($scope)
scopedSocket.on('device.add', addListener)
scopedSocket.on('device.remove', changeListener)
scopedSocket.on('device.change', changeListener)
```
### 四、扩展消息
下面就来开始的我stf功能定制环节，首先show一下我定制的界面，如图所示：
![测试界面图](https://github.com/Hao8816/stf/blob/master/vendor/test.png)
1. 在control-service.js 中添加发送测试消息到websocket的操作
```
// 点击开始测试消息
this.startTest = function(test) {
    return sendOneWay('startTest', test)
}
// 点击停止测试消息
this.stopTest = function(test) {
    return sendOneWay('stopTest',{
        id : test.id
    })
}
```
2. 在websocket.js 中添加前端消息处理的操作
```
// 接受开始测试的消息
.on('startTest', function (channel, data) {
    dbapi.saveTest(serial, tester)
})
// 接受结束测试消息
.on('stopTest', function (channel, data) {
    log.info('Stop test', data)
})
```
3. 在api.js 中添加db操作
```
// 数据库中测试信息的更新和保存
dbapi.saveTest = function(serial, test){
  return db.run(r.table('testing').get(test.id).update({
     end: test.endTime
    , status: test.status
  }))
    .then(function(stats) {
      if (stats.replaced === 0 && stats.unchanged === 0) {
        return db.run(r.table('testing').insert({
          id: test.id
          ,group: test.groupId
          , name: test.name
          , scenario: test.scenario
          , name: test.name
          , user: test.user
          , serial: serial
          , start: test.startTime
          , end: test.endTime
          , status: test.status
          , package: test.package
          , commands: test.commands
          , pid: test.pid||"undefined"
          , model: test.model
          , manufacturer: test.manufacturer
          , version: test.version
          , display: test.display
          , logcat:  test.logcat || ""
        }))
      }
      return stats
    })
}
```

### 六、总结
以上为本人对stf消息系统的一些认识，还在不断的深入学习stf，希望和大家多交流！
