

# **Tsinglink清新互联 MCU 视频安防APP Android SDK开发文档**

## **前言**
- MCU是一款安防实时监控APP,实现的主要功能有：`登录平台`、`获取设备列表`、`观看实时视频`、`控制云台`、`本地录像和抓拍`、`查询设备端和云端录像以及回放`、`多窗口播放` , `对讲`  `接收服务器端发来的事件(或者通知),如设备上下线\摄像头人脸识别等等事件`等功能
- 导入 `AndroidStudio` 时, 需要把 `sdkdemo` 作为根目录导入
- 当前版本：2.1.210128.6db7e2a

## **基本概念**
- 设备——表示一个视频采集\编码的硬件.比如NVR,IPC,或者装了MPU程序的手机.
- PUID——表示设备的唯一ID.
- 摄像头——摄像头是依附于设备的.一个设备下面可以有多个摄像头.
- idx——表示设备下面的一些摄像头的索引.idx为0表示第一路摄像头,1表示第二路,以此类推.PUDI+idx可唯一定位一个摄像头.
- MC——即Message Channel,与服务器交互的命令通道.登录成功后可得到一个MC对象.
- 前端存储——表示设备端存储的录像\图片等文件.
- 云端存储——表示服务器端存储的录像\图片等文件.

## **调用流程**
典型的应用场景如下:
- 登录
- 获取资源列表
- 播放视频
- 退出

## **登录与注销**

### 1. 登录
> 登录接口如下
``` java
    /**
     * MCHelper 类
     * 登录服务器
     *
     * @param context    上下文对象
     * @param address    服务器的地址
     * @param port       服务器的端口
     * @param user       用户名
     * @param password   密码
     * @param epid       企业ID
     * @param fixAddress 是否透过网闸登录
     * @param out        长度大于或等于1的数组。当函数返回成功时，MC对象作为该数组的元素输出。
     * @return 0表示成功，否则详见错误码定义。
     */
    public static int login(Context context, String address, int port, String user, String password, String epid, boolean fixAddress, MC[] out)  {
        ...
    }
```

登录成功后，可得到一个MC对象，后续可通过该对象与服务器进行交互。

### 2. 注销
登录服务器后，服务器会一直保存登录状态，需要主动 `Logout`进行注销。接口如下：
``` java
    /**
     * MCHelper 类
     * 退出登录。在程序退出之前需掉该接口释放资源。
     *
     * @param mc 传入一个登录后得到的 连接通道 MC对象
     */
    public static void logout(TSChannel mc) {
        ...
    }
```
实现案例参考 `MainActivity.java` 文件。这里的参数传入登录接口返回的MC对象即可。

## **获取资源列表**
登录平台后，可以查询平台上所有的设备和资源 ( 摄像头、麦克风等，包括不在线设备 )</br>
设备资源是一棵树，所有的资源都在根节点下。步骤如下：</br>
```
查询节点信息 ---> 初始化根节点 ---> 查询根节点下设备 ---> 查询设备下摄像头等资源 ---> 显示
```
>* 调用 `MCHelper 中 getDomainRoad(...)` 查询根节点信息
``` java
    /**
     * MCHelper 类
     * @param mc
     * @param pi 方法带回的根节点对象
     * @return 0表示成功,其它为错误码
     */
    public static int getDomainRoad(TSChannel mc, DomainRoadSets pi) {
        ...
    }
```
>* 利用上一步获取的根节点信息初始化根节点，这里只需要调用 DomainRoadSets 中的 format(...) 方法即可：
``` java
    /**
     * DomainRoadSets 类
     * 根据上一步获取到的 DomainRoadSets 对象 domainroads 来初始化域级联
     *
     * @param domain
     */
    public final void format(DomainNode domain) {
        ...
    }
```
>* 初始化根节点后, 就可以获取根节点下所有的设备,接口如下:
``` java
    /**
     * DomainNode 类
     * 获取该域下面的设备，并插入资源树
     *
     * @param mc
     * @param offset
     * @param count  传入为要获取的总数，传出为获取到的总数
     * @param out    传入数组长度应该大于等于count
     * @return
     */
    public int queryPUIDSets(MC mc, int offset, int[] count, PeerUnit[] out) {
        return MCHelper.queryPUIDSets(mc, this, offset, count, out);
    }
```
>* 查询到设备后, 再进一步获取设备下的摄像头、麦克风等资源
``` java
    /**
     * DomainNode 类
     * 获取域下面设备的资源，并插入资源树
     *
     * @param mc     通道
     * @param offset 查询起始处
     * @param count  传入为要获取的总数，传出为获取到的总数
     * @return
     */
    public int queryPUIDRes(MC mc, int offset, int[] count) throws InterruptedException, ParserConfigurationException, SAXException, IOException {
        ...
    }
```
查询案例参考 `sdk_demo` 中 `MainActivity` 页面 `initResList()` 方法。

