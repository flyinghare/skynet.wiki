在[云风](https://github.com/cloudwu)的 [skynet](https://github.com/cloudwu/skynet) 上增加解析 html 文件中的 lua 脚本的功能。

# 说明 
在 http 服务读取 html 文件内容后，调用 httpd.parse_htmlua(htmlua) 函数进行解析，内容返回给 浏览器。  

使用形如 <? _lua代码_ ?> 的标签在 html 中嵌入 lua ，功能和用法类似 php ，asp 之类的web服务器脚本。  
嵌入脚本用法说明：   
1、用内置的 echo() 输入字符串到 html 内容。  
2、lua代码块之外的内容也受 lua 脚本的逻辑控制，例如，下面的代码将在浏览器上产生 10 行字  
    ![](https://cloud.githubusercontent.com/assets/959154/20489364/4f999d50-b045-11e6-8409-23b14ecf0948.png)    
3、嵌入的 lua 脚本和web服务有相同的环境，和普通的服务器代码没有区别，比如可以收发消息， call 其他服务等。  
# 示例  
文件 ./examples/index.html 是一个包含 lua 脚本的 html 文件例子,内容如下：
    ![](https://cloud.githubusercontent.com/assets/959154/20489231/d1969c78-b044-11e6-85da-757d3ba0ba6a.png)
  
examples 下的服务 simple_htmlua.lua 是一个支持解析该脚本的服务。在代码中加入  skynet.newservice("simple_htmlua") 启动，端口为 8001；  
在浏览器中输入： http://127.0.0.1:8001/index.html 会显示该文件解析结果：

![测试页面效果](https://cloud.githubusercontent.com/assets/959154/20486967/9dd122d0-b03c-11e6-8ed4-4f7b04867886.png)