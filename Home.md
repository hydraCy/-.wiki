# 交接文档
## 硬件钱包
### 基本逻辑
#### 连接
通过关键字搜索附近开启的蓝牙设备，关键字为WOOKONG BIO 当搜索到设备时候调用连接方法，搜索超时时间为15s
###### 扫描方法
``` objectivec
      int devInfoState = PAEW_GetDeviceListWithDevContext(nDeviceType, szDeviceNames, &nDeviceNameLen, &nDevCount, &DevContext, sizeof(DevContext));
```
##### 连接方法
``` objectivec
     int connectDev = PAEW_InitContextWithDevNameAndDevContext(&ppPAEWContext, szDeviceName, nDeviceType, &additional, sizeof(additional));
```
连接时会判断首先判断该设备是否为本地设备（曾经连接过的为本地设备），然后判断该设备是否已经连接，如果处于连接状态则断开连接。当手机连接到其他设备时候，先断开其他设备，然后连接该设备。
##### 闪退问题 
 之前的闪退是下面这个方法会导致空指针异常，现在库里最新的包是他们的debug版本，我目前测试下来没有出现闪退问题，等后续他们还会给我们一个release版本
``` objectivec
     int connectDev = PAEW_InitContextWithDevNameAndDevContext(&ppPAEWContext, szDeviceName, nDeviceType, &additional, sizeof(additional));
```
#### 连接成功后
##### 获取卡状态
  只有设备连接成功后才可以调用下面的方法来获取卡的状态。会有三种情况，未初始化（需进行初始化操作），初始化好但是没有助记词（跳入助记词备份），初始化好（直接跳入硬件钱包主页）。对硬件钱包来说，初始化仅代表生成了PIN码，生成钱包需生成内部生成助记词。
``` objectivec
     int devInfoState = PAEW_GetDevInfo(ppPAEWContext, i, nDevInfoType, &devInfo);
```
##### 生成助记词
  在调用下面的方法生成助记词后，需要调用check方法，助记词才被确认
``` objectivec
     iRtn = PAEW_GenerateSeed_GetMnes(ppPAEWContext, devIdx, nSeedLen, pbMneWord, &pnMneWordLen, pnCheckIndex, &pnCheckIndexCount);
```
##### check方法
``` objectivec
     int iRtn = PAEW_GenerateSeed_CheckMnes(ppPAEWContext, devIdx, (const unsigned char *)[pbMneWordStr UTF8String], pbMneWordStr.length);
```
#### 其他设备