## **查询设备分组列表**
设备分组列表是保存在服务器端的可以编辑的一个虚拟分组.可以把不同的设备的摄像头划分在同一个组里面进行管理.

设备分组也是树状结构,分组下面可以有摄像头,也可以有子分组.

步骤如下：</br>
```
查询节点信息 ---> 初始化根节点 ---> 查询根节点下分组节点 ---> 查询分组节点下摄像头等资源 ---> 显示
```

客户端可以以分组的形式显示设备列表.获取分组的接口如下:
``` java
    /**
     * 获取所有的设备分组信息
     *
     * @param mc MC对象
     * @param pugs 分组信息列表
     * @return
     * @hide
     */
    public static int queryPUGroupInfo(TSChannel mc, List<PUGroup> pugs){
        ...
    }

    /**
     * 查询分组节点下所有资源
     * @param mc MC对象
     * @return
     */
    public int queryPUGroupRes(MC mc){
        ...
    }

    /**
     * 查询该分组下所有的子分组或者摄像头等资源
     * @param mc MC对象
     * @return
     */
    public int queryPUGroupNode(MC mc) {
        ...
    }
```
案列参照 `sdk_demo` 中 `ResListFragment` 类的实现。

## 播放视频
### **TSPlayer**
在使用与播放实时视频相关的功能时，需要用到播放的工具类 `TSPlayer`</br>
`TSPlayer` 类中顶定义了众多的视频属性，包括了：视频解码方式、伴音、视频流、设备 `puid`、设备摄像头索引、录像文件 等属性( 每个属性的作用均在 `sdk_demo` 中进行了注释说明 )，具体参考 demo 中的 `TSPlayer.java` 文件</br>
`TSPlayer` 也是一个自动管理视频播放的类，我们在 `sdk` 中作了一些调用优化，开发者不需要关心视频开始和结束播放时页面资源的引用与释放，这些均交于 `TSPlayer` 进行管理，开发者只需要在开始与结束播放时调用对应的接口即可。

调用方式如下:
```java
        TSPlayer.TSPlayerBuilder builder = new TSPlayer.TSPlayerBuilder()
                .setContext(this)   // 设置Context
                .setPuid(puid)      // 要播放的设备的PUID
                .setIdx(resIdx)     // 要播放的摄像头的索引
                .setPushBlackBuffersOnStop(false)   // 是否在结束播放时清屏
                .setChannel(mMC)    // MC对象
                .setResultReceiver(receiver)        // 接收播放器底层的一些事件,比如视频的分辨率等等.
                .setSoftwareCodec(false);           // 是否使用软解码
        if (mSurfaceView instanceof SurfaceView) {
            builder.setSurfaceView((SurfaceView) mSurfaceView);     // 设置要显示的View
        } else {
            builder.setTextureView((TextureView) mSurfaceView);     // 设置要显示的View
        }
        TSPlayer play = builder.play(); // 启动播放
```

TSPlayer在退出Activity时,底层会自动停止播放,如果需要手动停止播放,那调用`stop`接口即可.
```java
        if (mPlayer != null) {
            mPlayer.stop();     // 停止播放
            mPlayer = null;
        }
```

### **PlayFragment**

DEMO里面封装了一个播放组件`PlayFragment`,该组建是一个`Fragment`,可以方便嵌套到`Activity`里面实现各种应用.比如多窗口播放时,只需要加入多个`PlayFragment`实例即可

`PlayerFragment` 实现了播放实时视频和点播录像视频，以及录像视频的进度条显示和进度调整。`PlayerFragment`可根据传入的不同参数播放对应的两种视频之一，最终程序都是调用 `TSPlayer.play()` 方法进行播放 。

`PlayFramgment`是在DEMO层封装的,可看到源码.

### **通过puid和摄像头索引播放视频**

一个设备下可能存在多个摄像头，通过查询列表，可以获得设备的`puid` 以及选中的摄像头在设备上的索引 `resIdx`</br>
那么就可以通过 `puid` 和 `resIdx`定位到一个摄像头.播放视频时,传入这两个参数即可.
``` java
    player
    .setPuid(puid)      // 要播放的设备的PUID
    .setIdx(resIdx)     // 要播放的摄像头的索引
```

实时视频播放实现案例参考 `PlayFragment` 类.

## **录像查询与回放**
录像查询与点播有两种：1. `前端存储——存储在设备中`；2. `云端存储——存储在服务器中`。</br>
录像在系统中以文件形式存放.可通过相关接口来查询到前端或云端的录像文件列表.

