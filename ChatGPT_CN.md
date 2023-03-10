# 简介
ChatGPT 是OpenAI推出的人工智能聊天服务。  
为了满足大家体验最新的人工智能，XX-Net实现了一站式解决方案：  
+ 不需要获得国外的手机号码  
+ 不需要另外找翻墙工具
+ 不需要国外的信用卡来绑定账户
+ 只需要一个XX-Net帐号，即可使用ChatGPT  

# 直接使用：
打开 [客户端ChatGPT页面](http://localhost:8085/?module=x_tunnel&menu=chatgpt)， 输入提问，即可获得ChatGPT的回答。   
![Screenshot(1)](https://user-images.githubusercontent.com/10395528/223874703-d5b78f5b-086b-44cd-a6a0-5acd09e67696.png)

如何更好的提问，请参考[推荐用法](https://github.com/PlexPt/awesome-chatgpt-prompts-zh)  

# 调用OpenAI API
XX-Net 本地客户端提供访问ChatGPT API功能，使用方法非常简单，只需要把openai的网址换成本地8085端口：  
shell 方式：  
```
curl -v  http://localhost:8085/openai/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
  "model": "gpt-3.5-turbo",
  "messages": [{"role": "user", "content": "Hello!"}]
}'
```

Python方式：  
```
import openai

openai.api_key = "abc"
openai.api_base = "http://localhost:8085/openai/v1"

response = openai.ChatCompletion.create(
            model="gpt-3.5-turbo",
            messages=[
                {"role": "system", "content": "You are a helpful assistant."},
                {"role": "user", "content": "Who won the world series in 2020?"},
                {"role": "assistant", "content": "The Los Angeles Dodgers won the World Series in 2020."},
                {"role": "user", "content": "Where was it played?"}
            ]
        )

for solution in response.choices:
    print(solution.message.content)
```
API文档：    
- [官方api文档（英文）](https://platform.openai.com/docs/api-reference/completions)  
- [API的中文翻译文档](https://github.com/xiexin12138/OpenAI-API-Chinese/blob/main/API%E5%8F%82%E8%80%83/%E4%BC%9A%E8%AF%9D(Chat).md)  

# 规则： 
+ 每个付费用户赠送一百万token
+ 购买更多token 的付费功能正在开发中
+ 目前客户端界面上的ChatGPT功能比较简单，每一个提问都是独立的，因此建议每次提问带上所有背景信息。
  界面上的功能会持续改进，欢迎大家在Issue区留言提需求。
+ openai API代理目前只支持Chat Completion，更多功能大家可以提需求，根据大家需要排优先级逐个支持。

# 参考资料：
- https://github.com/reorx/awesome-chatgpt-api/blob/master/README_cn.md
- https://github.com/taranjeet/awesome-chatgpt
- https://github.com/jqueryscript/ChatGPT-Resources