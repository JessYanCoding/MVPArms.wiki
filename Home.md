# MVPArms
## 概述
**MVPArms** 是一个整合了大量主流开源项目的 **Android MVP** 快速搭建框架, 其中包含 **Dagger2**, **Retrofit**, **Rxjava** 以及 **RxLifecycle**, **RxCache** 等 **Rx** 系三方库, 并且提供 **UI** 自适应方案, 本框架将它们结合起来, 并全部使用 **Dagger2**
 管理并提供给开发者使用, 使用本框架开发您的项目, 就意味着您已经拥有一个 **MVP** + **Dagger2** + **Retrofit** + **Rxjava** 项目

[**MVPArt**](https://github.com/JessYanCoding/MVPArt) 是一个新的 **MVP** 架构, 适合中小型项目, 旨在解决传统 **MVP** 类和接口太多, 并且 **Presenter** 和 **View** 通过接口通信过于繁琐, 重用 **Presenter** 代价太大等问题

## 通知
* 沟通交流群: [ ![QQ-Group](https://img.shields.io/badge/QQ群-301733278-orange.svg?style=flat-square) ](https://shang.qq.com/wpa/qunwpa?idkey=1a5dc5e9b2e40a780522f46877ba243eeb64405d42398643d544d3eec6624917)

* [一键生成 MVP, Dagger2 相关类 (**开发神器, 不看后悔!**)](https://github.com/JessYanCoding/MVPArmsTemplate)
* [MVPArms 学习项目](https://github.com/JessYanCoding/MVPArms/blob/master/CONTRIBUTING_APP.md)
* [更新日志](https://github.com/JessYanCoding/MVPArms/wiki/UpdateLog)
* [常见 Issues (**开发必看, 节约您的时间!**)](https://github.com/JessYanCoding/MVPArms/wiki/Issues)
* [意见收集](https://github.com/JessYanCoding/MVPArms/issues/40)

> 扩展项目, 了解一下:
* [改造 Android 官方架构组件 ViewModel](https://github.com/JessYanCoding/LifecycleModel)
* [一行代码监听 App 中所有网络链接的上传以及下载进度, 以及 Glide 加载进度](https://github.com/JessYanCoding/ProgressManager)
* [以最简洁的 Api 让 Retrofit 同时支持多个 BaseUrl 以及动态改变 BaseUrl](https://github.com/JessYanCoding/RetrofitUrlManager)

## 特性
* 通用框架, 适合所有类型的项目, 支持大型项目的开发, 兼容组件化开发, 可作为组件化的 **Base** 库

* **Base** 基类(**BaseActivity**, **BaseFragment**, **BaseApplication** ...)
* **MVP** 基类(**IModel**, **IVIew**, **IPresenter** ...)
* 框架高度可自定义化 (**ConfigModule**), 可在不修改框架源码的情况下对 **Retoift**, **Okhttp**, **RxCache**, **Gson** 等框架的特有属性进行自定义化配置, 可在不修改框架源码的情况下向 **BaseApplication**, **BaseActivity**, **BaseFragment** 的对应生命周期中插入任意代码, 并且框架独有的 **ConfigModule** 配置类, 可在不修改框架源码的情况下为框架轻松扩展任何新增功能
* 独创的 **RxLifeCycle** 应用方式, 可在不继承 **RxLifeCycle** 提供的 **Activity** 和 **Fragment** 的情况下, 正常使用 **RxLifeCycle** 的所有功能, 且使用方式不变
* 独创的建造者模式 **Module** (**GlobalConfigModule**), 可实现使用 **Dagger2** 向框架任意位置注入自定义参数, 可轻松扩展任意自定义参数
* 全局使用 **Dagger2** 管理 (将所有模块使用 **Dagger2** 连接起来, 绝不是简单的使用)
* 全局监听整个 **App** 所有 **Activity** 以及 **Fragment** 的生命周期 (包括三方库), 并可向其生命周期内插入任意代码
* 全局监听 **Http Request**(请求参数, **Headers** ...), **Response** (服务器返回的结果, **Headers**, 耗时 ...)等信息(包括 **Glide** 的请求), 可解析 json 后根据状态码做相应的全局操作以及数据加密, **Cookie** 管理等操作
* 全局管理所有 **Activity** (包括三方库的 **Activity**), 可实现在整个 **App** 任意位置, 退出所有 **Activity**, 以及拿到前台 **Activity** 做相应的操作(如您可以在 **App** 任何位置做弹出 **Dialog** 的操作)
* 全局 **Rxjava** 错误处理, 错误后自动重试, 捕捉整个应用的所有错误
* 全局 **UI** 自适应
* 图片加载类 **ImageLoader** 使用策略模式和建造者模式, 轻松切换图片加载框架, 方便功能扩展
* 网络请求日志打印封装(提供解析后的服务器的请求信息和服务器的响应信息, 按可自定义的任意格式输出打印日志, 内置一个漂亮的打印格式模板)
* 框架内自有组件的缓存机制封装(框架内可缓存内容的组件都提供有接口供外部开发者自定义缓存机制)
* 代码生成插件(**MVPArms** 全家桶一键生成所需要的所有类文件)
* **Demo** 修改包名后就可以直接使用, 快速接入(老项目接入请按下面的步骤)

## 框架结构
<img src="https://raw.githubusercontent.com/JessYanCoding/MVPArms/master/image/Architecture.png" >

## 包结构
<img src="https://raw.githubusercontent.com/JessYanCoding/MVPArms/master/image/package.png" width="50%" height="50%">

## 开发须知
* 开发者需要具有一定的 **Android** 开发能力,以及自我解决问题的能力
* 开发者必须有使用 **Dagger2** , **Rxjava** , **Retrofit** 的经验,没使用过也必须了解,不然很难上手
* 本框架为作者用业余时间维护,作者并没有义务为开发者做任何事,使用时或提问时请保持对作者以及维护者起码的 **敬畏** 和 **尊重**

## Libraries简介
1. [`Mvp`Google官方出品的`Mvp`架构项目，含有多个不同的架构分支(此为Dagger分支).](https://github.com/googlesamples/android-architecture/tree/todo-mvp-dagger/)
2. [`Dagger2`Google根据Square的Dagger1出品的依赖注入框架，通过Apt编译时生成代码，性能优于使用运行时反射技术的依赖注入框架.](https://github.com/google/dagger)
3. [`Rxjava`提供优雅的响应式Api解决异步请求以及事件处理.](https://github.com/ReactiveX/RxJava)
4. [`RxAndroid`为Android提供响应式Api.](https://github.com/ReactiveX/RxAndroid)
5. [`Rxlifecycle`在Android上使用rxjava都知道的一个坑，就是生命周期的解除订阅，这个框架通过绑定activity和fragment的生命周期完美解决.](https://github.com/trello/RxLifecycle)
6. [`RxCache`是使用注解为Retrofit加入二级缓存(内存,磁盘)的缓存库.](https://github.com/VictorAlbertos/RxCache)
7. [`RxErroHandler` 是 `Rxjava` 的错误处理库,可在出现错误后重试.](https://github.com/JessYanCoding/RxErrorHandler)
8. [`RxPermissions`用于处理Android运行时权限的响应式库.](https://github.com/tbruyelle/RxPermissions)
9. [`Retrofit`Square出品的网络请求库，极大的减少了http请求的代码和步骤.](https://github.com/square/retrofit)
10. [`Okhttp`同样Square出品，不多介绍，做Android都应该知道.](https://github.com/square/okhttp)
11. [`Autolayout`鸿洋大神的Android全尺寸适配框架.](https://github.com/hongyangAndroid/AndroidAutoLayout)
12. [`Gson`Google官方的Json Convert框架.](https://github.com/google/gson)
13. [`Butterknife`JakeWharton大神出品的view注入框架.](https://github.com/JakeWharton/butterknife)
14. [`Androideventbus`一个轻量级使用注解的Eventbus.](https://github.com/hehonghui/AndroidEventBus)
15. [`Timber`JakeWharton大神出品Log框架容器，内部代码极少，但是思想非常不错.](https://github.com/JakeWharton/timber)
16. [`Glide`此库为本框架默认封装图片加载库，可参照着例子更改为其他的库，Api和`Picasso`差不多，缓存机制比`Picasso`复杂，速度快，适合处理大型图片流，支持 gif 图片，`Fresco`太大了！在5.0以下优势很大，5.0以上系统默认使用的内存管理和`Fresco`类似.](https://github.com/bumptech/glide)
17. [`LeakCanary`Square出品的专门用来检测`Android`和`Java`的内存泄漏,通过通知栏提示内存泄漏信息.](https://github.com/square/leakcanary)


<a name="1"></a>
## 1 开发准备
> 本框架建议直接使用 **Gradle** 远程依赖,框架已经提供了很多用于扩展的接口,足以满足日常需求,如非必须,请不要使用依赖 **Module** 的方式以及修改框架源码

<a name="1.1"></a>
### 1.1 导入框架
```gradle
compile 'me.jessyan:arms:2.4.1' //使用Rxjava2, 已兼容 AndroidStudio v3.0 以及 Gradle Plugin v3.0

--------------------------------------------

compile 'me.jessyan:arms:1.6.3' //使用Rxjava1 (请注意 Rxjava1 的版本以后不再维护,建议使用 Rxjava2 版本)
```

<a name="1.2"></a>
### 1.2 引用config.build
> 本框架提供一个含有大量第三方库的 **config.gradle** 文件 (里面的所有第三方库并不会全部被引入到项目中, 只是作为变量方便项目中多个位置进行引用, 特别适用于多 Module 的项目), 用于第三方库的版本管理, 将 [**config.gradle**](https://github.com/JessYanCoding/MVPArms/blob/master/config.gradle) 复制进根目录, 并在项目的顶级 [**build.gradle**](https://github.com/JessYanCoding/MVPArms/blob/master/build.gradle#L2) 中引用它



```gradle
// Top-level build file where you can add configuration options common to all sub-projects/modules.
apply from: "config.gradle" //这里表示引用config.gradle文件
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        //classpath 'com.android.tools.build:gradle:2.3.3'//Android Studio v2.3.3
        classpath 'com.android.tools.build:gradle:3.0.0' //Android Studio v3.0
    }
}

allprojects {
    repositories {
        jcenter()
        maven { url "https://jitpack.io" }//RxCache 需要 jitpack 仓库
        maven { url "https://maven.google.com" }//Support-library 需要 Google 仓库
        google() //AndroidStudio v3.0 可以使用 google() 替代 maven { url "https://maven.google.com" }
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
```
<a name="1.2.1"></a>
#### 1.2.1 使用config.build
> 因为在顶级 **build.gradle** 中引用了它,所以在整个项目的所有 **build.gradle** 中都可以使用 **rootProject.xxx** 来使用它里面的内容

```gradle
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    testCompile rootProject.ext.dependencies["junit"]
    compile rootProject.ext.dependencies["support-v4"]
    compile rootProject.ext.dependencies["gson"]
    compile rootProject.ext.dependencies["appcompat-v7"]
    compile rootProject.ext.dependencies["cardview-v7"]
    compile rootProject.ext.dependencies["autolayout"]
    compile rootProject.ext.dependencies["butterknife"]
    compile rootProject.ext.dependencies["androideventbus"]
    }

```
> 也可以使用它来管理一些项目的信息, 这样有多个 **module** 也可以直接使用同一个信息

```gradle
android {
    compileSdkVersion rootProject.ext.android["compileSdkVersion"]
    buildToolsVersion rootProject.ext.android["buildToolsVersion"]
    useLibrary 'org.apache.http.legacy'

    defaultConfig {
        minSdkVersion rootProject.ext.android["minSdkVersion"]
        targetSdkVersion rootProject.ext.android["targetSdkVersion"]
        versionCode rootProject.ext.android["versionCode"]
        versionName rootProject.ext.android["versionName"]
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}
```

<a name="1.3"></a>
### 1.3 配置Build.gradle

<a name="1.3.1"></a>
#### 1.3.1 依赖Dagger2
> 本框架全部使用Dagger2管理,所以必须依赖Dagger2,找到app的**build.gradle**,加入如下代码

```gradle
apply plugin: 'com.android.application'

buildscript {
    repositories {
        jcenter()
    }
}

dependencies {
    annotationProcessor rootProject.ext.dependencies["butterknife-compiler"] //Butterknife 插件,很多人因为没加这个而报错,切记!!!
    annotationProcessor rootProject.ext.dependencies["dagger2-compiler"]//依赖插件, annotationProcessor 是 AndroidStudio 自带并用来替换 APT 
}

```

<a name="1.3.2"></a>
#### 1.3.2 使用Lambda
> 本框架的 **Demo** , 默认使用 `Lambda`, 如您不想使用 `Lambda` 或使用 AndroidStudio v3.0 (兼容 java8, 默认支持 `Lambda`, 但需手动指定 **targetCompatibility**), 请忽略以下的配置

* 在项目根目录的 **Build.gradle** 中依赖 **Lambda插件**

```gradle
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:2.3.3'
        //lambda
        classpath 'me.tatarka:gradle-retrolambda:3.6.0'
    }
}

```

* 在 **app** 的 **Build.gradle** 中引入 **Lambda** 插件

```gradle
apply plugin: 'me.tatarka.retrolambda'

android {

    compileOptions {//就算您使用 AndroidStuido v3.0, 也需要配置以下参数
        targetCompatibility JavaVersion.VERSION_1_8
        sourceCompatibility JavaVersion.VERSION_1_8
    }
    
}

```

<a name="1.4"></a>
### 1.4 配置 AndroidManifest

<a name="1.4.1"></a>
#### 1.4.1 添加权限
```xml
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    
```

<a name="1.4.2"></a>
#### 1.4.2 指定 Application
> 本框架想要正常运行需要使用框架提供的 **BaseApplication** ,当然您也可以自定义一个 **Application** 继承于它,也可以不用继承,直接将 **BaseApplication** 的代码复制到您自定义的 **Application** 里(里面只有几行代码),但是我并不推荐您使用后面的两种方式,因为本框架已经向开发者提供了 [ConfigModule#injectAppLifecycle](#2.1) 方法,可以在运行时动态的向 **BaseApplication** 中插入任意代码,这样即使您不需要自定义 **Application** ,也可以做到初始化自己的业务

```xml
<application
        android:name="com.jess.arms.base.BaseApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
</application>
```

<a name="1.4.3"></a>
#### 1.4.3 配置 Autolayout
> 使用 Autolayout 自适应框架必须配置 **Meta** 属性,即设计图的宽高,详情参考 [Autolayout](https://github.com/hongyangAndroid/AndroidAutoLayout) ,本框架并不强制您使用 AutoLayout,如果您不想使用 AutoLayout,就不要配置下面的 meta-data

```xml
//配置设计图的宽高,配合AutoLauout控件使用,在设计图尺寸以外的其它尺寸手机上,也能达到和设计图一样的效果
        <meta-data
            android:name="design_width"
            android:value="1080"/>
        <meta-data
            android:name="design_height"
            android:value="1920"/>
```

<a name="1.4.4"></a>
#### 1.4.4 配置框架自定义属性
> 本框架使用和`Glide`相同的方式来配置自定义属性,需要在`AndroidManifest`中声明它,[**详情**](#2.1)

```xml
<!--arms配置-->
        <meta-data
            android:name="me.jessyan.mvparms.demo.app.GlobalConfiguration"
            android:value="ConfigModule"/>

```

<a name="1.5"></a>
### 1.5 混淆
由于本框架依赖大量三方库,所以已经在 `arms Module` 下的 [**proguard-rules.pro**](https://github.com/JessYanCoding/MVPArms/blob/master/arms/proguard-rules.pro) 中提供了本框架所依赖三方库的所有规则,如果想使用它,请复制它替换 `app Module` 中的 **proguard-rules.pro** (**Demo** 并不能直接使用这个 [**proguard-rules.pro**](https://github.com/JessYanCoding/MVPArms/blob/master/arms/proguard-rules.pro) 进行混淆),混淆前务必注意将 **Java Bean** ,**自定义组件** 等必需的规则添加进 **proguard-rules.pro**

<a name="1.6"></a>
### 1.6 版本更新
* 如通过 **Gradle** 远程依赖本框架请忽略  

> 如果您获得本框架的方式是通过**clone**或者下载:  
 
1. 直接可以通过命令行`git pull origin master`拉取最新的版本并自动合并
2. 如果您修改了包名还得执行命令`git rm --cache -r app/src/main/java/me/jessyan/mvparms`,下次拉取时就不会拉取**Demo**的内容

> 如果您获得本框架的方式是通过**fork**到自己仓库后,**clone**或下载:  

1. `git remote add arms git@github.com:JessYanCoding/MVPArms.git
` 添加远程仓库,**arms**是远程仓库的代号,可自定义,以后都通过这个代号对远程仓库作操作
2. `git fetch arms`拉取远程仓库最新的版本
3. `git merge arms/master --allow-unrelated-histories`合并远程仓库到当前分支
4. 后面如果本框架有更新就只用重复2,3步,`--allow-unrelated-histories`只用在第一次合并时添加
5. 如果您修改了包名还得执行命令`git rm --cache -r app/src/main/java/me/jessyan/mvparms`,下次拉取时就不会拉取**Demo**的内容


<a name="2"></a>
## 2 快速开始

<a name="2.1"></a>
### 2.1 ConfigModule
> **ConfigModule** 用来给框架配置各种自定义属性和功能,配合 [GlobalConfigModule](#3.1) 使用非常强大

* 新建一个类继承自 `ConfigModule` ,并在 **AndroidManifest** 中声明


```java
public class GlobalConfiguration implements ConfigModule {
    @Override
    public void applyOptions(Context context, GlobalConfigModule.Builder builder) {
     //使用builder可以为框架配置一些配置信息
     builder.baseurl(Api.APP_DOMAIN)
            .cacheFile(New File("cache"));
    }

    @Override
    public void injectAppLifecycle(Context context, List<AppLifecycles> lifecycles) {
     //向Application的生命周期中注入一些自定义逻辑
    }

    @Override
    public void injectActivityLifecycle(Context context, List<Application.ActivityLifecycleCallbacks> lifecycles) {
    //向Activity的生命周期中注入一些自定义逻辑
    }

    @Override
    public void injectFragmentLifecycle(Context context, List<FragmentManager.FragmentLifecycleCallbacks> lifecycles) {
    //向Fragment的生命周期中注入一些自定义逻辑
}
}
```


```xml
<application>
     <!--arms配置-->
     <meta-data
         android:name="me.jessyan.mvparms.demo.app.GlobalConfiguration"
         android:value="ConfigModule"/>
</application>

```


<a name="2.2"></a>
### 2.2 AppComponent

> **Application** 的生命周期和 **App** 是一