### 录像查询
#### 查询前端录像:
>获取目标设备 ---> 查询录像文件

可调用接口查询前端录像,查到的录像文件以`StoredFileInfo`类在参数中返回.

例:
``` java
    // 前端查询。
    // 即在设备的SG资源上，查询摄像头资源的录像。
    // 首先构建一个SG资源。一般设备只有一个SG资源，类型为"SG"，PUID为设备的PUID，索引为0.
    MCHelper.ResInfo sg = new MCHelper.ResInfo(puid, "SG", 0);
```
``` java
    /**
     * MCHelper 类
     * 传入创建的 MCHelper.ResInfo 对象以及其他参数
     * 查询前端文件
     *
     * @param mc             与服务器的连接通道，或者直连设备时，与设备的连接通道。
     * @param sg             查询的源。即从哪个存储器来查询？
     * @param camera_index   查询的目标摄像头的索引
     * @param beginSeconds   开始时间，UTC时间，秒
     * @param endSeconds     结束时间，UTC时间，秒
     * @param count          一次查询返回的最大文件个数
     * @param queryRecords   是否查询录像（true表示查询录像，否则表示查询抓拍）
     * @param files          查询到的远程文件
     * @param shouldContinue 传出参数。如果为true，表示尚未查完。
     * @return 0    表示查询成功，否则参考错误码定义
     */
    public static int queryInStorager(TSChannel mc, ResInfo sg, int camera_index, long beginSeconds, long endSeconds, int count, boolean queryRecords, List<StoredFileInfo> files, boolean[] shouldContinue)  {
        ...
    }
```
#### 查询云端录像
>获取目标设备 ---> 查询录像文件

可调用接口查询云端录像,查到的录像文件以`StoredFileInfo`类在参数中返回.

例:
``` java
    // 云端查询。
    // 即在平台的存储器上，查询摄像头资源的录像。
    // 首先构建一个IV资源。类型为"IV"，PUID 为设备的 PUID，索引为 resIdx.
    MCHelper.ResInfo iv = new MCHelper.ResInfo(puid, "IV", resIdx);
```
``` java
    /**
     * MCHelper 类
     * 查询云端文件
     *
     * @param mc           与服务器的连接通道
     * @param si           查询的目标。一般是个摄像头
     * @param beginTime    开始时间
     * @param endTime      结束时间
     * @param queryRecords 是否查询录像（true表示查询录像，否则表示查询抓拍）
     * @param files        查询到的远程文件
     * @return 0表示查询成功，否则参考错误码定义
     */
    public static int queryInStorageCell(TSChannel mc, ResInfo si, long beginTime, long endTime, boolean queryRecords, List<StoredFileInfo> files) {
        ...
    }
```

### 录像回放

查询到录像文件后,可对该文件进行点播.点播录像文件的方法与播放实时视频的方法类似,都可通过TSPlayer进行播放.

回放时,需要传入一个`StoredFileInfo`对象.

例:

```java
        TSPlayer.TSPlayerBuilder builder = new TSPlayer.TSPlayerBuilder()
            .setContext(this)                   // 设置Context
            .setStoreFile(mSFI)                 // 要回放的录像
            .setPushBlackBuffersOnStop(false)   // 是否在结束播放时清屏
            .setChannel(mMC)    // MC对象
            .setResultReceiver(receiver)        // 接收播放器底层的一些回调,比如视频的分辨率等等.
            .setSoftwareCodec(false);           // 是否使用软解码
        if (mSurfaceView instanceof SurfaceView) {
            builder.setSurfaceView((SurfaceView) mSurfaceView);     // 设置要显示的View
        } else {
            builder.setTextureView((TextureView) mSurfaceView);     // 设置要显示的View
        }
        TSPlayer play = builder.play();         // 启动播放
```

### 根据时间段回放

根据时间段回放时，传入起始时间和结束时间,如果在这个时间段内有录像,那就可以播放成功.播放时间轴会移动到录像的时间点.

同时,如果在这个时间段内有多段录像,那会自动跳到下一段.

开发者只需要根据用户选中的设备和摄像头以及录像开始结束时间等参数，构造一个`StoredFileInfo`对象,然后用这个对象进行回放,同上节所述.

我们提供了一个案例式接口来创建`StoredFileInfo`对象，开发者可以根据需求自行创建一个类似的方法：
``` java
    /**
     * 创建一个`StoredFileInfo`对象.
     *
     * @param puid     设备的puid
     * @param mSrcIdx  摄像头索引
     * @param mInCloud 录像类型 true:云端录像, false:存储在摄像头内部存储的录像
     * @param begin    录像开始时间
     * @param end      录像结束时间
     * @return 用来查询播放流的文件
     */
    public static StoredFileInfo getStreamFileWithTime(String puid, int mSrcIdx, boolean mInCloud, long begin, long end) {
        ...
        // 方法内的具体实现均为必要内容，且已在demo中标出，请开发者根据要求正确给出参数值
    }
```

