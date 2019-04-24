## 1. 问题
在 AppHost.framework【注1】（以下简称 AppHost） 的编码中，需要处理很多预先导入到 webview 里的 js 文件，有一些不关键功能是用 .js 的文件读到内存的，还有一些比较短小的 js 源码，如；
```JavaScript
          (function(e){
                e.setAttribute('src','%@');
                document.getElementsByTagName('body')[0].appendChild(e);
            })(document.createElement('script'));
```
要写到代码里和 objc 代码一起。还有，在 AppHost 里，有个 ah_doc  模块，在编写注释时，需要输出完整的 js 代码，如
```JavaScript
window.appHost.invoke('startNewPage', { 'url': 'http://you.163.com/','title': 'title',
    'type': "push",
    'backPageParameter': {
        'url': 'http://qian.163.com',
        'title': 'title',
        'type': 'push'
    }
})
```
这个字符串里包含了大量的单引号、双引号，而且为了保持可读性、维护性，需要多行输出。

这是非常典型的问题，传统的多行字符串声明有没有方法很好的解决？
## 2.常见多行声明方式
1. 利用@""包裹起来，换行
```objective-c
NSString *a = @"[AppHost] "
    @"It is called \"jsbridge\"."
    @"like window.ah('ready') = function(){};"
    @"fail to inject javascript";
```
2. 利用""包裹起来，换行
```objective-c
NSString *b = @"[AppHost] "
    "It is called \"jsbridge\"."
    "like window.ah('ready') = function(){};"
    "fail to inject javascript";
```
3. 最最常见的 \ 号分隔，保留缩进（**注意观察截图里的 linenum 和代码的距离**）
![\分隔符，保留缩进](https://upload-images.jianshu.io/upload_images/277783-181602367d36a40b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

3. 最最常见的 \ 号分隔，不保留缩进（**注意观察截图里的 linenum 和代码的距离**）
![\分隔符，不保留缩进](https://upload-images.jianshu.io/upload_images/277783-e3309df3533cf81f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
4. 非多行
```objective-c
NSString *d = @"[AppHost] It is called \"jsbridge\".like window.ah('ready') = function(){};fail to inject javascript";
```
**输出结果**
![结果](https://upload-images.jianshu.io/upload_images/277783-ad5cceb9bd3c3919.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

可见，对于 a\b\c1\d 变量的值而言等价的。对 c，有个陷阱：**实际上获得的字符串是包含编辑器缩进**。我们现在基本都会让编辑器自动缩进代码，所以容易出错。

上面 4 种写法，都需要处理字符`"` 引号嵌套的问题，或者需要手动加 `"` 号，或手动写 `\`  号，要么一行损失掉可读性。
作者一般用 d 方法：在 `vscode` 里写好 JavaScript 代码，放在 `sublime text` 里 先`replace("\"","\\\"")`，然后`command+j` 合并行，再贴到`Xcode` 里。直到我发现无意中创建的一个宏完美的解决了这个问题。
```objective-c
ah_doc_code(window.appHost.invoke('startNewPage', { 'url': 'http://you.163.com/','title': 'title',
    'type': "push",
    'backPageParameter': {
        'url': 'http://qian.163.com',
        'title': 'title',
        'type': 'push'
    }
}))
```
####优点
1. 多行，保存源码中的缩进和换行
2. 单双引号混排，不需要转义
3. 使用简单，只需要包含在对`()`中,甚至都不需要外层加双引号、#号（NSString）
4. 神似 ruby 中的多行字符串声明（以下代码是 AppHost 里生成自动测试用例的片段）![ ruby 中的多行字符串](https://upload-images.jianshu.io/upload_images/277783-9ee067ac99b6a7f8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
## 3. 那个宏 lei 了
```objective-c
#define ah_ml(str) @#str
```
🍄简单的令人发指。用例：
```objective-c
result = [NSString stringWithFormat:ah_ml((function(e){
                e.setAttribute("src",'%@');
                document.getElementsByTagName('body')[0].appendChild(e);
            })(document.createElement('script'));), urlToRequest.absoluteString];
```
查看预处理的代码，代码`e.setAttribute("src",'%@');`里的引号自动转义。
```objective-c
result = [NSString stringWithFormat:@"(function(e){ e.setAttribute(\"src\",'%@'); document.getElementsByTagName('body')[0].appendChild(e); })(document.createElement('script'));", urlToRequest.absoluteString];
```
完美呈现。