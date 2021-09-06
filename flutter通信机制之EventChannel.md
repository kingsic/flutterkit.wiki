
原生与flutter通信我们需要用到EventChannel，通过名字我们就可以知道是事件渠道，主要用于客户端与flutter端通信

## flutter端配置

1、创建一个类（例如：flutter_native），用于管理与原生的一些通信方法

2、创建 EventChannel 实例
```
static const _eventChannel = const EventChannel("EVENT_CHANNEL");
```

3、调用方法
```
static Future<void> toNativeReceiver() async {
    _eventChannel.receiveBroadcastStream().listen((event) async {
        switch (event["NAME"]) {
          case "TEST_NAME":
            await toDoSomethingMethod;
            break;
    }
}
```
#### PS：通过event["NAME"]监听客户端相关事件名，并做相应的flutter端处理


## 客户端配置（iOS为例）

1、创建一个类（例如：FlutterNativePluginRegistrant），用于管理原生与flutter的一些通信

2、在application:didFinishLaunchingWithOptions方法中，实现以下代码
```
FlutterNativePluginRegistrant.register(with: self.registrar(forPlugin: "FlutterNativePluginRegistrant")!)
```

3、FlutterNativePluginRegistrant配置
* 遵循FlutterPlugin和FlutterStreamHandler代理
* 实现registerWithRegistrar、onListenWithArguments:eventSink和onCancelWithArguments方法

#### registerWithRegistrar方法配置
```
FlutterNativePlugin *instance = [[FlutterNativePlugin alloc] init];
    
FlutterEventChannel *eventChannal = [FlutterEventChannel eventChannelWithName:@"EVENT_CHANNEL" binaryMessenger:[registrar messenger]];
[eventChannal setStreamHandler:instance];
```

##### PS：eventChannelWithName方法名要与flutter端初始化EventChannel相对应

#### onListenWithArguments:eventSink方法配置
```
    self.eventSink = eventSink;
```

##### PS：原生相关的交互，并将参数以字典的形式保存在self.eventSink中，传递给flutter端（例如：self.eventSink(@{@"NAME": @"TEST_NAME"})）


## 相关文章链接：[flutter通信机制之MethodChannel](https://github.com/kingsic/flutterkit/wiki/flutter通信机制之MethodChannel)