## **本地录像**

SDK支持播放视频的同时进行录像.

SDK内部一个录像文件最长为15分钟，超出后更换文件.文件名会以-0,-1,-2...格式递增.保存的录像格式为 `mp4`</br>
本地录像已在 `TSPlayer` 中实现，开发者只需要在成功播放实时视频后调用相关接口即可。
>* 开始录像
``` java
    /**
     * TSPlayer 类
     * 开始本地录像
     * @param path 录像文件的绝对路径
     * @return 录像开启成功标记
     */
    public synchronized int postRecord(String path) {
        ...
    }
```
>* 结束录像
``` java
    /**
     * TSPlayer 类
     * 结束本地录像
     */
    public synchronized void stopRecord() {
        ...
    }
```
## **本地抓拍**

SDK支持播放视频的同时进行抓拍.抓拍格式为`jpg`

``` java
    /**
     * TSPlayer 类
     * 本地抓拍图片
     * @param path 图片名字的路径
     */
    public synchronized void postSnapshot(String path) {
        ...
    }
```

## **对讲**

SDK支持与设备之间双向语音对讲.

### 1. **TSTalker**
与 `TSPlayer` 相同，`TSTalker` 是针对对讲功能封装的工具类，`TSTalker` 使得sdk对讲功能的调用更加方便，其调用方式如下：
``` java
    TSTalker.TSTalkBuilder builder = new TSTalker.TSTalkBuilder()
        .setAudioEnable(2)                  //设置StreamParam.KEY_INT_AUDIO_ENABLE属性
        .setContext(this)                   //上下文对象
        .setChannel(mMC)                    //MC对象
        .setPuid(mRendingPUID)              //对讲设备的puid
        .setResultReceiver(resultReceiver); //设置回调参数
    TSTalker talker = builder.build();

    // 开启对讲
    talker.talk();
    // 按住说话
    talker.pressTalk(boolean pressed);
    // 结束对讲
    talker.stopTalk();
```

### 2. 开启对讲

>* 开启对讲功能
``` java
   /**
    * TSTalker 类
    * 开启对讲
    */
    public void talk(){
        ...
    }
```
>`StreamParam` 对象中对一些属性说明如下:
>
>>`StreamParam.KEY_INT_AUDIO_ENABLE`----0表示不使能；1表示使能发送音频给对方；2表示使能播放对方发来的音频；大于2表示两者都使能。</br>

在实际应用中可以对该属性设置不同的值:
- 比如如果需要双向通话,传入3即可;
- 如果需要仅收听对方的声音,传入2;
- 如果仅向对方发送声音,传入1;


开启对讲后，会获得一个 `VABundle` 类型的返回值.后续可以针对该值做一些操作.

### 3. 按住说话

实际应用中可能需要实现"按住说话"的功能.调用VAHelper.enableAudio即可.
``` java
   /**
    * TSTalker 类
    * 按住说话
    */
    public void pressTalk(boolean pressed){
        ...
    }
```

### 4. 结束对讲

``` java
    /**
    * TSTalker 类
    * 结束对讲
    */
    public void stopTalk(){
        ...
    }
```
对讲实现案例参考 `MainActivity.java` 文件。

## **云台控制**
调用以下接口即可控制云台(需要设备支持)：
``` java
    /**
     * MCHelper 类
     * 转动云台(该接口需要云台支持)
     * 上、下、左、右以、停止 的控制
     * @param mc     与服务器的连接通道
     * @param puid   云台的设备ID
     * @param resIdx 云台的资源索引
     * @param dir    -1、1、-2、2、0分别表示上、下、左、右、停止
     * @return 0表示成功，否则参考错误码定义
     */
    public static int turnPTZ(TSChannel mc, String puid, int resIdx, int dir) {
        ...
    }

    /**
     * MCHelper 类
     * 缩放图像画面（控制云台拉近、拉远，该接口需要云台支持）
     * 拉近、拉远、停止 的控制
     * @param mc     与服务器的连接通道
     * @param puid   云台的设备ID
     * @param resIdx 云台的资源索引
     * @param dir    -1、1、0分别表示拉近、拉远、停止
     * @return 0表示成功，否则参考错误码定义
     */
    public static int zoomPTZ(TSChannel mc, String puid, int resIdx, int dir) {
        ...
    }

    /**
     * MCHelper 类
     * 图像画面焦点控制 （云台控制近焦、远焦，该接口需要云台支持）
     * @param mc     与服务器的连接通道
     * @param puid   云台的设备ID
     * @param resIdx 云台的资源索引
     * @param dir    -1、1、0分别表示近焦、远焦、停止
     * @return 0表示成功，否则参考错误码定义
     */
    public static int focusPTZ(TSChannel mc, String puid, int resIdx, int dir) {
        ...
    }

    /**
     * MCHelper 类
     * 图像画面光圈控制 （云台控制增大光圈、缩小光圈，该接口需要云台支持）
     * @param mc     与服务器的连接通道
     * @param puid   云台的设备ID
     * @param resIdx 云台的资源索引
     * @param dir    -1、1、0分别表示增大光圈、减小光圈、停止
     * @return 0表示成功，否则参考错误码定义
     * @hide
     */
    public static int aperturePTZ(TSChannel mc, String puid, int resIdx, int dir) {
        ...
    }
```

