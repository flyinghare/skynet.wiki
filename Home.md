对[云风](https://github.com/cloudwu)的 [skynet](https://github.com/cloudwu/skynet) 增加自己想要的功能。

# 说明 
在 http 服务读取 html 文件内容后，调用 httpd.parse_htmlua(htmlua) 函数进行解析，内容返回给 浏览器。

# 示例
examples 中已经实现了一个例子：simple_htmlua.lua ，用 skynet.newservice("simple_htmlua") 启动后，会开启 8001 端口；

在浏览器中输入： http://127.0.0.1:8001/ ，显示如下结果：

