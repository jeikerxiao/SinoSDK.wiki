
#1. SinoSDK说明

SinoSDK 是三诺生物传感股份有限公司的蓝牙血糖仪连接的SDK。

##1.1 文件说明

SinoSDK 主要是通过SinoSDK.framework方式进行集成。
这是静态库的framework,在手动添加时要注意是否有冲突。

##1.2 支持iOS版本

SinoSDK 支持iOS7.0以上操作系统。


##1.3 支持蓝牙版本

SinoSDK 支持蓝牙4.0以上蓝牙。
也就是说iPhone4s以上的手机都可以（包括4s），意味着基本现在的iPhone手机都支持。

#2. 使用步骤

##2.1.设置代理和数据源

这里要实现SCBLEInterface的代理和数据源，这样才能进行参数设置和回调方法使用。

```objc
@interface MainViewController ()<SCBLEInterfaceDelegate, SCBLEInterfaceDataSource>
```

##2.2.初始化SDK配置

在进行SDK初始化配置时，要注意设置代理和数据源，然后注意血糖仪类型，一般都是直连版血糖仪。
然后，就是注意设置好`accessKey`和`secretKey`，这两个Key是直接与血糖仪对应的，授权过程就是对这个进行鉴权。
```objc
- (void)initSinoSDK {
    
    [SCBleInterface sharedInterface].delegate = self;
    [SCBleInterface sharedInterface].dataSource = self;
    
    self.WL_1 = YES;
    
    if (self.isWL_1) {
        NSLog(@"是直连版WL_1血糖仪");
        // 默认isWL_1 = NO;
        [SCBleInterface sharedInterface].isWL_1 = YES;
    }else{
        NSLog(@"是微信版血糖仪");
        [SCBleInterface sharedInterface].isWL_1 = NO;
    }
    
    [[SCBleInterface sharedInterface] setAccessKey:self.accessKey secretKey:self.secretKey];
}
```

##2.3.扫描

扫描血糖仪设备，可以设置扫描时间，这里设置时间的单位是秒。

```objc
NSInteger rv = [[SCBleInterface sharedInterface] scan:8];
```

##2.4.连接

连接扫描到的设备。

```objc
NSInteger rv = [[SCBleInterface sharedInterface] connectedWithDevice:peripheral];
```

详细使用请查看SinoSDKDemo-v2.


#2. 集成方法

 
##2.1 使用CocoaPods安装

推荐使用这种安装方式，不要问为什么，因为更简单、方便、快捷、省时、省力。

新版本用2.0.0，如果要用旧版本 1.0.0。

2.0.0版，主要增加了对新设备安+Air的支持，无它。

###1.添加下面一条语句到Podfile

```ruby
pod 'SinoSDK','~> 2.0.0'
```

###2.导入.h文件

```objc
#import "SinoSDK/SinoSDK.h"
```

##2.2 手动安装
不推荐。

不推荐是有原因的，各种静态库有可能有冲突的，而且手动管理依赖这种事，即累又不靠谱。

但这里还是提供一下，防止有特殊需求，比如石器时代的项目。

像这种项目，我一般建议，一定要争取重构。

###1.添加SinoSDK.framework到工程中。

设置Build Settings -> "-ObjC";

如果有多个静态库的依赖，则要用"-force_load";

###2.添加下开源项目到工程中：

注意版本哦。

- AFNetworking v3.0.4
- FMDB v2.6.2
- LKDBHelper v2.4
- ProtocolBuffers v1.9.11

###3.导入.h文件

````objc
#import "SinoSDK/SinoSDK.h"
````


#4. 血糖仪的错误码和状态码

##4.1 与Sinocare设备通讯状态的枚举

这里主要是血糖仪主动发出的状态命令。

```objc
typedef NS_ENUM(NSInteger, SC_DEVICE_STATUS){
    SC_DEVICE_STATUS_FLASH = 1, //滴血灯闪烁
    SC_DEVICE_STATUS_BEGIN_TEST,//滴血完成开始测试
    SC_DEVICE_STATUS_SHUT_DOWN  //仪器关机
};
```

##4.2 蓝牙状态发生改变的枚举