## **GPS**
获取设备的 `GPS` 信息

### 1. 通过 `ReceiveResult` 回调获取某个特定设备的 `GPS` 信息
调用接口：`VAHelper.start(...)`
``` java
/**
     * 启动流
     *
     * @param context 上下文对象
     * @param render  固定为null
     * @param puid    要获取的GPS设备的PUID
     * @param resType 固定为"GPS"
     * @param resIdx  固定为0。
     * @param mc      与服务器的连接通道
     * @param param   可以传入一个ResultReceiver,用来接收GPS信息.
     * @return 渲染的bundle, 用来调度
     */
    public static VABundle start(Context context, Object render, String puid, String resType, int resIdx, TSChannel mc, StreamParam param) {
        ...
    }
```
注意，需要给`StreamParam`设置一个 `ResultReceiver`，才能收到`GPS`信息。

例:
```java
// 创建回调，GPS数据会通过回调得来。
final ResultReceiver rr = new ResultReceiver(new Handler()) {
    @Override
    protected void onReceiveResult(int resultCode, Bundle resultData) {
        super.onReceiveResult(resultCode, resultData);
        if (resultCode == VAHelper.ERROR_GPS_GOTTEN) {   // 表示获取到了GPS数据
            // 取出GPS数据
            final MCHelper.GPSDataInfo gps = resultData.getParcelable(VAHelper.KEY_GPS_DATA_INFO);
            Log.i(TAG, String.format("GPS数据获取到了：\n经度：%.04f\t纬度：%.04f", gps.mLng, gps.mLat));
        }
    }
};
StreamParam sp = new StreamParam();
sp.setParcelable(StreamParam.KEY_PARCEL_RESULT_RECEIVER, rr);
VAHelper.start(MainActivity.this, null, REND_PUID, VAHelper.RES_GPS, REND_IDX, mc, sp);
```

实现案例参考 `MainActivity.java` 文件中的 `onGPS(...)` 方法。

### 2. 通过主动查询的方式获取多个设备的 `GPS` 信息

传入一系列设备的PUID,查询这些设备的GPS信息.
如果查询到了某个设备的PUID,那对应的GPSDataInfo里面的经纬度等信息非0.
``` java
/**
     * 调用该接口需要先初始化 ArrayList<GPSDataInfo>，并填入GPSDataInfo 中的PUID
     * {@link GPSDataInfo#mPuid} mPuid;    要查询的目标设备ID PUID 必填
     *
     * @param channel   与服务器的连接通道
     * @param datas     服务器返回的GPS数据列表
     * @return
     */
    public static int queryLastGPSData(TSChannel channel, ArrayList<GPSDataInfo> datas) {
        ...
    }
```
GPSDataInfo定义如下:
```java
    public static class GPSDataInfo implements Parcelable {
        public String mPuid;    // 设备的puid
        public PeerUnit mObj;
        public String mName;

        public double mLat;     // 维度
        public double mLng;     // 经度
        public float mBearing;  // 方向
        public float mSpeed;    // 速度
        public int mAlt;        // 海拔
        public int mState;      // 状态
        public int mMaxSpeed;   // 最大速度
        public int mMinSpeed;   // 最小速度
        public long mUTC;       // UTC时间(秒)
    }
```

## **接收事件**

### 1.事件

由服务器（或者直连设备）发给客户端的一些信息，我们称之为“事件”。其格式为xml字符串。

形如如下格式的字符串：

#### （1）设备上线事件：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<M Type="Event">
 <E ID="E_PU_Online" Time="1611885871" Ignore="0" Level="Notify">
  <Src Type="201" ID="211B06EBFD20DD8">
   <Res Type="ST" Idx="0" Name="sxp02" Desc=""></Res>
  </Src>
  <Desc SourceIP="172.22.173.1"></Desc>
 </E>
