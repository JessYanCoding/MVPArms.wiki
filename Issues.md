#### 在这里陈列的内容是 **Arms** 框架的常见 **Issues** 以及解决方案，如果在这里没找到您需要的答案，不妨前往 [历史 Issues ](https://github.com/JessYanCoding/MVPArms/issues?q=is%3Aissue+is%3Aclosed) 碰碰运气

<a name="1"></a>        
1.**Dagger** 前缀的类为 **Dagger2** 使用 **Apt** 自动生成的,如果缺失的话,先把报错的部分注释掉,然后编译下项目,**Dagger** 前缀的类就自动生成了,这个时候打开注释就可以了, [更多 Dagger 注入的常见问题](https://github.com/JessYanCoding/MVPArms/issues/189), 具体用法请参照 **Dagger2** 的 [官方文档](https://google.github.io/dagger/).

<a name="2"></a>   
2. **Github** 仓库的最新代码会领先于 **Jcenter** 远程库,具有下一个版本的新特性,所以会发现在 **Github** 仓库里最新的 **Demo** 上使用最新的远程库版本,会出现版本不兼容的情况,这时请进入 [这里](https://github.com/JessYanCoding/MVPArms/releases) 查看对应的版本并下载下来删除 **arms Module** 后,将 **Demo** 依赖对应版本的远程库即可使用,也可以直接使用 **git checkout (对应版本号, 如 v2.2.0)** 切换到对应版本的 **Release** 代码, **直接使用 [Module 模板](https://github.com/JessYanCoding/MVPArms-Module-Template) 生成的代码将不会出现此类问题**.

<a name="3"></a>
3. 在 **Android 4.4** 或以下版本如果突然出现 **java.lang.NoClassDefFoundError** 错误, 或者 **java.lang.ClassNotFoundException** 异常, 以及无缘无故提示 **Unable to find ConfigModule** 异常, 请根据这个 [解决方案](https://m.haomeiwen.com/subject/iiyadxtx.html) 处理, 也可以尝试下这个比较 [简便的方式](https://www.apkdv.com/android-5-the-latest-solution-to-subcontract.html).  

如果在 **Android 5.0** 或以上版本出现以上问题, 请在接入 **com.android.support:multidex:x.y.z** 后, 在当前 **Module** 的 **build.gradle** 中加入以下代码:
   ```gradle
   dexOptions {
        javaMaxHeapSize "4g"
        jumboMode = true
        preDexLibraries = false
        additionalParameters = [
                '--multi-dex',//多分包
                '--set-max-idx-number=60000'//每个包内方法数上限
        ]
    }
   ```

<a name="4"></a>
4. **Arms** 为什么建议使用 [AndroidEventBus](https://github.com/hehonghui/AndroidEventBus) 
 而不是 **greenrobot** 的 [EventBus](https://github.com/greenrobot/EventBus) ,请看这里 [我的回答](https://github.com/hehonghui/AndroidEventBus/issues/49), **AndroidEventBus** 在 [组件化](https://github.com/JessYanCoding/ArmsComponent/blob/master/CommonSDK/src/main/java/me/jessyan/armscomponent/commonsdk/core/EventBusHub.java) 中也更容易定位和管理事件, 但 **Arms** 可以同时支持 AndroidEventBus 和 greenbot 的 EventBus, 您可以根据自己的需求自行选择使用哪个框架.

<a name="5"></a>
5. 第一次启动 **app** 时,冷启动会白屏很久,这并不是因为本框架导致的,是因为 **Instant Run** 在 **Debug** 模式下会在第一次启动时部署一些资源,如果签名打 **Release** 安装包则不会出现冷启动很慢的情况,所以不用担心影响用户体验.

<a name="6"></a>
6. 在启动 **app** 时报如下错误: `Unable to instantiate application com.android.tools.fd.runtime.BootstrapApplication`,请将 **Instant Run** 关闭即可.

<a name="7"></a>
7. 当依赖 **Espresso** 遭遇 `Conflict with dependency 'com.google.code.findbugs:jsr305'` 错误时,请将以下代码加入到当前 **Module** 的 **build.gradle** 中:

 ```java
dependencies {
   androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2') {
      exclude module: 'jsr305'
   }
}
 ```

<a name="8"></a>
8. **Butterknife** 找不到控件,报空指针异常,请将以下代码加入到当前 **Module** 的 **build.gradle** 中:

```java
dependencies {
   annotationProcessor 'com.jakewharton:butterknife-compiler:x.y.z'
}
```

<a name="9"></a>
9. 本框架 **master** 分支使用的是 **Rxjava2**, **rx1** 分支使用的是 **Rxjava1**, **rx1** 分支已停止维护, 建议使用 **master** 分支, 也就是 **2.x.x** 版本.

<a name="10"></a>
10. 对于逻辑简单的页面可以不使用 **Presenter**,直接在 **Activity** 或 **Fragment** 中处理逻辑,不给 **Activity** 或 **Fragment** 指定 **Presenter** 的范型即不使用 **Presenter**,在 **Presenter** 中如果不需要处理数据,可以不提供
 **Model**(**BasePresenter** 有一个只需要 **View** 的构造方法).

<a name="11"></a>
11. **Presenter** 和 **Model** 都可以无限制的 [复用](#14), 所以 **MVP** 的划分不需要太细粒度, 稍微粗粒度一点, 即不需要每个 **Activity** 或
 **Fragment** 都给他划分一套 **MVP**, 可以几个 **Activity** 或 **Fragment** 使用同一个 **Presenter**(使用同一个类不是同一个对象, 这个 **Presenter** 含有可以共用的逻辑), 也可一个 **Activity** 或 **Fragment** 根据不同的需求持有多个不同类型的 **Presenter** 对象, **Model** 层同理, 这样灵活使用, 不仅延续了 **MVP** 的优点使项目低耦合易维护, 也缓解了 **MVP** 的缺点使项目减少了很多类和接口,但是怎么划分, 怎么掌握这个粒度, 就需要一定的经验, 这才是 **MVP** 的精髓.

<a name="12"></a>
12. [框架中的 **Presenter** 怎么注入的? 注入对象的来源?](https://github.com/JessYanCoding/MVPArms/issues/173)

<a name="13"></a>
13. [框架中 **ButterKnife** 的绑定.](https://github.com/JessYanCoding/MVPArms/issues/174)

<a name="14"></a>
14. [如何复用 **Presenter**? (一个 **View** 对应多个 **Presenter**)](https://github.com/JessYanCoding/MVPArms/issues/181)

<a name="15"></a>
15. [框架中如何集成 **Tinker**?](https://github.com/JessYanCoding/MVPArms/issues/129)

<a name="16"></a>
16. [**RxCache** 出现 `java.lang.ClassCastException: com.google.gson.internal.LinkedTreeMap` 异常?](https://github.com/VictorAlbertos/RxCache/issues/73)

<a name="17"></a>
17. [框架是怎么在不继承 **RxAppCompatActivity** 的情况下完成 **RxLifecycle** 的绑定的?](https://github.com/JessYanCoding/MVPArms/issues/177)

<a name="18"></a>
18. [在 **Fragment** 中, **RxLifecycle** 因未正常工作, 导致 **mRootView** 在 **doFinally** 时为 **null** 抛出空指针](https://blog.csdn.net/castledrv/article/details/79796808)

<a name="19"></a>
19. [如何将旧项目从 **AndroidAutoLayout** 迁移至 **AndroidAutoSize**](https://github.com/JessYanCoding/AndroidAutoSize/issues/90)

<a name="20"></a>
20. 框架不提供静态的全局 **Context**, 如果有这个需求, 请自行在 **AppLifecyclesImpl** 或 **GlobalConfiguration** 中新建静态方法, 两个类里面的大部分方法都能拿到 **Context**, 使用静态方法将 **Context return** 出去即可, 也可以自定义 **Application**