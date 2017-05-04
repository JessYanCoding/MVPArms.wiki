1. Dagger前缀的类为Dagger2使用apt自动生成的如果缺少的话,先把报错的部分注释掉,然后编译下项目,Dagger前缀的类就自动生成了,这个时候打开注释就可以了,具体用法请参照dagger2的文档.

2. 第一次启动app时,冷启动会白屏很久,这并不是因为本框架导致的,是因为Instant run在Debug模式下会在第一次启动时部署一些资源,如果签名打Release安装包则不会出现冷启动很慢的情况,所以不用担心影响用户体验.

3. 如果你将WEApplication重命名,在启动app时报如下错误: Unable to instantiate application com.android.tools.fd.runtime.BootstrapApplication,请将instant run 关闭即可.

4. 当依赖 **Espresso** 遭遇 `Conflict with dependency 'com.google.code.findbugs:jsr305'` 错误时,请使用如下代码:

 ```
 androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2') {
  exclude group: 'com.google.code.findbugs'
 }

 ```

5. 本框架已有一个[**rx2**](https://github.com/JessYanCoding/MVPArms/tree/rx2)分支,提供 **Rxjava2** 版本,由 `xiaobailong24` 提供维护,后续会将 **master** 分支直接升到 **Rxjava2** 版本.

6. 对于逻辑简单的页面可以不使用Presenter,直接在Activity或Fragment中处理逻辑,不给Activity或Fragment指定Presenter的范型即不使用Presenter,在Presenter中如果不需要处理数据,可以不提供Model(BasePresenter有一个只需要View的构造方法).

7. Presenter和Model都可以无限制的重用,所以MVP的划分不需要太细粒度,稍微粗粒度一点,即不需要每个Activity或Fragment都给他划分一套MVP,可以几个Activity或Fragment使用同一个Presenter(使用同一个类不是同一个对象,这个Presenter含有可以共用的逻辑),也可一个Activity或Fragment根据不同的需求持有多个不同类型的Presenter对象,Model层同理,这样灵活使用,不仅延续了MVP的优点使项目低耦合易维护,也缓解了MVP的缺点使项目减少了很多类和接口,但是怎么划分,怎么掌握这个粒度,就需要一定的经验,这才是MVP的精髓.