
#1. SinoSDK说明

##1.1 文件说明

第三方Sinocare iOS接口SDK主要包括两部分内容：.a静态库和.h头文件，具体名称如下:
libSCBLEInterface.a
SCBleInterface.h
SCProtocol.h
SCBloodSugerModel.h

libSCBLEInterface.a包含CPU指令集：armv7，arm64，x86_64，即支持真机和模拟器，如需分离，可自行使用lipo指令分离。

##1.2 支持iOS版本

Sinocare SDK支持iOS7.0以上操作系统。


##1.3 支持蓝牙版本

Sinocare SDK支持iOS7.0以上操作系统。

##1.4 使用步骤

#2. 集成准备

##2.1 导入sdk

##2.2 设置工程属性

1.将.a静态库和.h头文件添加至工程中，确认TARGETS->BuildPhases->Link Binary With Libraies中存在libSCBLEInterface.a静态库。

2.添加支持的framework：
CoreBlueTooth.framework, 
libsqlite3.0.tbd（xcode7以前为 libsqlite3.0.dylib）
CoreFoundation.framework,
Foundation.framework,
CoreGraphics.framework,
MobileCoreServices.framework,
Security.framework,
SystemConfiguration.framework.

3.点击TARGETS->Build Settings->Other Linker Flags，添加参数-ObjC

4. 由于iOS9改用更安全的https，为了能够在iOS9中正常使用Sinocare SDK，请在"Info.plist"中进行如下配置，否则影响SDK的使用。
<key>NSAppTransportSecurity</key>     
<dict>         
<key>NSAllowsArbitraryLoads</key>         
<true/>     
</dict>


#3. 错误码和状态码

##3.1 与Sinocare设备通讯状态的枚举

typedef NS_ENUM(NSInteger, SC_DEVICE_STATUS){
    SC_DEVICE_STATUS_FLASH = 1,//滴血灯闪烁
    SC_DEVICE_STATUS_BEGIN_TEST,//滴血完成开始测试
    SC_DEVICE_STATUS_SHUT_DOWN//仪器关机
    //...
}


##3.2 静态库状态发生改变的枚举

typedef NS_ENUM(NSInteger, SC_BLE_STATUS){
    SC_BLE_STATUS_UNKNOWN,//未知错误
    SC_BLE_STATUS_POWERON,//蓝牙打开
    SC_BLE_STATUS_POWEROFF,//蓝牙关闭
    SC_BLE_STATUS_NOT_SUPPORT,//不支持蓝牙4.0
    SC_BLE_STATUS_CONNECTED,//蓝牙连接上设备（只是连接上，未获得通讯权限）
    SC_BLE_STATUS_DISCONNECTED,//蓝牙连接断开
    SC_BLE_STATUS_VERIFING,//正在进行验证
    SC_BLE_STATUS_VERIFY_OK,//权限验证通过，可以进行通讯了
SC_BLE_STATUS_VERIFY_ERROR //权限验证失败
}


##3.3 错误码

#define SC_RV_OK 0x00 //正确
#define SC_RV_E1 0x01 //E1错误
#define SC_RV_E2 0x02 //E2错误
#define SC_RV_E3 0x03 //E3错误
#define SC_RV_HI 0x04 //HI错误，测试结果过高
#define SC_RV_LO 0x05 //LO错误，测试结果过低

#define SC_RV_CUSTOM_DATA 0x06 //数据错误
#define SC_RV_CUSTOM_VERIFY 0x07//没有访问权限、鉴权失败
#define SC_RV_CUSTOM_DISCONNECTED 0x08//无蓝牙连接


#4. 接口说明

##4.1 设置参数

初始化accessKey和secrectKey，在调用其他接口前确保先调用该接口，设置该值获取权限，否则无法调用其他接口。

```
- (void)setAccessKey:(NSString *)accessKey secretKey:(NSString *)secretKey;\
```

##4.2 搜索设备

##4.3 连接设备

/*!
 开始扫描sinocare外设
 @param sec 扫描时长
 @return 接口是否可用，SC_RV_OK或者SC_RV_CUSTOM_VERIFY，注意该返回值并不是扫描结果
 @see BleDidDiscover:macAddress:RSSI:

 */
- (NSInteger)scan:(NSTimeInterval)sec;

扫描结果在delegate的回调中，如下：
/*!
 发现sinocare设备及信号强度
 @param peripheral 发现的设备
 @param macAddress 设备的mac地址
 @param RSSI 信号强度
 */
- (void)BleDidDiscover:(CBPeripheral *) peripheral macAddress:(NSString *)macAddress RSSI:(NSNumber *)RSSI;

扫描结束的delegate，如下：
/*!
 扫描设备结束回调
 */
- (void)BleScanFinished;


##4.4 断开与设备的连接

a）通过CBPeripheral对象连接
/*!
 连接sinocare设备，扫描后连接设备
 @param peripheral 选中的设备
 @return 接口是否可用，SC_RV_OK或者SC_RV_CUSTOM_VERIFY，注意该返回值并不是连接是否成功的结果
 @see BleDidConnected:peripheal:

 */
 -(NSInteger)connectedWithDevice:(CBPeripheral *)peripheral;

b）通过uuid字符串连接
/*!
 连接sinocare设备,使用uuid直连
 @param uuid uuid字符串
 @return 接口是否可用，SC_RV_OK或者SC_RV_CUSTOM_VERIFY，注意该返回值并不是连接是否成功的结果
 @see BleDidConnected:peripheal:

 */
- (NSInteger)connectedWithString:(NSString *)uuid;

连接设备的返回结果在delegate的回调中，如下：

/*!
 是否连接成功，connectedWithDevice和connectedWithString的回调
 @param peripheral 连接成功返回设备对象
 */
- (void)BleDidConnected:(BOOL)connected peripheal:(CBPeripheral *) peripheral;


##4.5 读当前血糖数据

/*!
 断开蓝牙连接
 @return 接口是否可用，SC_RV_OK或者SC_RV_CUSTOM_VERIFY，注意该返回值并不是断开成功与否的返回值

 */
-(NSInteger)disConnected;


##4.6 读历史血糖数据

/*!
 断开蓝牙连接
 @return 接口是否可用，SC_RV_OK或者SC_RV_CUSTOM_VERIFY，注意该返回值并不是断开成功与否的返回值

 */
-(NSInteger)disConnected;

##4.7 清空设备中的历史血糖数据

##4.8 设置血糖仪校正码

##4.9 设置血糖仪时间

##4.10 清空当前界面日志

##4.11 静态库状态发生变化

##4.12 仪器主动返回错误码

##4.13 仪器主动返回状态

##4.14 仪器主动返回测试结果