蓝牙状态和鉴权过程发生变化的类型枚举。

````objc
typedef NS_ENUM(NSInteger, SC_BLE_STATUS){
    SC_BLE_STATUS_UNKNOWN,      //未知错误
    SC_BLE_STATUS_POWERON,      //蓝牙打开
    SC_BLE_STATUS_POWEROFF,     //蓝牙关闭
    SC_BLE_STATUS_NOT_SUPPORT,  //不支持蓝牙4.0
    SC_BLE_STATUS_CONNECTED,    //蓝牙连接上设备（只是连接上，未获得通讯权限）
    SC_BLE_STATUS_DISCONNECTED, //蓝牙连接断开
    SC_BLE_STATUS_VERIFING,     //正在进行验证
    SC_BLE_STATUS_VERIFY_OK,    //权限验证通过，可以进行通讯了
    SC_BLE_STATUS_VERIFY_ERROR  //权限验证失败
};
````


##4.3 SinoSDK错误码

这里是血糖仪发出的错误:

| 编号 | 命令 |  说明        |
| ---|:--:| :------------  |
| 1 | E1 | 血糖仪电量过低    |
| 2 | E2 | 血糖仪温度超出范围 |
| 3 | E3 | 血糖仪试条错误    |
| 4 | HI | 测试结果值过高    |
| 5 | LO | 测试结果值过低    |

````objc
#define SC_RV_OK 0x00 //正确
#define SC_RV_E1 0x01 //E1错误
#define SC_RV_E2 0x02 //E2错误
#define SC_RV_E3 0x03 //E3错误
#define SC_RV_HI 0x04 //HI错误，测试结果过高
#define SC_RV_LO 0x05 //LO错误，测试结果过低

#define SC_RV_CUSTOM_DATA 0x06         //数据错误
#define SC_RV_CUSTOM_VERIFY 0x07       //没有访问权限、鉴权失败
#define SC_RV_CUSTOM_DISCONNECTED 0x08 //无连接
````

#5. 接口说明

##5.1 设置参数

初始化accessKey和secrectKey，在调用其他接口前确保先调用该接口，设置该值获取权限，否则无法调用其他接口。

```objc
- (void)setAccessKey:(NSString *)accessKey secretKey:(NSString *)secretKey;
```

##5.2 搜索血糖仪设备

开始扫描血糖仪设备：

```objc
- (NSInteger)scan:(NSTimeInterval)sec;
```

停止扫描血糖仪设备：

```objc
- (void)stopScan;
```



##5.3 连接血糖仪设备

连接血糖仪设备，扫描后连接血糖仪设备：

````objc
/**
 连接血糖仪设备，扫描后连接血糖仪设备
 @param  peripheral 选中的设备
 @return 接口是否可用，SC_RV_OK或者SC_RV_CUSTOM_VERIFY，注意该返回值并不是连接是否成功的结果
 @see    BleDidConnected:peripheal:

 */
- (NSInteger)connectedWithDevice:(CBPeripheral *)peripheral;
````

连接血糖仪设备,使用uuid直连:

````objc
/**
 连接血糖仪设备,使用uuid直连
 @param  uuid uuid字符串
 @return 接口是否可用，SC_RV_OK或者SC_RV_CUSTOM_VERIFY，注意该返回值并不是连接是否成功的结果
 @see    BleDidConnected:peripheal:
 */
- (NSInteger)connectedWithString:(NSString *)uuid;
````

##5.4 断开与血糖仪设备的连接

SinoSDK主动断开与血糖仪设备的连接：

```objc
/**
 断开蓝牙连接
 @return 接口是否可用，SC_RV_OK或者SC_RV_CUSTOM_VERIFY，注意该返回值并不是断开成功与否的返回值。
 */
- (NSInteger)disConnected;
```

##5.5 读当前血糖仪的血糖数据

读当前血糖仪的血糖数据,返回的是bloodSuger血糖对象模型。

```objc
/**
 读当前结果
 @param block 出参，参数1：rv 表示返回值 
                   参数2：bloodSuger 血糖对象
 */
- (void)readCurrentData:(void(^)(NSInteger rv, SCBloodSugerModel *bloodSuger))block;
```