</M>
```

| **事件ID**   | E_PU_Online                                         |
| :----------- | --------------------------------------------------- |
| **目标ID**   | 211B06EBFD20DD8，即设备的PUID，表示上线的是哪个设备 |
| **补充说明** | 当设备连接/登录到平台时产生此事件                   |

#### （2）人脸识别事件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<M Type="Event">
	<M Type="IVSEvent">
		<E ID="E_IVS_FaceRecognition" Time="1611890945" Ignore="0" Level="Notify">
			<Src Type="201" ID="201115200805313935">
				<Res Type="IV" Idx="0" Name="Camera1" Desc="" />
			</Src>
			<Slices>
				<Slice MillisOffset="1584651" ViewType="Local">
					<Snapshot ImgFmt="Jpeg" SnapW="420" SnapH="444" >xxx</Snapshot>
				</Slice>
			</Slices>
			<Desc Label="226" Slice="224" Similarity="82" GS="0" />
			<Desc2 Name="胡xx" ID="342221199803047018" CardID="" Method="face" Temperature="36.5" Mask="0" Gender="1" Role="" ValidStart="0" ValidEnd="0" />
		</E>
	</M>
</M>
```

| **ID**       | E_IVS_FaceRecognition                                        |
| ------------ | ------------------------------------------------------------ |
| **描述**     | Group：组。一般一个识别应用对应一个Group<br />Label：标签。一般一个人用相同的Label<br />Slice：片。一般代表一个人的不同照片<br />Similarity:此次比较任务的相似度，取值1-100，越大说明越相似。 |
| **描述2**    | Name：人员名称<br />IDCard：人员ID<br />Category：人员类别。<br />Birthday: 出生日期<br />Gender:性别<br />Native: 籍贯<br />Mask:是否戴口罩。【0：未戴，1：戴了】可选<br />Temperature:温度，【格式：39.8，不带单位】可选。<br />Unit：温度单位【0：摄氏度，1：华氏度】可选。<br />SeqID: 【人脸跟踪ID】可选。 |
| **补充说明** | 当设备识别到人脸时发送该事件。如果`Slice`的ViewType为Base64，表示`Snapshot`标签的值(即报文中的xxx)为人脸图片的Base64字符串，否则`Snapshot`标签的值为人脸图片的HTTP地址（URL）。 |

### 2.接收事件

定义一个监听器并实现MC.OnEventListener接口，可以在onEvent回调方法里收到事件并处理。

```java
class MCEventListener implements MC.OnEventListener {
    private static final String TAG = "Event";
    public final Context context;
    MCEventListener(Context context) {
        this.context = context;
    }
    @Override
    public void onEvent(String eventBody) {
        TSEvent event = TSEvent.from(eventBody);
    }
```

可以通过TSEvent内置的from分析方法来分析，也可以自己解析xml字符串来获取特定信息

下面是TSEvent的内部定义：

```java
public String mID;    // 事件ID
public long mTime;    // 发生时间，UTC时间，单位秒  
public boolean mIgnore;
public Level mLevel;    // 事件等级
public EventSrc mSrc = new EventSrc(); // 事件源
public Element mDesc;    // 事件描述
```

其中需要注意的是事件描述是一个xml的Element节点，不同的事件，可以包含一些不同的信息。比如可能有属性，子标签等。

## **裸命令**
`SDK`支持自定义发送、接收、解析裸命令。

### 1. 发送请求
合成请求裸命令后，通过`SDK`接口发送请求

#### (1) 发送无响应请求
无响应请求只是发送一个命令给服务器，不会收到响应。

接口:
```java
    /**
     * MCHelper 类
     * 发送自定义消息。
     *
     * @param msgBody 要发送的消息。
     * @param dstType 要发送的目标类型
     * @param dstID   要发送的目标ID
     * @param channel 通道对象
     * @return 0表示发送成功，其它为错误码
     */
    public static int requestRawMsgNoResp(String msgBody, byte dstType, String dstID, TSChannel channel) {
        ...
    }
```

#### (2) 发送阻塞有响应请求
发送请求后，阻塞等待响应。响应报文也是标准的XML格式字符串。

接口：
```java
    /**
     * MCHelper 类
     * 发送自定义消息并接收响应。
     * <p>该接口是阻塞接口。不要在UI线程调用
     *
     * @param msgBody 长度必须大于0的数组。发送时，发送消息在数组的第一个元素；而当响应成功接收到时，该元素会被置换为响应消息。
     * @param dstType 要发送的目标类型
     * @param dstID   要发送的目标ID
     * @param channel 通道对象
     * @return 0表示发送成功，其它为错误码
     */
    public static int requestRawResp(String[] msgBody, byte dstType, String dstID, TSChannel channel) {
        ...
    }
```

