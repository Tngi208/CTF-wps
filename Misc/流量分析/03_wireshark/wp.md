题目：黑客通过wireshark抓到管理员登陆网站的一段流量包（管理员的密码即是答案) 注意：得到的 flag 请包上 flag{} 提交

资源：附件

//

要找密码直接找post

//

<img width="2051" height="515" alt="capture_20261209164536886" src="https://github.com/user-attachments/assets/5678bad2-688c-475b-ae7b-029ecec22409" />

Content-Type: application/x-www-form-urlencoded后面一行内容直接写明了flag，提交即可

//

复盘卡点

做的时候想复杂了，把flag给的内容当成了还要解密的编码，放去随波逐流解MD5，但解不出

又找其他思路，看到GET /user.php?action=login&email=flag （返回了 gzip 压缩数据）

GET /captcha.php （返回了 PNG 图片数据）

在zip里看到123456，猜测这个弱口令是答案，错误

又重新尝试去MD5解密网站解密那串数字，依旧没有明文

又去抓png的数据：JFIF..........没用

//总结教训：

过滤 POST：http.request.method == "POST"。

找关键字：login、upload、password、admin。

直接复制：找到表单数据后，直接把用户名、密码等字段的值复制出来。

原样提交：不要自作聪明去解密，如果格式是 MD5、Base64 或者是明文，直接包 flag{} 提交。如果错了，再去尝试解密或找其它隐藏文件。

//

//

补充知识：

Wireshark的过滤器命令

一、 基础过滤（找方向）
http：最常用，只显示所有 HTTP 协议的数据包（过滤掉底层的 TCP 握手等）。

dns：只显示 DNS 协议（如果你遇到域名解析、DNS 隧道类型的题）。

tcp / udp：只看 TCP 或 UDP 流量。

ip.addr == 192.168.1.1：只看和某个特定 IP 有关的所有数据包（源 IP 或目的 IP 是这个 IP 的都会显示）。

tcp.port == 80：只看特定端口（比如 80 是 HTTP，443 是 HTTPS，8080 是常见代理端口）。

frame contains "flag"：终极杀招！ 搜索整个数据包，只要包里出现了 flag 这四个字母，就揪出来（注意英文大小写敏感）。

二、 HTTP 深度过滤（找账号、找上传）
http.request.method == "GET"：只看 GET 请求（通常是请求网页、下载文件）。

http.request.method == "POST"：只看 POST 请求（通常是登录、提交表单、上传文件）。

http.request.uri contains "login"：只看 URL 中带有 login 的请求。

http.response.code == 200：只看服务器返回 200 成功状态码的包。

http.request.uri contains "upload"：只看包含 upload 的 URL（找文件上传题的突破口）。

http.response.code >= 400：只看报错（4xx 或 5xx）的响应，找异常。

三、 文件传输/下载过滤（找隐写文件）
http.content_type contains "image"：只看传输内容是图片的包。

http.content_type contains "zip"：只看传输内容是 ZIP 压缩包的包。

ftp：过滤 FTP 文件传输协议（找 FTP 下载的文件）。

ftp-data：单独过滤 FTP 传输数据的包。

tftp：过滤 TFTP 协议（常见于简单的内网文件传输题）。

smb / smb2：过滤 Windows 共享文件夹协议（内网取证常考）。

四、 高级逻辑组合（精准狙击）
&& (且)：表示条件必须同时满足。例如 http && ip.addr == 192.168.1.10（找这个 IP 发出的 HTTP 包）。

|| (或)：表示满足其一即可。例如 http || dns（显示 HTTP 或者 DNS 包）。

!= (不等于)：表示排除。例如 ip.addr != 192.168.1.1（排除这个 IP 的包，看其他的）。

! (非)：表示不包含。例如 !http（除了 HTTP 协议以外的包）。

//
