V 4.1
 - 增加文章自定义链变量
 - 增加插件激活配置
 - 增加修改一系列接口
 - 增强非UTF-8支持
 - 移除程序一些功能并改成插件
 - 修复各种BUG

V 4.0
  - 再一次重写了代码，增加了插件机制，将一些功能以插件的方法实现，程序本身只保留基本功能。最后感谢Pico，没有这款程序，就没有PMBlog的插件系统。

V 3.4
  - 导航页存储位置更改，由之前直接存储在根目录下改为存储在"page/{{paginator.page}}中。同时新增两个变量{{paginator.prefix_url}}和{{paginator.page_url}}

V 3.3
  - 新增post.opening, post.read_more, post.custom三个变量
  - 新增自定义POST/PAGE文件存储位置
  - 新增日志子文件夹读取功能
  - 新增POST支持自定义模板功能
  - 修复TWIG模板无法加载库文件的错误
  - 修复多个#无法识别H1标签作为标题的问题

V 3.2
  - add paginator varable in the template for display page vigation

V 3.1
  - you can use post.cover in the template for display a post's cover