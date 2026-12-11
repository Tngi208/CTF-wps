题目：某黑客潜入到某公司内网通过嗅探抓取了一段文件传输的数据，该数据也被该公司截获，你能帮该公司分析他抓取的到底是什么文件的数据吗？ 注意：得到的 flag 请包上 flag{} 提交

附件：流量包

思路：要想知道他获取的文件类型，可以先随机抓取几段数据追踪？

//需补充知识：

HTTP：用网页下载的文件

FTP/TFTP：文件传输协议

SMB：内网共享文件

//

<img width="3039" height="860" alt="image" src="https://github.com/user-attachments/assets/3eca65a2-4f01-48a0-9c87-0c9e40d9c56c" />

114.114.114.114 和172.16.66.100 两个ip不断联系

我选取了172第一阶段发送的最后一段数据进行追踪

<img width="2014" height="606" alt="image" src="https://github.com/user-attachments/assets/ff8dc03e-ef10-442d-9abf-172c77f4f9c4" />


in-addr.arpa。这说明当前追踪的这个 UDP 流不是直接传输文件的，

而是 DNS 反向解析查询（把 IP 地址解析成域名）

需要自己重新拼接


//需补充知识：

基础知识：什么是 DNS？
假设你要访问 www.baidu.com，但电脑在网络上只认识 IP 地址（比如 110.242.68.3）。所以，你的电脑需要去问 DNS 服务器：“百度网址对应的 IP 是多少？”这个“问名字换 IP”的过程，就是 DNS 查询。

🔍 什么是反向解析 (in-addr.arpa)？
正常情况下，我们是用域名找 IP。
但在截图中，黑客发出去的请求是 1.2.6.c.a.1.5.e.7.6.b.c.f.9.8.c.0.0.0.0.0.0.0.0.0.0.0.0.8.e.f.ip6.arpa 
这里面带了一个特殊后缀 in-addr.arpa（IP 地址的反向解析）。它的作用反过来，是用 IP 找域名。

为什么黑客要用这个？ 因为做 CTF 题目时，如果把数据伪装成 IP 地址去反向查询，很多安全设备（防火墙）只会放行正常的 DNS 请求，不会拦截，黑客就能神不知鬼不觉地把数据传出去。

🕵️ 黑客怎么把文件藏进去？（DNS 隧道）
看截图里被高亮的部分，里面有这样一段：
1.2.6.c.a.1.5.e.7.6.b.c.f.9.8.c...
你觉得这是一串乱码，但在黑客（或者做题人的）眼里，它是十六进制（Hex）。

比如，一张图片的开头（JPEG格式）肯定是 FF D8 FF E0（十六进制）。
黑客不能直接发 FF D8，所以他把它伪装成域名：f.f.d.8... 发给 DNS 服务器。服务器一看查不到这个域名，就返回一个错误（这就是正常的 DNS 失败）。而真正的数据，就藏在这个来回的“错误”请求里了。

你在截图里看到的 114.114.114.114.in-addr.arpa，是这个黑客发过去的假数据，用来掩人耳目（混淆视听），真正的核心数据是前面那些带字母的十六进制乱码。

//

接着过滤dns，导出特定分组，便于分析要解析的域名

去重后得到两段数据：

fe80000000000000c89fcb67e51ac621

ff020000000000000000000000000002

//补充知识

这串数据开头的 fe80 和 ff02 是什么？

fe80:: 是 IPv6 的链路本地地址（Link-Local Address）。

ff02:: 是 IPv6 的组播地址（Multicast Address）。

所以，这根本不是一个隐藏的文件！ 这些内容并不是从隧道里抠出来的文件数据，而是黑客进行 DNS 侦察或网络扫描时，系统自动生成的 IPv6 组播/本地地址。

//

只能换思路，看能不能导出其他协议的文件

看到http协议

<img width="3102" height="572" alt="image" src="https://github.com/user-attachments/assets/fe04990d-e8e9-4dc4-813e-cdb8bea3875f" />

追踪那条get型数据

<img width="1909" height="1616" alt="capture_20261209141923268" src="https://github.com/user-attachments/assets/790c6393-b069-4411-8e96-f003cc2ae2b6" />

分析：这是一条文件上传后的响应包

表单中的<form ... name="upform">，里面写着 file type:image/jpg, image/jpeg, image/png, image/pjpeg, image/gif, image/bmp, image/x-png

说明上传了图片文件

导出http文件

<img width="1489" height="1097" alt="capture_20261209142205539" src="https://github.com/user-attachments/assets/2ca7a466-d147-443f-95f2-4ca3fb6ee565" />

233号文件164kb  应该就是那张图片

图片无法打开

用记事本打开

得到flag

<img width="2261" height="1375" alt="capture_20261209142951654" src="https://github.com/user-attachments/assets/50e623c0-394f-4342-af7f-7442574b8e49" />

//

复盘

1.开始的时候如果直接进行统计，找到最大字节的部分则可直接定位到准确位置

<img width="2477" height="1162" alt="image" src="https://github.com/user-attachments/assets/3cfd296e-59b8-44f7-9ff0-c6ce96ec7af6" />

发现是在http协议中

这样就不会浪费时间在udp的分析里

2.找flag时直接去post里面找，直接可以得到flag，就不用在get里面再转图片

<img width="3117" height="1917" alt="image" src="https://github.com/user-attachments/assets/0db0fbbb-199b-4e2a-97eb-a1ac09d607b2" />
