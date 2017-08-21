1. Dagger前缀的类为Dagger2使用apt自动生成的如果缺少的话,先把报错的部分注释掉,然后编译下项目,Dagger前缀的类就自动生成了,这个时候打开注释就可以了,具体用法请参照dagger2的文档.

2. **MVPArms** 为什么使用 [AndroidEventBus](https://github.com/hehonghui/AndroidEventBus) 
 而不是 **greenrobot** 的 [EventBus](https://github.com/greenrobot/EventBus) ,请看这里 [我的回答](https://github.com/hehonghui/AndroidEventBus/issues/49)

3. 第一次启动app时,冷启动会白屏很久,这并不是因为本框架导致的,是因为Instant run在Debug模式下会在第一次启动时部署一些资源,如果签名打Release安装包则不会出现冷启动很慢的情况,所以不用担心影响用户体验.

4. 如果你将WEApplication重命名,在启动app时报如下错误: Unable to instantiate application com.android.tools.fd.runtime.BootstrapApplication,请将instant run 关闭即可.

5. 当依赖 **Espresso** 遭遇 `Conflict with dependency 'com.google.code.findbugs:jsr305'` 错误时,请将以下代码加入到当前 **Module** 的 **build.gradle** 中:

 ```java
dependencies {
   androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2') {
      exclude module: 'jsr305'
   }
}
 ```

6. **Butterknife** 找不到控件,报空指针异常,请将以下代码加入到当前 **Module** 的 **build.gradle** 中:

```java
dependencies {
   annotationProcessor 'com.jakewharton:butterknife-compiler:8.6.0'
}
```

7. 本框架 `master` 分支使用的是 **Rxjava2** ,`rx1` 分支使用的是 **Rxjava1** , `rx1` 分支停止维护,建议使用 `master` 分支,也就是 `2.x.x` 版本


8. 对于逻辑简单的页面可以不使用Presenter,直接在Activity或Fragment中处理逻辑,不给Activity或Fragment指定Presenter的范型即不使用Presenter,在Presenter中如果不需要处理数据,可以不提供Model(BasePresenter有一个只需要View的构造方法).

9. Presenter和Model都可以无限制的重用,所以MVP的划分不需要太细粒度,稍微粗粒度一点,即不需要每个Activity或Fragment都给他划分一套MVP,可以几个Activity或Fragment使用同一个Presenter(使用同一个类不是同一个对象,这个Presenter含有可以共用的逻辑),也可一个Activity或Fragment根据不同的需求持有多个不同类型的Presenter对象,Model层同理,这样灵活使用,不仅延续了MVP的优点使项目低耦合易维护,也缓解了MVP的缺点使项目减少了很多类和接口,但是怎么划分,怎么掌握这个粒度,就需要一定的经验,这才是MVP的精髓.