### 2. 解析裸命令
收到响应后，按照XML标准解析响应命令
`SDK`提供接口解析响应报文是否有错误码
```java
    /**
     * MCHelper 类
     * 解析报文是否有错误码
     * 
     * @param  msgBody 响应裸命令字符串
     */
    public static int parseRespError(String msgBody) {
        ...
    }
```

### 3. 实例
下面是发送自定义报文，并解析响应报文的例子
```java
    /**
     * mcu_demo 中 SPActivity
     * 
     */ 
    private int writeSPData(byte[] buffer) {
        String[] msgBody = new String[]{
                String.format("<?xml version=\"1.0\" encoding=\"utf-8\"?>\n" +
                                "<M Type=\"ComReq\">\n" +
                                "\t<C Lang=\"en\" Type=\"C\">\n" +
                                "\t\t<Res Type=\"SP\" Idx=\"%d\" OptID=\"C_SP_WriteData\">\n" +
                                "\t\t\t<Param Data=\"%s\" />\n" +
                                "\t\t</Res>\n" +
                                "\t</C>\n" +
                                "</M>",RES_IDX,Base64.encodeToString(buffer, Base64.NO_WRAP))
        };
        /*  生成的裸命令格式如下
            <?xml version="1.0" encoding="UTF-8"?>
            <M Type="ComReq">
                <C Type="C" Prio="1" EPID="system">
                    <Res Type="SP" Idx="0" OptID="C_SP_WriteData">
                        <Param Data="ERER"></Param>
                    </Res>
                </C>
            </M>
        */

        try {
            // 阻塞发送命令，并接收响应
            int i = MCHelper.requestRawResp(msgBody, C.ROUT_PU, PUID, mChannel);
            if (i == 0) {
                // 0表示响应接收成功了。解析一下，看看报文是否正确？
                // 如果正确，返回0。
                /*  响应报文如下，即 元素 msgBody[0]
                    <?xml version="1.0" encoding="UTF-8"?> 
                    <M Type="ComRsp">
                        <C Type="C" Prio="1" EPID="system" SPError="0"> 
                            <Res Type="SP" Idx="0" OptID="C_SP_WriteData" Error="0"> 
                                <Param />
                            </Res> 
                        </C> 
                    </M>
                */
                i = MCHelper.parseRespError(msgBody[0]);
            }
            return i;
        } catch (IOException e) {
            e.printStackTrace();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        return -1;
    }
```

