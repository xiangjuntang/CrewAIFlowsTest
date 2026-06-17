# 1、项目介绍              
<img src="./img.png" alt="业务流程图" width="900" />                              
Flow中定义了2个Crew、3个Agent、5个Task                  
**(a)Crew1:市场分析**                
**Agent1:首席市场分析师**                                                    
分配的任务Task1:入分析其产品和主要竞争对手，挖掘关键趋势与相关洞察，确保收集到任何有价值的信息（限定2024年内）                               
**(b)Crew2:营销战略制定**                  
**Agent2:首席营销战略师**                                                
分配的任务1:详细了解项目背景和目标受众。审阅提供的材料并收集所需的其他信息                                
分配的任务2:制定全面的营销战略，综合研究任务与项目理解任务中的关键洞察，以构建高质量的战略方案                                
**Agent3:首席创意内容创作师**                                               
分配的任务1:构思创新的营销活动方案，确保创意独特且具吸引力，与整体营销战略保持一致                                
分配的任务2:编写营销文案，确保内容吸引人、清晰易懂，并适配目标受众                    


# 2、前期准备工作
## 2.1 Apifox          
官网下载软件安装即可，进行接口调试                          
https://apifox.com/                

## 2.2 MySQL数据库安装          
官网下载软件安装即可。本项目使用的版本是8.4.3LTS                            
https://dev.mysql.com/downloads/mysql/8.0.html                
安装完成之后，新建一个数据库:crewai               

## 2.3 Redis安装、启动、测试                
### (1)Redis安装、启动            
**MacOS (使用 Homebrew)**            
brew install redis             
brew services start redis              
**Ubuntu**             
sudo apt update                 
sudo apt install redis-server              
sudo systemctl start redis              
**Windows**               
Redis 需手动下载并安装，下载地址：https://github.com/microsoftarchive/redis/releases                  
安装完成后，启动 Redis 服务器             
redis-server             
### (2)Redis测试              
确认 Redis 已成功启动，可以使用以下命令检查 Redis 服务状态                          
redis-cli ping                 

## 2.4 Google搜索引擎APIKEY申请          
进入官网进行申请即可，用于Google搜索引擎的API                                                              
https://serper.dev/                                          
https://serper.dev/dashboard                     


# 3、项目初始化
## 3.1 下载源码
https://github.com/xiangjuntang/CrewAIFlowsTest                                 

## 3.2 构建项目
使用pycharm构建一个项目，为项目配置虚拟python环境               
项目名称：CrewAIFlowsTest                 

## 3.3 将相关代码拷贝到项目工程中           
直接将下载的文件夹中的文件拷贝到新建的项目目录中               

## 3.4 安装项目依赖          
命令行终端中执行cd crewaiFlowsBackend 命令进入到该文件夹内，然后执行如下命令安装依赖包                                           
pip install -r requirements.txt            
每个软件包后面都指定了本次视频测试中固定的版本号           
**注意:** 截止2024.10.25，本项目crewai最新版本0.76.2，crewai-tools最新版本0.13.2，建议先使用要求的对应版本进行本项目测试，避免因版本升级造成的代码不兼容。测试通过后，可进行升级测试。          


# 4、项目测试          
### （1）运行main脚本启动API服务
cd crewaiFlowsBackend 命令进入到该文件夹内，分别执行如下命令启动服务:                                        
celery -A tasks worker --loglevel=info                   
uvicorn main:app --host 0.0.0.0 --port 8012                    
启动前，需根据自己的实际情况做如下配置:           
**(a)调整utils/myLLM.py代码中关于大模型配置相关的参数:**                                       
**openai模型相关配置 根据自己的实际情况进行调整**              
OPENAI_API_BASE = "https://api.wlai.vip/v1"            
OPENAI_CHAT_API_KEY = "sk-XmrIEFplNArLlYa0E8C5A7C5F82041FdBd923e9d115746D0"          
OPENAI_CHAT_MODEL = "gpt-4o-mini"           
**非gpt大模型相关配置(oneapi方案 通义千问为例) 根据自己的实际情况进行调整**              
ONEAPI_API_BASE = "http://139.224.72.218:3000/v1"            
ONEAPI_CHAT_API_KEY = "sk-0FxX9ncd0yXjTQF877Cc9dB6B2F44aD08d62805715821b85"               
ONEAPI_CHAT_MODEL = "qwen-max"               
**本地大模型相关配置(Ollama方案 qwen2.5:7b为例) 根据自己的实际情况进行调整**             
OLLAMA_API_BASE = "http://localhost:11434/v1"                
OLLAMA_CHAT_API_KEY = "ollama"          
OLLAMA_CHAT_MODEL = "qwen2.5:7b"                      
**服务访问的端口**                                  
PORT = 8012                            
**(b)调整tasks.py中CrewAI默认的大模型环境变量配置，主要目的是解决Task中output_json属性依赖大模型问题**                                     
**设置OpenAI的大模型的参数  Task中设置输出为:output_json时，需要用到默认的大模型**                 
os.environ["OPENAI_API_BASE"] = "https://api.wlai.vip/v1"                    
os.environ["OPENAI_API_KEY"] = "sk-FQZgr4fvjIv8iKaTR8QgtvEEhdS6CfFcNI1EHUTiVqD0R4hr"                      
os.environ["OPENAI_MODEL_NAME"] = "gpt-4o-mini"                           
**设置google搜索引擎**                         
os.environ["SERPER_API_KEY"] = "ddfea55d4d309045283e518773f11b872c318f0d"                           
                               
                       
### （2）打开Apifox进行测试            
在Apifox中新建项目，将提供的crewaiFlowsBackend文件夹下的./others/apifox.json接口文件导入            
然后，测试运行crew POST请求                
http://127.0.0.1:8012/api/crew                  
获取某次运行crew作业详情 GET请求                    
http://127.0.0.1:8012/api/crew/{jobId}        
请求体内容:              
{                 
    "customer_domain": "https://www.emqx.com/zh",                          
    "project_description": "EMQX是一种开源的分布式消息中间件，专注于处理物联网 (IoT) 场景下的大规模消息通信。它基于MQTT协议，能够实现高并发、低延迟的实时消息推送，支持设备之间、设备与服务器之间的双向通信。客户领域:分布式消息中间件解决方案,项目概述:创建一个全面的营销活动，以提高企业客户对 EMQX 服务的认识和采用。"                 
}                  





