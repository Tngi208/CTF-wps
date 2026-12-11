题目：一个附件，类型为Wireshark caputure file

用到工具：wireshark

题目考点为流量分析

打开附件

<img width="3083" height="1720" alt="capture_20261209133825067" src="https://github.com/user-attachments/assets/49429dda-5d3a-4c6f-800f-f5a9bae49447" />

分析：

协议：全部是 TCP 协议。

地址：源 IP 172.31.98.199，目的 IP 192.155.81.86。

端口：源端口 46046，目的端口 7890。

特征：前几个包展示了 TCP 三次握手（SYN -> SYN, ACK -> ACK），随后双方一直在进行 PSH, ACK 的数据传输，且长度 Len 大多是 1。

Payload（载荷）：底部十六进制面板显示的是非常小的数据块（比如 00 03 03 07...），目前看不出直接的明文 flag。

直接用Wireshark进行流量追踪，得出flag

<img width="778" height="357" alt="capture_20261209134529786" src="https://github.com/user-attachments/assets/8861f205-03e6-4f2d-b9c6-2b38ecd9a5f0" />

总结：拿到流量包首先看有什么协议作为切入口
