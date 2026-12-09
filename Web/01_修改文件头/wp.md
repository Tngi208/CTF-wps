来源：ctf2

题目：案例分析

用到工具：Hackbar

打开靶机：
<img width="3493" height="2094" alt="image" src="https://github.com/user-attachments/assets/69396bf5-0890-40c3-9158-3377fb01d179" />
页面没有任何提示
只能打开F12检查代码
发现有secret子目录
<img width="3881" height="2169" alt="image" src="https://github.com/user-attachments/assets/7d5538ce-9d18-4a51-9e4b-34ad487a9ee4" />
在url补充路径，打开新页面
提示referer不对
<img width="4096" height="3072" alt="image" src="https://github.com/user-attachments/assets/25def41a-8bdc-49c4-bde4-e5d75e8aa2ac" />
修改后，提示user-agent不对
<img width="4096" height="3072" alt="image" src="https://github.com/user-attachments/assets/5d3dee5c-2325-4e06-877f-65e171b63f1e" />
再修改，提示要本地访问
<img width="4038" height="2346" alt="image" src="https://github.com/user-attachments/assets/a0091609-29e0-4e18-b06b-35c9642f0736" />

//卡点：不知道本地访问需要什么ip
//经过搜索得知通用语法为
X-Forwarded-For:127.0.0.1

在hackbar添加请求头
得到flag

<img width="4096" height="3072" alt="8b3a85999c08c3f20d3099106d62ef8d" src="https://github.com/user-attachments/assets/d47fb642-7b98-44ce-a774-95f89fd0e1e2" />




//反思：过程中由于打错命令，hackbar无响应
进而挖掘出其他方法：

1.直接通过cmd进行请求

curl -k -i -H "Referer: https://Sycsecret.buuoj.cn" -H "User-Agent: Syclover" -H "X-Forwarded-For: 127.0.0.1" https://d824506de58646f35d200a38.tcp-ctf2.dasctf.com:9999/



分析：
curl:这是你电脑里的一个命令行网络工具，专门用来在终端里发送网络请求、下载文件或测试接口。

-k:靶场通常是假证书，浏览器会弹红色警告，curl也会拒绝连接，-k让其忽略证书校验。

-i：默认情况下 curl 只显示网页内容（HTML）。加上 -i 后，它会把服务器返回的状态码（比如 HTTP/1.1 200 OK）和响应头（比如服务器用的是 Apache、PHP 版本等）一起打印出来。这对我们排查问题非常有用

-H：添加请求头

-H "Referer: https://Sycsecret.buuoj.cn"：伪造来源，骗服务器“我是从指定的秘密网站点过来的”。


-H "User-Agent: Syclover"：伪造浏览器，骗服务器“我是用 Syclover 专属浏览器访问的”。

-H "X-Forwarded-For: 127.0.0.1"：伪造 IP，骗服务器“我是从本地服务器直接访问的，不是外网黑客”。

2.打开F12网络界面，打开network，点击相关请求，若显示200，请求成功，404，失败。可直接看到响应内容


