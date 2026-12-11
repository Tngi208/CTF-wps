附件内是一张二维码照片

正常扫码：显示secret is here 无有效信息

用记事本打开图片
<img width="2313" height="801" alt="image" src="https://github.com/user-attachments/assets/d6c58c11-ef3d-49a9-83dd-1f6a82e5bc97" />

发现有效信息：

IHDR   IEND是典型png图片标识

但在下面还有4number.txt

说明有隐藏文件，此题为图片隐写

用随波逐流提取隐藏的文件

<img width="1493" height="493" alt="capture_20261210002536004" src="https://github.com/user-attachments/assets/680dbe73-b5c7-427f-879d-1e57e6032f03" />

打开文件：

<img width="2326" height="329" alt="capture_20261210003149927" src="https://github.com/user-attachments/assets/5803253e-dd38-418a-bead-377f0117ccfb" />

发现还是一堆乱码

通过辨认，发现

504b0304：这是 ZIP 文件的标志（PK\x03\x04）。

346e756d6265722e747874：这是文件名 4number.txt 的十六进制编码。

它虽然只有 0x1d（29）个字节的数据，但结构非常完整。

继续用随波逐流，16进制转文件

<img width="979" height="448" alt="capture_20261210003449263" src="https://github.com/user-attachments/assets/5c493b7d-791e-4ef9-86fe-6479806391ba" />

得到一个加密的压缩包

<img width="979" height="448" alt="capture_20261210003449263" src="https://github.com/user-attachments/assets/1299f01b-0bec-44be-8ba6-5211e2c39a58" />

放去随波逐流暴力破解

<img width="1439" height="1284" alt="capture_20261210004314234" src="https://github.com/user-attachments/assets/933c1790-fd74-40c5-ae58-00d49b90d448" />

得到一个4位密码：7639

用密码打开压缩包，得到flag

<img width="815" height="407" alt="capture_20261210004435995" src="https://github.com/user-attachments/assets/7614dc19-16bf-41bc-bfa9-9caec5de6f55" />

//注意坑点：题目有要求用flag{}包住，解出来的是CTF的头









