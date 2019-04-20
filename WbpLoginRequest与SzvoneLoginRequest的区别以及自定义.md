## 为什么会存在两个LoginRequest
因为在[这里](https://github.com/echisan/wbp4j/wiki)提到过，在之前的版本中存在一个致命的问题，那就是在服务器上登陆需要验证码。所以该登陆方法也就是`WbpLoginRequest`为什么还会存在，因为我在重构的时候并没有想到这个问题2333，所以就直接写出来的，然后在测试的时候果然还是会提示需要验证码，本来打算研究下怎么去输入那个验证码，但是后来放弃了。

然后我就到github上看到很多`php`版本的都可以用，于是参考了`Szvone`的项目，于是有了`SzvoneLoginRequest`这个子类。   
可以看到以下图，会发现存在两个登陆的类。    
![image](https://user-images.githubusercontent.com/38010908/56453980-b0834c00-637c-11e9-94b0-8f739bfd8643.png)

但是为什么同时存在两个登陆的类，而不吧`WbpLoginRequest`删掉，~~当然是我自己辛辛苦苦写的类怎么可能删掉啦~~ 开玩笑的哈哈哈，因为也存在各自的优势以及问题。

## WbpLoginRequest
先说说这个我比较熟悉的类，虽然这个类的方法不能再服务器上登陆，但是该方法的传输的参数，即登陆的参数的密码是经过RSA加密的，而另外一个是明文传输的，如果你的需求是不需要部署到服务器，仅在本地调用即可得话，推荐还是使用本类，比如写一个`intellij idea`的插件[markdown-image-kit](https://github.com/dong4j/markdown-image-kit)。因为是通过首页登陆的抓包找到的登陆方式，其优势有两点，一是接口是一个稳定的登陆接口，二是密码通过加密。

## SzvoneLoginRequest
这个类是后续添加的，得益于此项目良好的设计（夸一波自己先哈哈哈），不需要修改任何内部的逻辑，仅需要继承`AbstractLoginRequest`类实现`void login() throws LoginFailedException;`接口即可。
这个类是参考[szvone-imgApi](https://github.com/szvone/imgApi)项目的登陆方案的，所以这样命名了。

本类可以再服务器上登陆，但是密码是明文传输的，这是此方案中的一个问题。

## 自定义LoginRequest

如果你发现了更好的登陆方案，可以自己定义一个类，继承`AbstractLoginRequest`就好了。    
因为在设计的时候，本库即是提供者也是调用者，跟调用者使用同一套api，所以题外话，本库的所有方案都可以被重写或自定义。
后续会告诉你如果将自定义的类替换掉默认的

> 如果你有这需求，但这个说明仍然未写出来，请联系我，或者查看`UploadRequestBuilder`源代码
