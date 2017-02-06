1. Dagger前缀的类为Dagger2使用apt自动生成的如果缺少的话,先把报错的部分注释掉,然后编译下项目,Dagger前缀的类就自动生成了,这个时候打开注释就可以了,具体用法请参照dagger2的文档.

2. 第一次启动app时,冷启动会白屏很久,这并不是因为本框架导致的,是因为Instant run在Debug模式下会在第一次启动时部署一些资源,如果签名打Release安装包则不会出现冷启动很慢的情况,所以不用担心影响用户体验.

3. 如果你将WEApplication重命名,在启动app时报如下错误: Unable to instantiate application com.android.tools.fd.runtime.BootstrapApplication,请将instant run 关闭即可.

4. 如果你想使用`Rxjava2`你大可以自己引用,这个框架使用到的的绝大多数三方库都提供有`Rxjava2`的分支,因为我作为一个通用框架,不能保证所有人都会使用`Rxjava2`并且我也只是在`Demo`中一小部分使用了`Rxjava`,所以我暂时不会提供支持`Rxjava2`,因为你是否使用`Rxjava`,以及使用哪个版本,都与我的框架主体没任何关系,起不到任何影响

5. 对于逻辑简单的页面可以不使用Presenter,直接在Activity或Fragment中处理逻辑,不给Activity或Fragment指定Presenter的范型即不使用Presenter