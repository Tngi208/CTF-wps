题目：来一首歌把

附件：一首歌

工具：audacity

首先用audacity打开音乐，打开频谱图，

<img width="3057" height="985" alt="capture_20261210112134772" src="https://github.com/user-attachments/assets/1c3eb123-a0e1-4cb2-a69c-99ea30c7728c" />

拉长谱图

<img width="1379" height="1474" alt="capture_20261210113502587" src="https://github.com/user-attachments/assets/e1a039e6-ba57-44b2-8925-cce23faacdb0" />

//卡点

找不到有用消息，刚开始放很大，一段段看，但还是找不到藏有flag的地方

//

发现上面还藏有黑色背景的频谱图，找到像摩斯密码的片段

<img width="941" height="371" alt="capture_20261210114718579" src="https://github.com/user-attachments/assets/e597a944-56fa-4f65-82a6-cc35b282978d" />

把文件直接放进随波逐流，发现提取出的是乱码

尝试高通滤波，滤去其他部分，使摩斯码更清晰

<img width="3087" height="2001" alt="capture_20261210122356750" src="https://github.com/user-attachments/assets/1e427c97-b859-44eb-8054-b2425de1287e" />

但还是乱码

//

卡点：

一直没搞明白为什么总是滤不掉噪音

知道看到随波逐流分析是双声道

才知道上下其实是两个声道，任何处理都是对他们同时执行的

所以一直下面右声道在干扰

//

分离声道，删掉右声道，把左声道放去随波逐流解码

得到flag

<img width="1562" height="1253" alt="capture_20261210124229760" src="https://github.com/user-attachments/assets/89675e86-73c8-46ca-baf6-130738363d12" />

//总结教训：

音频隐写注意声道！




