Welcome to the LHA.github.io wiki!

##  目的
交流学习的空间

## 注意事项
#### 如何提交
先是通过Git的方式clone地址https://github.com/lunghealthbiotech/LHA.github.io.git

#### 如何发起pull request
*  [github 如何创建 pull 请求](https://github.com/waylau/github-help/blob/master/Creating%20a%20pull%20request%20%E5%88%9B%E5%BB%BA%20pull%20%E8%AF%B7%E6%B1%82.md)   

* [github的pull request是指什么意思？](https://www.zhihu.com/question/21682976)  
     
* [利用WebStorm来管理你的Github](http://www.mrfangge.com/how-to-use-webstorm-to-manage-your-github/)    
     
* [使用webstorm上传代码到github](http://www.jianshu.com/p/752613f4b1c9)    
     
* [Git本地项目上传 &amp; SourceTree &amp; GitHub 简单使用 ](http://www.blogs8.cn/posts/Au2te07)    
    
* [GUI for git|SourceTree|入门基础 ](http://www.jianshu.com/p/be9f0484af9d)   
    
* [SourceTree 使用](http://blog.sina.com.cn/s/blog_a3c770670102uywk.html)  

#### 提交之后：
提交之后等合并到仓库之后，为了保证是最新版，还需要进行一次本地与远程仓库的手动更新。

* [github同步fork别人的项目到自己的仓库](https://segmentfault.com/a/1190000003703918)

#### 提交的注意点

- 内容必须超过当前显示器一屏。
- 文章最好是近期当月发表文章，如果经典文章，可以适当放宽限制。
- 确定文章质量方法：快速的阅读头、中、尾三部分，如果论点明确，论据充分可直接推送。比如：

    - [【前端应聘要准备些什么样子的作品？】](http://www.cnblogs.com/jikey/p/4922595.html)，前面提出文章背景，中间列举论据，最后得出结论。这是一般文章的大体结构。
    - 也有的是平铺式的，结构简单，目录清晰，看起来一目了然。[【我的产品观】开发wangEditor一年总结](http://www.cnblogs.com/wangfupeng1988/p/4931999.html)
    - 也有的是以反问的形式做为标题，然后以背景开发，以论据为主题：[【如何做好一名实习生】](http://www.cnblogs.com/hustskyking/p/how-to-be-an-excellent-intern.html)
    - 有的纯技术文章或者没有注重任何的形式，就是以一系列的问题集合做为主体。这种内容只要超过一屏也是可以的，比如：[【你应该知道的JavaScript】](http://youbookee.com/2016/08/30/js-you-should-know/)
- 文案排版最好能遵循[[文案排版规范][coding-copy-writing]]()（此规范来自 CODING 最佳实践）。
- 提交时务必注意，有一个清晰的 `commit` 信息（注明提交的内容，修改了什么或者更新了什么），方便代码的整体维护。详见[Git提交的正确姿势：Commit message 和 Change log 编写指南](https://mp.weixin.qq.com/s?__biz=MzA4MjU5NTY0NA==&mid=401840568&idx=1&sn=051879b73f32ab7bcbcfc2e3cdd85f07&scene=1&srcid=0107l8avY4frKW3kfhaIUoNY&key=41ecb04b0511100344d280ce4225cc8c4d97599af475ef134186f7df3a7b8ace7e0e2eebc59d96ca00d6c9abf1ebf9e2&ascene=0&uin=MjAyNzY1NTU%3D&devicetype=iMac+MacBookPro12%2C1+OSX+OSX+10.11.2+build(15C50)&version=11020201&pass_ticket=ymbjwf7oU6CeUuxBIkhi0U6TOA5EP5ZWHXbpm6NVy%2FY%3D)
```bash
# 正确的做法
$ git commit -m "update:添加了月报的 url "
# 错误的做法
$ git commit -m "update"
```
