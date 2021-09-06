
flutter与原生通信我们需要用到MethodChannel，通过名字我们就可以知道是方法渠道，主要用于与客户端通信

## flutter端配置

1、创建一个类（例如：flutter_native），用于管理与原生的一些通信方法

2、创建 MethodChannel 实例
```
static const _methodChannel = const MethodChannel("METHOD_CHANNEL");
```

3、调用方法
```
static Future<void> toNative() async {
  await _methodChannel.invokeMethod('toNativeMethod');
}
```
invokeMethod()方法需要两个参数，一个是String类型的必传参数；一个是dynamic类型的可选参数


## 客户端配置（iOS为例）

1、创建一个类（例如：FlutterNativePluginRegistrant），用于管理原生与flutter的一些通信

2、在application:didFinishLaunchingWithOptions方法中，实现以下代码
```
FlutterNativePluginRegistrant.register(with: self.registrar(forPlugin: "FlutterNativePluginRegistrant")!)
```

3、FlutterNativePluginRegistrant配置
* 遵循FlutterPlugin代理
* 实现registerWithRegistrar和handleMethodCall:result方法

#### registerWithRegistrar方法配置
```
FlutterNativePluginRegistrant *instance = [[FlutterNativePluginRegistrant alloc] init];

FlutterMethodChannel *channel = [FlutterMethodChannel methodChannelWithName:@"METHOD_CHANNEL" binaryMessenger: [registrar messenger]];
[registrar addMethodCallDelegate:instance channel:channel];
```

##### PS：methodChannelWithName方法名要与flutter端初始化MethodChannel相对应

#### handleMethodCall:result方法配置
```
if ([call.method isEqualToString:@"toNativeMethod"]) {
    在此实现原生的一些代码
}
```

##### PS：该方法的第一个参数为：FlutterMethodCall，该参数的里面有个method属性，通过调用该属性来判断与flutter对应的通信方法


## 相关文章连接：[flutter通信机制之EventChannel](https://github.com/kingsic/flutterkit/wiki/flutter通信机制之EventChannel)

