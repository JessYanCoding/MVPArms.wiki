# MVPArms
## 概述
**MVPArms**是一个整合了大量主流开源项目的Android Mvp快速搭建框架,其中包含`Dagger2`,`Retrofit`,`Rxjava`以及`RxLifecycle `,`RxCache`等`Rx`系三方库,并且提供`UI`自适应方案,本框架将它们结合起来,并全部使用`Dagger2`管理并提供给开发者使用,使用本框架开发你的项目就意味着你已经拥有一个**MVP**+**Dagger2**+**Retrofit**+**Rxjava**项目,发布到`github`上可以非常轻松的拿**star**(在简历中展露头脚),我提供一切迭代和维护成本你只需要在Readme里面注明框架出处,还不赶快行动?

## 特性
* [自动生成MVP,Dagger2相关类](http://www.jianshu.com/p/56cf17ab896d)
* [版本更新](#1.6)
* [更新日志](https://github.com/JessYanCoding/MVPArms/wiki/UpdateLog)
* [常见issues](https://github.com/JessYanCoding/MVPArms/wiki/Issues)
* [意见收集](https://github.com/JessYanCoding/MVPArms/issues/40)
* 通用框架,适合所有类型的项目,支持大型项目的开发,Demo的包结构直接可以拿来用
* 全部使用`Dagger2`管理(将所有模块使用`Dagger`连接起来,绝不是简单的使用)
* 大量使用`Rxjava`
* 修改包名(common包不要修改)后就可以直接使用,快速接入(老项目接入请按下面的步骤)
* 全部`UI`自适应
* 图片加载类**ImageLoader**使用策略模式和建造者模式,轻松切换图片加载框架和功能扩展
* Model层提供Retrofit API和RxCache,是否使用缓存自行选择
* 全局`http` **Request**(**请求参数**,**headers**) **Response**(**服务器返回的结果**,**headers**,**耗时**)信息监听,可解析json后根据状态码做相应的全局操作
* 全局`Rxjava`错误处理,错误后自动重试,捕捉整个应用的所有错误

## 框架结构
<img src="https://github.com/JessYanCoding/MVPArms/raw/master/image/Architecture.png" >

## 包结构
<img src="https://github.com/JessYanCoding/MVPArms/raw/master/image/package.png" width="50%" height="50%">

## 开发须知
* 开发者需要具有一定的`Android`开发能力
* 开发者必须有使用`Dagger2`,`Rxjava`,`Retrofit`的经验,没使用过也必须了解,不然很难使用

## Libraries简介
1. [`Mvp`Google官方出品的`Mvp`架构项目，含有多个不同的架构分支(此为Dagger分支).](https://github.com/googlesamples/android-architecture/tree/todo-mvp-dagger/)
2. [`Dagger2`Google根据Square的Dagger1出品的依赖注入框架，通过apt动态生成代码，性能优于用反射技术依赖注入的框架.](https://github.com/google/dagger)
3. [`Rxjava`提供优雅的响应式Api解决异步请求.](https://github.com/ReactiveX/RxJava)
4. [`RxAndroid`为Android提供响应式Api.](https://github.com/ReactiveX/RxAndroid)
5. [`Rxlifecycle`在Android上使用rxjava都知道的一个坑，就是生命周期的解除订阅，这个框架通过绑定activity和fragment的生命周期完美解决.](https://github.com/trello/RxLifecycle)
6. [`Rxbinding`JakeWharton大神的View绑定框架，优雅的处理View的响应事件.](https://github.com/JakeWharton/RxBinding)
7. [`RxCache`是使用注解为Retrofit加入二级缓存(内存,磁盘)的缓存库](https://github.com/VictorAlbertos/RxCache)
8. [`Retrofit`Square出品的网络请求库，极大的减少了http请求的代码和步骤.](https://github.com/square/retrofit)
9. [`Okhttp`同样Square出品，不多介绍，做Android都应该知道.](https://github.com/square/okhttp)
10. [`Autolayout`鸿洋大神的Android全尺寸适配框架.](https://github.com/hongyangAndroid/AndroidAutoLayout)
11. [`Gson`Google官方的Json Convert框架.](https://github.com/google/gson)
12. [`Butterknife`JakeWharton大神出品的view注入框架.](https://github.com/JakeWharton/butterknife)
13. [`Androideventbus`一个轻量级使用注解的Eventbus.](https://github.com/hehonghui/AndroidEventBus)
14. [`Timber`JakeWharton大神出品Log框架，内部代码极少，但是思想非常不错.](https://github.com/JakeWharton/timber)
15. [`Glide`此库为本框架默认封装图片加载库，可参照着例子更改为其他的库，Api和`Picasso`差不多,缓存机制比`Picasso`复杂,速度快，适合处理大型图片流，支持gfit，`Fresco`太大了！，在5.0一下优势很大，5.0以上系统默认使用的内存管理和`Fresco`类似.](https://github.com/bumptech/glide)
16. [`Realm`速度和跨平台性使它成为如今最火的数据库,美中不足的就是so库太大](https://realm.io/docs/java/latest/#getting-started)
17. [`LeakCanary`Square出品的专门用来检测`Android`和`Java`的内存泄漏,通过通知栏提示内存泄漏信息](https://github.com/square/leakcanary)
18. [`RxErroHandler``Rxjava`错误处理库,可在出现错误后重试](https://github.com/JessYanCoding/RxErrorHandler)

<a name="1"></a>
## 1 开发准备
> 本框架适合自己做定制修改,如需定制修改请自行下载或**clone**,否则可直接使用**Gradle**依赖

<a name="1.1"></a>
### 1.1 导入框架
```
compile project(':arms') | compile 'me.jessyan:arms:1.5'
```

<a name="1.2"></a>
### 1.2 引用config.build
> 本框架提供一个引用大量第三方库的**config.gradle**文件,用于第三方库版本管理,将**config.gradle**复制进根目录,并在项目的顶级**build.gradle**中引用它



```
// Top-level build file where you can add configuration options common to all sub-projects/modules.
apply from: "config.gradle" //这里表示引用config.gradle文件
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:2.3.1'
    }
}

allprojects {
    repositories {
        jcenter()
        maven { url "https://jitpack.io" }//这里要使用rxcahche指定的仓库
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}


```
<a name="1.2.1"></a>
#### 1.2.1 使用config.build
> 因为在顶级**build.gradle**中引用了它,所以在整个项目的所有**build.gradle**中都可以使用**rootProject.xxx**来使用它里面的内容

```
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
> 也可以使用它来管理一些项目的信息,这样有多个module也可以直接使用同一个信息

```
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
### 1.3 依赖Dagger2
> 本框架全部使用Dagger2管理,所以必须依赖Dagger2,找到app的**build.gradle**,加入如下代码

```
apply plugin: 'com.android.application'

buildscript {
    repositories {
        jcenter()
    }
}

dependencies {
    annotationProcessor rootProject.ext.dependencies["dagger2-apt-compiler"]//依赖apt插件
    provided rootProject.ext.dependencies["javax.annotation"]//dagger2必须依赖jsr250 annotation
}

```
<a name="1.4"></a>
### 1.4 配置AndroidManifest

<a name="1.4.1"></a>
#### 1.4.1 添加权限
```
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    
```

<a name="1.4.2"></a>
#### 1.4.2 配置Autolayout Meta
> 使用Autolayout 自适应框架必须配置**Meta**属性及设计图的宽高,详情参考[Autolayout](https://github.com/hongyangAndroid/AndroidAutoLayout)

```
//将设计图的宽高配置后,配合AutoLauout控件使用,在设计图尺寸以外的其它尺寸手机上,也能达到和设计图一样的显示效果
        <meta-data
            android:name="design_width"
            android:value="1080"/>
        <meta-data
            android:name="design_height"
            android:value="1920"/>
```

<a name="1.4.3"></a>
#### 1.4.3 配置Glide自定义属性
> 本框架默认使用`Glide`加载图片,但提供一个管理器`ImageLoader`提供统一接口,使用策略者模式可以轻松替换图片加载框架,本框架默认提供`Glide`的自定义配置信息实现类,请在`AndroidManifest`中声明它

```
 <!--glide配置-->
        <meta-data
            android:name="com.jess.arms.widget.imageloader.glide.GlideConfiguration"
            android:value="GlideModule"/>
```

<a name="1.4.4"></a>
#### 1.4.4 配置框架自定义属性
> 本框架使用和`Glide`相同的方式来配置自定义属性,需要在`AndroidManifest`中声明它,[**详情**](#3.1)

```
<!--arms配置-->
        <meta-data
            android:name="me.jessyan.mvparms.demo.app.GlobalConfiguration"
            android:value="ConfigModule"/>

```

<a name="1.5"></a>
### 1.5 混淆
由于本框架依赖大量三方库,所以已经在`arms Module`下的**proguard-rules.pro**中提供了所有规则,如果想使用它,请复制它替换`app Module`中的proguard-rules.pro,混淆时可以根据自己的需求修改或添加规则,混淆前务必注意将**Java Bean**,**自定义组件**添加进规则

<a name="1.6"></a>
### 1.6 版本更新
* 如通过**Gradle**依赖本框架请忽略  

> 如果你获得本框架的方式是通过**clone**或者下载:  
 
1. 直接可以通过命令行`git pull origin master`拉取最新的版本并自动合并
2. 如果你修改了包名还得执行命令`git rm --cache -r app/src/main/java/me/jessyan/mvparms`,下次拉取时就不会拉取**Demo**的内容

> 如果你获得本框架的方式是通过**fork**到自己仓库后,**clone**或下载:  

1. `git remote add arms https://github.com/JessYanCoding/MVPArms.git
` 添加远程仓库,**arms**是远程仓库的代号,可自定义,以后都通过这个代号对远程仓库作操作
2. `git fetch arms`拉取远程仓库最新的版本
3. `git merge arms/master --allow-unrelated-histories`合并远程仓库到当前分支
4. 后面如果本框架有更新就只用重复2,3步,`--allow-unrelated-histories`只用在第一次合并时添加
5. 如果你修改了包名还得执行命令`git rm --cache -r app/src/main/java/me/jessyan/mvparms`,下次拉取时就不会拉取**Demo**的内容


<a name="2"></a>
## 2 快速开始

<a name="2.1"></a>
### 2.1 继承BaseApplication
> 新建项目的**Application**继承自`BaseApplication`,并在**AndroidManifest**中声明


```  
  	//BaseApplication为抽象类,必须实现getGlobeConfigModule,这里返回整个应用需要的配置信息(将app的全局配置信息封装进module,使用Dagger注入到需要配置信息的地方)
    @Override
    protected GlobeConfigModule getGlobeConfigModule() {
    return GlobeConfigModule
                .buidler()
                .baseurl(Api.APP_DOMAIN)//必须提供baseurl
                .build();
    }
```


<a name="2.1.1"></a>
#### 2.1.1 AppComponent

> **Application**生命周期是和**App**是一样的,所以是适合提供一些单例对象,本框架使用`Dagger2`管理,所以使用**AppComponent**来提供全局所有的单例对象   

* 创建**AppComponent**接口

```
@Singleton
@Component(modules = {AppModule.class, ClientModule.class, ServiceModule.class, ImageModule.class, CacheModule.class, GlobeConfigModule.class})
public interface AppComponent {
    Application Application();

    //服务管理器,retrofitApi
    ServiceManager serviceManager();

    //缓存管理器
    CacheManager cacheManager();

    //Rxjava错误处理管理类
    RxErrorHandler rxErrorHandler();

    OkHttpClient okHttpClient();

    //图片管理器,用于加载图片的管理类,默认使用glide,使用策略模式,可替换框架
    ImageLoader imageLoader();

    //gson
    Gson gson();
    
    //用于管理所有activity
    AppManager appManager();
}

```
* 构造**AppComponent**对象

```
@Override
    public void onCreate() {
        super.onCreate();
 mAppComponent = DaggerAppComponent
                .builder()
                .appModule(getAppModule())//baseApplication提供
                .clientModule(getClientModule())//baseApplication提供
                .globeConfigModule(getGlobeConfigModule())//全局配置
                .imageModule(getImageModule())//baseApplication提供
                .serviceModule(new ServiceModule())//需自行创建
                .cacheModule(new CacheModule())//需自行创建
                .build();
 ｝
 //将AppComponent返回出去,供其它地方使用, AppComponent接口中声明的方法返回的实例, 在getAppComponent()拿到对象后都可以直接使用
  public AppComponent getAppComponent() {
        return mAppComponent;
    }
```

* **ServiceModule**(提供`Retrofit`Api)和**CacheModule**(提供缓存)都需自行创建,详情[ServiceModule(2.1.2)](#2.1.2) ，[CacheModule(2.1.3)](#2.1.3)
 
<a name="2.1.2"></a>
#### 2.1.2 ServiceModule
> **ServiceModule**提供**Retrofit**Api对应的**Service**,这些**Service**对象在**AppComponent**中注入**ServiceManager**(需继承**BaseServiceManager**)中统一管理

* 自行定义**Retrofit Service**如下,熟练[**Retrofit**](https://github.com/square/retrofit)请忽略

```
public interface CommonService {

    String HEADER_API_VERSION = "Accept: application/vnd.github.v3+json";

    @Headers({HEADER_API_VERSION})
    @GET("/users")
    Observable<List<User>> getUsers(@Query("since") int lastIdQueried, @Query("per_page") int perPage);
}
```
* 定义**ServiceModule**,这里使用**Retrofit**对象(**ClientModule**提供)实例化**Service**接口,提供所有**Service**对象(可以根据不同的逻辑划分多个**Service**接口)

```
@Module
public class ServiceModule {

    @Singleton
    @Provides
    CommonService provideCommonService(Retrofit retrofit) {
        return retrofit.create(CommonService.class);
    }

}
```
* **AppComponent**将所有的**Service**注入到**ServiceManager**中,所有**Model**层都可以拿到此对象,意味着每个**Model**都可以请求任意Api

```
@Singleton
public class ServiceManager implements BaseServiceManager {
    private CommonService mCommonService;
    
／／如果需要添加service只需在构造方法中添加对应的service,
在提供get方法返回出去,只要在ServiceModule提供了该service Dagger2会自行注入
    @Inject public ServiceManager(CommonService commonService){
        this.mCommonService = commonService;
    }

    public CommonService getCommonService() {
        return mCommonService;
    }
}

```

<a name="2.1.3"></a>
#### 2.1.3 CacheModule
> Cache层默认使用`RxCache`,**CacheModule**提供**Retrofit**Api对应的**Cache**对象,这些**Cache**对象在**AppComponent**中注入**CacheManager**(需继承**BaseCacheManager**)中统一管理

* 自行定义**RxCache Provider**如下,熟练[**RxCache**](https://github.com/VictorAlbertos/RxCache)请忽略

```
public interface CommonCache {

    @LifeCache(duration = 2, timeUnit = TimeUnit.MINUTES)
    Observable<Reply<List<User>>> getUsers(Observable<List<User>> oUsers, DynamicKey idLastUserQueried, EvictProvider evictProvider);

}

```

* 定义**CacheModule**,这里使用**RxCache**对象(**ClientModule**提供)实例化所有**Cache**接口,提供所有**Cache**对象

```
@Module
public class CacheModule {

    @Singleton
    @Provides
    CommonCache provideCommonService(RxCache rxCache) {
        return rxCache.using(CommonCache.class);
    }


}
```

* **AppComponent**将所有的**Cache**注入到**CacheManager**中,所有**Model**层都可以拿到所有的**Cache**对象

```
@Singleton
public class CacheManager implements BaseCacheManager{
    private CommonCache mCommonCache;

／／如果需要添加Cache只需在构造方法中添加对应的Cache,
在提供get方法返回出去,只要在CacheModule提供了该Cache Dagger2会自行注入
    @Inject public CacheManager(CommonCache commonCache) {
        this.mCommonCache = commonCache;
    }

    public CommonCache getCommonCache() {
        return mCommonCache;
    }
}

```

<a name="2.2"></a>
### 2.2 继承BaseActivity
> 让项目的基类**Activity**继承**BaseActivity**,**BaseActivity**默认注入**Presenter**,所以如果要使用**Presenter**必须指定对应的范型,并且提供注入[**Presenter**](#2.4.4)所需要的[**Component**](#2.4.6)

```
public abstract class WEActivity<P extends BasePresenter> extends BaseActivity<P> {
    protected WEApplication mWeApplication;
    @Override
    protected void ComponentInject() {
        mWeApplication = (WEApplication) getApplication();
        setupActivityComponent(mWeApplication.getAppComponent());
    }
	//提供AppComponent(提供所有的单例对象)给子类，进行Component依赖
    protected abstract void setupActivityComponent(AppComponent appComponent);
}

```

<a name="2.3"></a>
### 2.3 继承BaseFragment
> 让项目的基类**Fragment**继承**BaseFragment**,**BaseFragment**默认注入**Presenter**,所以如果要使用**Presenter**必须指定对应的范型,并且提供注入[**Presenter**](#2.4.4)所需要的[**Component**](#2.4.6)


```
public abstract class WEFragment<P extends BasePresenter> extends BaseFragment<P> {
    protected WEApplication mWeApplication;
    @Override
    protected void ComponentInject() {
        mWeApplication = (WEApplication)mActivity.getApplication();
        setupFragmentComponent(mWeApplication.getAppComponent());
    }

    //提供AppComponent(提供所有的单例对象)给子类，进行Component依赖
    protected abstract void setupFragmentComponent(AppComponent appComponent);
}

```

<a name="2.4"></a>
### 2.4 MVP实战
> 定义业务逻辑**MVP**,继承**MVP**各自的基类即可,这里可以稍微粗力度的定义**MVP**类,即无需每个**Fragment**和**Activity**(每个页面)都定义不同的**MVP**类,可以按照相同的业务逻辑使用一组**MVP**类

<a name="2.4.1"></a>
#### 2.4.1 Contract
> 这里根据`Google`官方的**MVP**项目,可以在**Contract**中定义**MVP**的接口,便于管理,此框架无需定义**Presenter**接口,所以**Contract**只定义**Model**和**View**的接口

```
public interface UserContract {
	//对于经常使用的关于UI的方法可以定义到BaseView中,如显示隐藏进度条,和显示文字消息
    interface View extends BaseView {
        void setAdapter(DefaultAdapter adapter);
        void startLoadMore();
        void endLoadMore();
    }
	//Model层定义接口,外部只需关心model返回的数据,无需关心内部细节,及是否使用缓存
    interface Model extends IModel{
        Observable<List<User>> getUsers(int lastIdQueried, boolean update);
    }
}

```
<a name="2.4.2"></a>
#### 2.4.2 View
> 一般让**Activity**或**Fragment**实现**Contract**中定义的**View**接口,供**Presenter**调用对应方法操作**UI**,**BaseActivity**默认注入**Presenter**,如想使用**Presenter**,必须指定**Presenter的范型**,和实现**setupActivityComponent**来提供**Presenter**需要的[**Component**](#2.4.6)和[**Module**](#2.4.5)

```
public class UserActivity extends WEActivity<UserPresenter> implements UserContract.View {

    @Override
    protected void setupActivityComponent(AppComponent appComponent) {
        DaggerUserComponent
                .builder()
                .appComponent(appComponent)
                .userModule(new UserModule(this))
                .build()
                .inject(this);

    }

    @Override
    protected View initView() {
        return LayoutInflater.from(this).inflate(R.layout.activity_user, null, false);
    }

    @Override
    protected void initData() {
       }
}
```

<a name="2.4.3"></a>
#### 2.4.3 Model
> **Model**实现**Contract**的**Model**接口,并且继承**BaseModel**,指定范型为,上面定义的[**ServiceManager**](#2.1.2)和[**CacheManager**](#2.1.3),然后通过两个**Manager**拿到需要的**Service**和**Cache**为**Presenter**提供需要的数据(是否使用缓存请自行选择)

```
@ActivityScope
public class UserModel extends BaseModel<ServiceManager,CacheManager> implements UserContract.Model{
    private CommonService mCommonService;
    private CommonCache mCommonCache;

    @Inject
    public UserModel(ServiceManager serviceManager, CacheManager cacheManager) {
        super(serviceManager, cacheManager);
        this.mCommonService = mServiceManager.getCommonService();
        this.mCommonCache = mCacheManager.getCommonCache();
    }
    
    @Override
    public Observable<List<User>> getUsers(int lastIdQueried, boolean update) {
    
    }
  
}

```

<a name="2.4.4"></a>
#### 2.4.4 Presenter
> **Presenter**在**MVP**中的大部分的作用为通过从**Model**层接口获取数据,在调用**View**层接口显示数据,首先实现**BasePresenter**,指定**Model**和**View**的范型,注意一定要指定**Contract**中定义的接口,**Presenter**需要的**Model**和**View**,都使用**Dagger2**注入,这样即解藕又方便测试,[怎么注入?](#2.4.2)

```
@ActivityScope
public class UserPresenter extends BasePresenter<UserContract.Model, UserContract.View> {

    @Inject
    public UserPresenter(UserContract.Model model, UserContract.View rootView) {
        super(model, rootView);
    }
    //这里定义业务方法,相应用户的交互
    public void requestUsers(final boolean pullToRefresh) {
    ｝
}
```

<a name="2.4.5"></a>
#### 2.4.5 MVP Module
> 这里的**Module**提供当前业务逻辑对应的**View**和**Model**接口([**Contract**](#2.4.1)中定义的接口)的实现类,**Model**需要[**AppComponent**](#2.1.1)中提供的[**ServiceManager**](#2.1.2)和[**CacheManager**](#2.1.3)来实现网络请求和缓存,所以需要通过[**Component**](#2.4.6)依赖**AppComponent**拿到这两个**Manager**

```
@Module
public class UserModule {
    private UserContract.View view;

	//构建UserModule时,将View的实现类传进来,这样就可以提供View的实现类给presenter
    public UserModule(UserContract.View view) {
        this.view = view;
    }

   
    @ActivityScope
    @Provides
    UserContract.View provideUserView(){
        return this.view;
    }

    @ActivityScope
    @Provides
    UserContract.Model provideUserModel(UserModel model){
        return model;
    }
}

```



<a name="2.4.6"></a>
#### 2.4.6 MVP Component
> 这里需要注意的是此**Component**必须依赖[**AppComponent**](#2.1.1),这样才能提供**Model**需要的[**ServiceManager**](#2.1.2)和[**CacheManager**](#2.1.3),提供inject()方法就能将[**Module**](2.4.5)及[**AppComponent**](#2.1.1)中提供的对象注入到对应的类中,inject()中的参数不能是接口,[怎么注入?](#2.4.2)

```
@ActivityScope
@Component(modules = UserModule.class,dependencies = AppComponent.class)
public interface UserComponent {
    void inject(UserActivity activity);
}

```

<a name="2.4.7"></a>
#### 2.4.7 Dagger Scope
>在上面的代码中**ActivityScope**大量出现在**Module**和**Component**中,**Dagger2**使用**Scope**限制每个**Module**中提供的对象的生命,**Dagger2**默认只提供一个`@Singleton`**Scope**即单例,本框架提供**@ActvityScope**和**@FragmentScope**,如有其他需求请自行实现,**Module**和**Component**定义相同的**Scope**后**Module**中提供的对象的生命周期会和**Component**中一样(即在**Component**生命周期内,如需使用到**Moudle**中提供的对象,只会调用一次@Provide注解的方法得到此对象)


<a name="2.4.8"></a>
#### 2.4.8 MVP总结
* 以后每个业务逻辑都重复构造这些类,只是换个名字而已,值得注意的是MVP刚开始用时确实会觉得平白无故多了很多类,非常繁琐麻烦,但是等页面代码逻辑越来多时,你会发现其中的好处,逻辑清晰,解耦,便于团队协作,测试容易,错误好定位,所以现在本框架提供[**Template**自动生成代码](http://www.jianshu.com/p/56cf17ab896d)解决这个痛点,让开发者更加愉快的使用本框架

<a name="3"></a>
## 3 功能使用

<a name="3.1"></a>
### 3.1 App全局配置信息(使用Dagger注入)
> **GlobeConfigModule**使用建造者模式将**App**的全局配置信息封装进**Module**(使用Dagger注入到需要配置信息的地方),可以配置**CacheFile**,**Interceptor**等,因为使用的是建造者模式所以如你有其他配置信息需要使用`Dagger`注入,直接就可以添加进**Builder**并且不会影响到其他地方

* 继承**ConfigModule**

```
public class GlobalConfiguration implements ConfigModule {
    @Override
    public void applyOptions(Context context, GlobeConfigModule.Builder builder) {
     //使用builder可以配置一些配置信息
    }

    @Override
    public void registerComponents(Context context, IRepositoryManager repositoryManager) {
     //使用repositoryManager可以注入一些服务
    }
```

* 在**AndroidManifest**声明该类

```
<application>
     <!--arms配置-->
     <meta-data
         android:name="me.jessyan.mvparms.demo.app.GlobalConfiguration"
         android:value="ConfigModule"/>
</application>

```

* 如需自定义一些配置信息,在GlobeConfigModule中加入即可

```
	//如需添加个Boolean字段提供给Log工具类,来判断是否打印Log
	@Module
	public class GlobeConfigModule {
            private Boolean isLog;
		
	    private GlobeConfigModule(Buidler buidler) {
                this.isLog = builder.isLog
	    }
	
	    public static Buidler buidler() {
                return new Buidler();
            }
       
	    public static final class Buidler {
		private Boolean isLog;
		
	        private Buidler() {}
			
			//1.给Builder中添加个方法接受isLog字段
		public Buidler isLog(Boolean isLog) {
	            this.isLog = isLog;
	            return this;
	        }
			
		public GlobeConfigModule build() {
	            return new GlobeConfigModule(this);
	        }	
	    }
	
		//2.使用@Provides,将isLog返回出去,供Dagger注入到Log工具类
	    @Singleton
	    @Provides
	    Boolean provideIsLog() {
	        return isLog;
	    }
	}

```


<a name="3.2"></a>
### 3.2 全局捕捉Http请求和响应
> 在[**全局配置类**](#3.1)中通过GlobeConfigModule.Builder.globeHttpHandler()方法传入**GlobeHttpHandler**

```
public class GlobalConfiguration implements ConfigModule {
    @Override
    public void applyOptions(Context context, GlobeConfigModule.Builder builder) {
        builder.globeHttpHandler(new GlobeHttpHandler() {// 这里可以提供一个全局处理Http请求和响应结果的处理类,
                    // 这里可以比客户端提前一步拿到服务器返回的结果,可以做一些操作,比如token超时,重新获取
                    @Override
                    public Response onHttpResultResponse(String httpResult, Interceptor.Chain chain, Response response) {
                        /* 这里可以先客户端一步拿到每一次http请求的结果,可以解析成json,做一些操作,如检测到token过期后
                           重新请求token,并重新执行请求 */
                        try {
                            if (!TextUtils.isEmpty(httpResult) && RequestInterceptor.isJson(response.body())) {
                                JSONArray array = new JSONArray(httpResult);
                                JSONObject object = (JSONObject) array.get(0);
                                String login = object.getString("login");
                                String avatar_url = object.getString("avatar_url");
                                Timber.w("Result ------> " + login + "    ||   Avatar_url------> " + avatar_url);
                            }

                        } catch (JSONException e) {
                            e.printStackTrace();
                            return response;
                        }


                     /* 这里如果发现token过期,可以先请求最新的token,然后在拿新的token放入request里去重新请求
                        注意在这个回调之前已经调用过proceed,所以这里必须自己去建立网络请求,如使用okhttp使用新的request去请求
                        create a new request and modify it accordingly using the new token
                        Request newRequest = chain.request().newBuilder().header("token", newToken)
                                             .build();

                        retry the request

                        response.body().close();
                        如果使用okhttp将新的请求,请求成功后,将返回的response  return出去即可
                        如果不需要返回新的结果,则直接把response参数返回出去 */

                        return response;
                    }

                    // 这里可以在请求服务器之前可以拿到request,做一些操作比如给request统一添加token或者header以及参数加密等操作
                    @Override
                    public Request onHttpRequestBefore(Interceptor.Chain chain, Request request) {
                        /* 如果需要再请求服务器之前做一些操作,则重新返回一个做过操作的的requeat如增加header,不做操作则直接返回request参数
                           return chain.request().newBuilder().header("token", tokenId)
                                  .build(); */
                        return request;
                    }
                });
    }
}

```

<a name="3.3"></a>
### 3.3 全局错误处理及发生错误时重新执行
> 如果需要使用**Rxjava**的全局错误处理,需在[**全局配置类**](#3.1)中通过GlobeConfigModule.Builder.responseErroListener()方法传入**ResponseErroListener**,并在每次使用**Rxjava**调用**subscribe**时,使用**ErrorHandleSubscriber**,并传入[**AppComponent**](#2.1.1)中提供的**RxErrorHandler**,此**Subscribe**,默认已经实现**OnError**方法,如想自定义可以重写**OnError**方法

```
public class GlobalConfiguration implements ConfigModule {
    @Override
    public void applyOptions(Context context, GlobeConfigModule.Builder builder) {
        builder.responseErroListener((context1, e) -> {
                    /* 用来提供处理所有错误的监听
                       rxjava必要要使用ErrorHandleSubscriber(默认实现Subscriber的onError方法),此监听才生效 */
                    Timber.w("------------>" + e.getMessage());
                    UiUtils.SnackbarText("net error");
                });
    }
}
```

* 在**Rxjava**中使用

```			
Observable
.just(1)
.retryWhen(new RetryWithDelay(3,2))//遇到错误时重试,第一个参数为重试几次,第二个参数为重试的间隔
.subscribe(new ErrorHandleSubscriber<Integer>(mErrorHandler) {
     @Override
     public void onNext(Integer Integer) {
 
     }
});
```


<a name="3.4"></a>
### 3.4 切换图片请求框架 
> 本框架默认使用`Glide`实现图片加载功能,使用**ImagerLoader**提供统一的接口,**ImagerLoader**使用策略模式和建造者模式,可以动态切换图片框架(比如说切换成`Picasso`),并且加载图片时传入的参数也可以随意扩展(loadImage方法在需要扩展参数时,也不需要改动,全部通过Builder扩展,比如你想让内部的图片加载框架,清除缓存你只需要定义个boolean字段,内部根据这个字段if|else,其他操作同理)

* 使用**ImageLoader**必须传入一个实现了**BaseImageLoaderStrategy**接口的图片加载实现类从而实现动态切换,所以首先要实现**BaseImageLoaderStrategy**,实现时必须指定一个继承自**ImageConfig**的实现类,使用建造者模式,可以储存一些信息,比如**URL**,
**ImageView**,**Placeholder**等,可以不断的扩展,供图片加载框架使用

```
public class PicassoImageLoaderStrategy implements BaseImageLoaderStrategy<PicassoImageConfig> {
	 @Override
    public void loadImage(Context ctx, PicassoImageConfig config) {
    Picasso.with(ctx)
    			.load(config.getUrl())
    			.into(config.getImageView());
    ｝
}
```

* 实现**ImageCofig**使用建造者模式

```
public class PicassoImageConfig extends ImageConfig{

    private PicassoImageConfig(Buidler builder) {
        this.url = builder.url;
        this.imageView = builder.imageView;
        this.placeholder = builder.placeholder;
        this.errorPic = builder.errorPic;
    }

    public static Buidler builder() {
        return new Buidler();
    }


    public static final class Buidler {
        private String url;
        private ImageView imageView;
        private int placeholder;
        protected int errorPic;

        private Buidler() {
        }

        public Buidler url(String url) {
            this.url = url;
            return this;
        }

        public Buidler placeholder(int placeholder) {
            this.placeholder = placeholder;
            return this;
        }

        public Buidler errorPic(int errorPic){
            this.errorPic = errorPic;
            return this;
        }

        public Buidler imagerView(ImageView imageView) {
            this.imageView = imageView;
            return this;
        }

        public PicassoImageConfig build() {
            if (url == null) throw new IllegalStateException("url is required");
            if (imageView == null) throw new IllegalStateException("imageview is required");
            return new PicassoImageConfig(this);
        }
    }
}
```

* 在**ImageLoader**构造时可以传入**PicassoImageLoaderStrategy**(),也可以通过**AppComponent**拿到**ImageLoader**对象后, **setLoadImgStrategy(new PicassoImageLoaderStrategy)** 替换之前的实现(默认使用`Glide`)

```
方法一 在ImageModule中返回PicassoImageLoaderStrategy
@Module
public class ImageModule {

    @Singleton
    @Provides
    public BaseImageLoaderStrategy provideImageLoaderStrategy() {
        return new PicassoImageLoaderStrategy();
    }

    @Singleton
    @Provides
    public ImageLoader provideImageLoader(BaseImageLoaderStrategy strategy) {
        return new ImageLoader(strategy);
    }
}

方法2 拿到AppComponent中的 ImagerLoader
mApplication
	.getAppComponent()
	.imageLoader()
	.setLoadImgStrategy(new PicassoImageLoaderStrategy());


使用方法

mApplication
	.getAppComponent()
	.imageLoader()
	.loadImage(mApplication, GlideImageConfig
                .builder()
                .url(data.getAvatarUrl())
                .imagerView(mAvater)
                .build());

```

<a name="3.5"></a>
### 3.5 AndroidEventBus Tag
>本框架使用`AndroidEventBus`实现事件总线,此框架使用注解标记目标方法,统一将Tag的常量写到**EventBusTag**接口中,便于管理,如果要在当前对象中使用`AndroidEventBus`请在需要使用的**Activity**,**Fragment**,**Presenter**中重写`useEventBus()`,返回**true**代表使用,默认返回**true**

<a name="3.6"></a>
### 3.6 AutoLayout组件
>本框架使用**AutoLayout**框架,实现控件自适应,此框架要让组件自适应,必须让它的父控件,重新测量,和重写**LayoutParams**,而官方只默认提供了三个**ViewGroup**,**AutoRelativeLayout**,**AutoLinearLayout**,**AutoFrameLayout**实现了这些操作,为了方便开发者使用,本框架提供了一些常用的**AutoLayout**组件,在框架的**widget**包下的**autolayout**包中,在`xml`中引用即可使子控件自适应,并且还提供一个
[Template(在最后面)](https://github.com/JessYanCoding/MVPArms/blob/master/MVP_generator_solution)用于生成自适应所需要的的Auto系列View,如需要使ScrollView的子控件自适应,使用此Template输入ScrollView,即可生成AutoScrollView,在`xml`中引用即可

<a name="3.7"></a>
### 3.7 自定义PopupWindow
> 框架提供一个建造者模式的自定义**PopupWindow**组件**CustomPopupWindow**,自己实现布局后就可以直接使用这个实现**PopupWindow**,使用建造者模式,随意扩展自定义参数

<a name="3.8"></a>
### 3.8 快速实现RecycleView
> 本框架提供**DefaultAdapter**和**BaseHolder**基类快速实现**Recycleview**.

* **BaseHolder**默认初始化了**ButterKnife**和**AutoLayout**,继承后不仅可以直接注入**View**,布局还可以自适应屏幕
* **RecycleView**默认是不提供**Item**的点击事件的,使用**DefaultAdapter**调用**setOnItemClickListener**可以实现**Item**的点击事件

<a name="3.9"></a>
### 3.9 权限管理(适配Android6.0权限管理)
> 本框架使用[RxPermissions](https://github.com/tbruyelle/RxPermissions)用于权限管理(适配android6.0),并提供PermissionUtil工具类一行代码实现权限请求.[适配Android6.0权限管理详解](http://www.jianshu.com/p/a51593817825)

```
PermissionUtil.launchCamera(new RequestPermission() {
            @Override
            public void onRequestPermissionSuccess() {
                launchCapture();//请求权限成功后做一些操作
            }
        }, mRxPermissions, mRootView, mErrorHandler);
```

<a name="3.10"></a>
### 3.10 Gradle配置启动DeBug模式
> 在主项目(app)的build.gradle中配置是否开启打印**Log**或则是否使用`LeakCanary`,等调试工具

* 在build.gradle中配置


```
android {

    buildTypes {

        debug {
        //这两个变量是自定义的,自己也可以自定义字段,他会默认配置到BuildConfig中,app中可以根据这些字段执行一些操作
            buildConfigField "boolean", "LOG_DEBUG", "true"
            buildConfigField "boolean", "USE_CANARY", "true"
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }

        release {
            buildConfigField "boolean", "LOG_DEBUG", "false"
            buildConfigField "boolean", "USE_CANARY", "false"
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
    
```

*  在代码中使用(比如在application中做一些初始化设置)

```
public class WEApplication extends BaseApplication {

@Override
    public void onCreate() {
		if (BuildConfig.LOG_DEBUG) {//Timber日志打印
		            Timber.plant(new Timber.DebugTree());
		        }
		if (BuildConfig.USE_CANARY) {//leakCanary内存泄露检查
		            LeakCanary.install(this);
		        }
     } 
}

```
<a name="3.11"></a>
### 3.11 AppManager(管理所有的Activity)
> **AppManager**用于管理所有的Activity,内部持有一个含有所有存活的Activity(未调用onDestroy)的List,和一个当前在最前端的Activity(未调用onPause),**AppManager**封装有多种方法,可以很方便的对它们进行操作,也可以在未持有**AppManager**的情况下,通过`EventBus`远程遥控它的所有方法,这样我们可以在整个**app**的任何地方对任何Activity进行全局操作,比如在**app**请求网络超时时让最前端的Activity显示连接超时的交互页面(这个逻辑不用写到当前请求的Activity里,可以在一个单例类里做全局的统一操作,因为可以随时通过**AppManager**拿到当前的Activity)


* 远程遥控通过`EventBus`post **Message**实现,通过不同的what区分不同的方法和**Handler**同理,可以根据自己的需求适当的在**AppManager**中添加对应的方法

```
   /**
     * 通过eventbus post事件,远程遥控执行对应方法
     */
    @Subscriber(tag = APPMANAGER_MESSAGE, mode = ThreadMode.MAIN)
    public void onReceive(Message message) {
        switch (message.what) {
            case START_ACTIVITY:
                dispatchStart(message);
                break;
            case SHOW_SNACKBAR:
                showSnackbar((String) message.obj, message.arg1 == 0 ? false : true);
                break;
            case KILL_ALL:
                killAll();
                break;
            case APP_EXIT:
                AppExit();
                break;
        }
    }
```