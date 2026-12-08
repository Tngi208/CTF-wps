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
//经过搜索得知通用语法为X-Forwarded-For:127.0.0.1

在hackbar添加请求头
得到flag





//反思：guo'ch