## **错误码**
|错误码|错误码描述|说明
| ---- | ---- | ---- |
|0000|Succeed|成功|
|-1|Unknown error|其它错误|
|101|Network not available|网络连接不可用|
|1001|Setting value is out of range|设置值不在取值范围内|
|1002|Operation is not support|操作不支持|
|1003|Operation is not support|参数错误|
|1004|Message body error|报文格式错误|
|1005|Resource error|资源错误|
|1006|Operation fail|操作失败|
|1007|Operation has no authority|操作没有权限|
|1008|Channel is offline|通道不在线|
|1009|Function lose effectiveness|功能失效|
|1010|Function timeout|功能超时|
|1014|Has no authority|没有权限|
|2001|Wrong format of message body|错误的消息体格式|
|2002|Wrong parameter（Property value）|错误的参数（属性值）|
|2003|Unsupported operation|不支持的操作|
|2004|Failed to authenticate target|目标鉴权失败|
|2005|Failed to authenticate priority|优先级鉴权失败|
|2006|Failed to authenticate EPID|EPID鉴权失败|
|2007|Failed to authenticate operation|操作鉴权失败|
|2008|Failed to authenticate resource|资源鉴权失败|
|2009|Command timeout|命令超时|
|2010|Routing failure|路由失败|
|2011|No object operating permission|没有对象操作权限|
|2012|Object does not exist|对象不存在|
|2013|Object already exists|对象已存在|
|2014|Exceed the maximum number of supported|超过支持的最大用户数|
|2015|Set of operations supported by target user is too large|目标用户支持的操作集过大|
|2016|Lack of priority, this operation is unsupported|优先级不足，不支持本项操作|
|2017|Request token does not exist|请求的令牌不存在|
|2018|No available distributive unit|没有可用的分发单元|
|2019|Audio output channel is occupied|音频输出通道已被占用|
|2021|Illegal recourse|非法的资源|
|2022|Exceed the maximum load of stream transmission|超过最大的流转发负荷|
|2023|No available cloud storage service|没有可用的云存储服务|
|-2205|Camera is offline|摄像头不在线|
|3001|Operating is in progress |操作正在进行中|
|3002|Function parameter error|函数参数错误|
|3003|request timeout|请求超时|
|3004|State error|状态错误|
|3005|No extended parameter|无扩展参数|
|-3001|Undefined error|未定义错误|
|-3002|The server address or port is unreachable|服务器地址或端口不可达|
|-3003|Command connection timeout|命令连接超时|
|-3004|Memory allocation error|内存分配出错|
|-3005|Error occurred in sending data|发送数据时出错|
|-3006|Error occurred in receiving data|接收数据时出错|
|-3007|Operation is terminated|操作被中止|
|-3008|The online user is full already|在线用户已满|
|-3009|Service not opened|服务未开启|
|-3010|Server is unreachable|地址不可达|
|-3201|Starting characters when receiving command|接收命令时起始字符|
|-3202|Version error when receiving command|接收命令时版本错误|
|-3203|Control field error when receiving command|接收命令时控制字段错误|
|-3204|Message type error when receiving command|接收命令时消息类型错误|
|-3205|Packet length error when receiving command|接收命令时包长度错误|
|-3207|Packet body length is illegal when receiving command|接收命令时包体长度不合法|
|-3301|User does not exist|用户不存在|
|-3302|User is disabled|用户被禁用|
|-3303|EPID is disabled|企业被禁用|
|-3306|Password erro|密码错误|
|-3307|Invalid USB key|无效的USB密钥|
|-3308|The online user is full already|在线用户已满|
|-3309|Certification timeout|认证超时|
|-3310|Routing failure|路由失败|
|-3311|Invalid auth key|无效的认证密钥|
|-3312|Exceed the maximum number of online users enterprise limited|超过企业限制的最大在线用户数|
|-3499|Return undefined error in redirecting|重定向时返回未知错误|
|-3501|Message format error|报文格式出错|
|-3502|Unsupported terminal type|不支持的终端类型|
|-3503|No online server for user access|没有在线的用户接入服务|
|-3504|No redirection-supported server for user access|没有支持重定向的用户接入服务|
|-3505|Do not support the vendor ID|不支持该厂商ID|
|4001|The operation is unable to be completed temporarily|操作暂时无法完成|
|4002|Frame length error|帧长度错误|
|4003|Receiving the end packet|接收到结束包|
|-4001|Undefined error|未定义错误|
|-4002|Parameter error|参数错误|
|-4003|Invalid data channel handle|无效数据通道句柄|
|-4004|Memory error|内存错误|
|-4005|Request for data timeout|数据通道超时|
|-4006|Connection error|连接错误|
|-4007|Sending TCP error|TCP发送出错|
|-4008|Receiving TCP error|TCP接收出错|
|-4010|UDP error|UDP网络出错|
|-4011|Received break command|收到断开连接的命令|
|-4012|UDP error|操作不支持|
|-4013|Not init|没有初始化|
|-4101|Invalid token|无效令牌|
|-4102|Channel type error|通道类型错误|
|-4103|Channel already exists|通道已经存在|
|-4201|Packet version error|包版本错误|
|-4202|Packet type error|包类型错误|
|-4203|Packet length error|包长度错误|
|-4204|Frame starting flag error|帧开始标志错误|
|-4205|Frame ending flag error|帧结束标志错误|
|-4211|Frame type error|帧类型错误|
|-4212|Data frame length error|数据帧长度错误|
|5001|Operating is in progress|操作无法立即执行|
|-5001|Unkown error|未知错误|
|-5004|Create Timer Failed|创建定时器失败|
|-5005|Resouce is unused|资源不可用|
|-5006|CodeShell error|CodeShell出错|
|-5007|Memory allocation error|分配内存出错|
|6001|Operating is in progress|操作无法立即执行|
|-6001|Unkown error|未知错误|
|-6002|Frame info has been changed|帧信息发生改变|
|-6003|Unkown frame info|不支持的帧信息|
|-7001|Unkown error|未知错误|
|-7002|Memory allocation error|分配内存错误|
|-7003|Overflow error|溢出错误|
|-7004|Audio capture failed|音频采集错误|
|-7005|Audio encode failed|音频编码错误|
|-7006|Sem Error|信号量错误|
|-7007|Thread error|线程错误|
|8001|Operating is in progress|操作无法立即执行|
|-8001|Unkown error|未知错误|
|-8002|Memory allocation error|分配内存错误|
|-8003|Unkown frame info|不支持的帧信息|
|-8004|Audio play failed|不支持的帧信息|
|-8005|Audio decode failed|音频解码错误|
|-8006|Sem Error|信号量错误|
|-8007|Thread error|线程错误|