##5.6 读血糖仪历史血糖数据

读血糖仪历史血糖数据，因为是多条，故返回的时血糖对象模型数组。

```objc
/**
 读历史数据，分包读取，当finish为YES时表示读完
 @param block 出参，参数1：rv 表示返回值 
                   参数2：bloodSugers 血糖对象数组 
                   参数3：是否读完
 */
- (void)readHistoryData:(void(^)(NSInteger rv, NSArray<SCBloodSugerModel *> *bloodSugers, BOOL finished))block;
```


##5.7 清空血糖仪的历史血糖数据

清空血糖仪的历史血糖数据。

```objc
/**
 清空历史数据
 @param block 出参，rv 表示返回值
 */
- (void)clearHistoryData:(void(^)(NSInteger rv))block;
```

##5.8 设置血糖仪校正码

设置血糖仪校正码，只在要可调码血糖仪才设置有效。
免调码血糖仪设置无效。

```objc
/**
 设置校正码
 @param block 出参，rv 表示返回值
 */
- (void)setAdjustmentCode:(NSInteger)code block:(void(^)(NSInteger rv))block;
```


##5.9 设置血糖仪的时间

设置血糖仪的时间只能设置到分钟，血糖仪中年份也只记录最后两位数。

```objc
/**
 矫正时间，矫正到分钟
 @param block 出参，rv 表示返回值
 */
- (void)setTimeWithDate:(NSDate *)date block:(void(^)(NSInteger rv))block;
```

##5.11 SinoSDK状态发生变化

代理方法：
蓝牙状态的变化：

|  编号 | SC_BLE_STATUS |  说明        |
| --------- |:----------------| :---------------------  |  
| 1 |SC_BLE_STATUS_UNKNOWN  | 未知错误
| 2 |SC_BLE_STATUS_POWERON  | 蓝牙打开
| 3 |SC_BLE_STATUS_POWEROFF  | 蓝牙关闭
| 4 |SC_BLE_STATUS_NOT_SUPPORT | 不支持蓝牙4.0
| 5 |SC_BLE_STATUS_CONNECTED   | 蓝牙连接上设备（只是连接上，未获得通讯权限）
| 6 |SC_BLE_STATUS_DISCONNECTED | 蓝牙连接断开
| 7 |SC_BLE_STATUS_VERIFING     | 正在进行验证
| 8 |SC_BLE_STATUS_VERIFY_OK    | 权限验证通过，可以进行通讯了
| 9 |SC_BLE_STATUS_VERIFY_ERROR | 权限验证失败

```objc
/**
 SinoSDK状态发生变化
 */
- (void)BleDidUpdateState:(SC_BLE_STATUS)bleStatus;
```


##5.12 血糖仪主动返回错误码

血糖仪主动返回错误码：

| 编号 | 命令 |  说明        |
| ---|:--:| :------------  |
| 1 | E1 | 血糖仪电量过低    |
| 2 | E2 | 血糖仪温度超出范围 |
| 3 | E3 | 血糖仪试条错误    |
| 4 | HI | 测试结果值过高    |
| 5 | LO | 测试结果值过低    |


```objc
/**
 血糖仪返回错误码
 @param rv 为该文档的错误码
 */
- (void)didReturnValue:(NSInteger)rv;
```


##5.13 血糖仪主动返回状态

```objc
/**
 血糖仪主动返回状态码。eg.滴血符号闪烁/正在测试...
 */
- (void)didRecieveDeviceStatus:(SC_DEVICE_STATUS)status;
```


##5.14 血糖仪主动返回测试结果

| 编号 | 命令 |  说明        |
| ---|:------| :------------  |
| 1  |SC_DEVICE_STATUS_FLASH|滴血灯闪烁
| 2  |SC_DEVICE_STATUS_BEGIN_TEST|滴血完成开始测试
| 3  |SC_DEVICE_STATUS_SHUT_DOWN|仪器关机

```objc
/**
 血糖仪主动返回状态码。eg.滴血符号闪烁/正在测试...
 */
- (void)didRecieveDeviceStatus:(SC_DEVICE_STATUS)status;
```
