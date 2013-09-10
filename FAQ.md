**1. 一定要本地PHP环境么？**

一般来说你有两种搭配模式可以选择：

- 本地+Github/Gitcafe/SAE：在本地搭建好程序，生成好网站后将所有静态页面上传到Github Page/Gitcafe Page/SAE中
- 虚拟主机/VPS：将程序上传到主机中，每次写好的文章上传到相应目录后运行程序生成网站

所以本地PHP环境不是必须，你也可以选择支持PHP的虚拟主机/VPS。

**2. 更新文章刷新没有反应？**

多刷新几次或清空缓存试试。

**3. 如何更新文章？文章支持什么格式？**

在config.php中定义了你的文章需要上传的文件夹，默认是md文件夹。将写好的文章上传到md文件夹，然后访问index.php即可更新网站。

目前程序支持解析.md, .txt, .html, .htm等文本类型格式文件（即用记事本能打开的类型）。

**4. 如何增加评论功能？**

在config.php中定义了一个$comment变量，将社会化评论代码添加到其中即可。例如：

    //社会化评论代码{请放在两个EOD之间}
    $comment = <<<EOD
    <!-- Duoshuo Comment BEGIN -->
        <div class="ds-thread"></div>
        <script type="text/javascript">
        var duoshuoQuery = {short_name:"abc"};
        (function() {
            var ds = document.createElement('script');
            ds.type = 'text/javascript';ds.async = true;
            ds.src = 'http://static.duoshuo.com/embed.js';
            ds.charset = 'UTF-8';
            (document.getElementsByTagName('head')[0] 
            || document.getElementsByTagName('body')[0]).appendChild(ds);
        })();
        </script>
    <!-- Duoshuo Comment END -->
    EOD;

**5. 如何增加搜索功能？**

[为网站添加搜索功能](http://lizheming.gitcafe.com/post/google-search-for-your-blog.html)

**6. 如何更换主题？**

config.php文件中定义了你当前主题的文件夹，默认是default。将你下载好的主题放置到tmp文件夹下，修改config.php中的主题文件夹定义代码后既可实现更换主题。

**7. 首页支持自定义输出么？**

程序支持非全文输出，即部分输出。在撰写文章时，在想要输出的文字后面添加<!--more-->程序将在首页不输出其之后的文字，并添加一个全文链接。

**8. 为什么生成的页面乱码？**

这种情况有两种原因：

- 你的主题没有定义页面代码，在header.html的`<head>`和`</head>`添加`<meta charset="utf-8" />`即可解决

- 你的文章文件的编码类型非utf-8（使用Windows自带的记事本撰写文章会碰到这种情况）