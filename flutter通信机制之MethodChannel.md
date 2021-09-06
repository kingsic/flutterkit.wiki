
flutter与原生通信我们需要用到MethodChannel，MethodChannel通过名字我们就可以知道是方法渠道，主要用于调用原生的一些api

## flutter工程配置

1、创建一个flutter类（例如：flutter_native），用于管理与原生的一些通信方法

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
invokeMethod()方法需要两个参数，一个是比传参数String类型的方法名；一个是可选参数dynamic类型的传递参数

到这里flutter端的配置已经完成了，接下来就是客户端的配置了，这里以iOS为例（安卓同理）

## 客户端工程配置

1、创建一个类（例如：FlutterNativePluginRegistrant），用于管理原生与flutter的一些通信

2、在application:didFinishLaunchingWithOptions方法中，实现以下代码
```
FlutterNativePluginRegistrant.register(with: self.registrar(forPlugin: "FlutterNativePluginRegistrant")!)
```

3、FlutterNativePluginRegistrant配置
* 遵循FlutterPlugin代理
* 实现registerWithRegistrar方法和handleMethodCall:result方法

* registerWithRegistrar方法配置
```
FlutterMethodChannel *channel = [FlutterMethodChannel methodChannelWithName:@"METHOD_CHANNEL" binaryMessenger: [registrar messenger]];
FlutterNativePluginRegistrant *instance = [[FlutterNativePluginRegistrant alloc] init];
[registrar addMethodCallDelegate:instance channel:channel];
```

* handleMethodCall:result方法配置
```
if ([call.method isEqualToString:@"toNativeMethod"]) {

}
```

