<!-- TOC -->

- [1.简介](#1简介)
    - [1.1编写目的](#11编写目的)
    - [1.2项目背景](#12项目背景)
    - [1.3 术语与缩写](#13-术语与缩写)
- [2.测试概要](#2测试概要)
    - [2.1测试环境与配置](#21测试环境与配置)
    - [2.2测试方法](#22测试方法)
    - [3.子系统测试](#3子系统测试)
        - [3.1 一组](#31-一组)
            - [1.启动入口](#1启动入口)
            - [2.爬取方式](#2爬取方式)
            - [3.爬取测试](#3爬取测试)
                - [①Museum基本信息](#①museum基本信息)
                - [a.Museum基本信息爬取测试（顺序执行）：](#amuseum基本信息爬取测试顺序执行)
                - [b.Museum基本信息爬取测试（并发执行）：](#bmuseum基本信息爬取测试并发执行)
                - [②Collection藏品信息](#②collection藏品信息)
                - [a.Collection藏品信息爬取测试（顺序执行）：](#acollection藏品信息爬取测试顺序执行)
                - [b.Collection藏品信息爬取测试（并发执行）：](#bcollection藏品信息爬取测试并发执行)
                - [③Exhibition展览信息](#③exhibition展览信息)
                - [a.Exhibition展览信息爬取测试（顺序执行）：](#aexhibition展览信息爬取测试顺序执行)
                - [b.Exhibition展览信息爬取测试（并发执行）：](#bexhibition展览信息爬取测试并发执行)
            - [4.All启动所有爬虫](#4all启动所有爬虫)
                - [①All启动所有爬虫测试（顺序执行）：](#①all启动所有爬虫测试顺序执行)
                - [②All启动所有爬虫测试（并发执行）：](#②all启动所有爬虫测试并发执行)
            - [5.定时启动](#5定时启动)
                - [①windows平台：](#①windows平台)
                - [②Linux平台：](#②linux平台)
                - [crontab定时任务示例：](#crontab定时任务示例)
        - [3.2 二组](#32-二组)
            - [1.新闻入库时间](#1新闻入库时间)
                - [（1）新闻相关信息爬取](#1新闻相关信息爬取)
                - [（2）新闻内容爬取](#2新闻内容爬取)
            - [2.情感分析部分](#2情感分析部分)
            - [3.数据入库更新对于其他子系统的影响](#3数据入库更新对于其他子系统的影响)
        - [3.3三组](#33三组)
            - [登录验证](#登录验证)
            - [数据浏览](#数据浏览)
            - [数据查询](#数据查询)
                - [无效输入查询](#无效输入查询)
                - [有效输入查询](#有效输入查询)
            - [用户反馈](#用户反馈)
            - [数据分析](#数据分析)
        - [3.4 四组](#34-四组)
            - [注册：](#注册)
            - [登录：](#登录)
            - [博物馆导览](#博物馆导览)
            - [博物馆总览](#博物馆总览)
            - [播放讲解视频及上传视频](#播放讲解视频及上传视频)
            - [个人界面及密码更改](#个人界面及密码更改)
        - [3.5五组](#35五组)
            - [登录及注销](#登录及注销)
            - [用户管理](#用户管理)
            - [讲解审核](#讲解审核)
            - [数据管理](#数据管理)
            - [数据库备份和恢复](#数据库备份和恢复)

<!-- /TOC -->
# 1.简介
## 1.1编写目的
本测试报告为博物馆应用平台系统项目的测试报告，目的在于总结测试阶段的测试以及分析测试结果，描述系统是否符合需求。预期参考人员包括用户、测试人员、开发人员、项目管理者。      
测试工具：      
个人笔记本电脑              
Android手机          
## 1.2项目背景
软件系统名称：博物馆应用平台系统        
项目任务提出者：计科1803软工课设团队            
项目开发者：计科1803软工课设团队        
## 1.3 术语与缩写
APK：Android application package，Android应用程序包     
APP: 应用程序   
Android Studio: Android App开发工具     
SDK: 软件开发工具包     
API: 应用程序接口   
一组：博物馆网站数据采集子系统小组      
二组：博物馆新闻采集分析子系统小组      
三组：博物馆信息服务子系统小组      
四组：博物馆导览子系统小组      
五组：后台管理子系统小组    
# 2.测试概要         
## 2.1测试环境与配置
操作系统：
Windows 10 64位         
Android 8.1.0         
数据库：MySQL               
数据库服务器配置：120.26.86.149         
数据库名称：u606804608_MuseumSpider     
## 2.2测试方法
主要采用黑盒测试，检查程序功能是否按照需求规格说明书的规定正常使用，程序是否能适当地接收输入数据而产生正确的输出信息。                      
各子系统分别测试，无误后进行系统的完整用例测试。            
## 3.子系统测试
### 3.1 一组            
#### 1.启动入口     
**为便于维护和保证信息的完整性，我们为每个网站的不同字段分别进行了爬虫文件的编写，爬虫文件数量较多，因此本系统提供了专门的启动入口便于一次性启动多个爬虫文件。**            
**爬虫的启动采用顺序和并发执行两种方案，顺序执行速度较慢，但爬取的信息完整度高，并发执行速度较快，但容易出现网络连接超时、内存溢出等问题，不能保证信息爬取的完整度。**          

    ​顺序执行命令：python start.py 参数         
	​并发执行命令：scrapy crawall（不推荐）     


#### 2.爬取方式
**针对静态和动态的网页，我们的爬虫采用两种爬取方案，静态网页使用scrapy默认的爬取方式，动态网页使用selenium模拟chrome浏览器用户的操作触发动态网页的渲染后进行爬取。**            

#### 3.爬取测试

##### ①Museum基本信息

##### a.Museum基本信息爬取测试（顺序执行）：

	运行命令：python start.py Museum

![image-20210514133226346](https://gitee.com/zhu-an/picture-bed/raw/master/img/20210514133233.png)

	运行时间：155.21秒

##### b.Museum基本信息爬取测试（并发执行）：

	运行命令：scrapy crawlall

![image-20210514133541714](https://gitee.com/zhu-an/picture-bed/raw/master/img/20210514133541.png)

	运行时间：16.33秒

##### ②Collection藏品信息

##### a.Collection藏品信息爬取测试（顺序执行）：

	运行命令：python start.py Collection

![image-20210514141252537](https://gitee.com/zhu-an/picture-bed/raw/master/img/20210514141252.png)

	运行时间：1228.38秒

##### b.Collection藏品信息爬取测试（并发执行）：
**该字段数据量较大，并发执行对数据库压力较大，容易导致time out丢失数据，且scrapy官方文档推荐使用CrawlerRunner顺序执行的方式运行多个爬虫，故不采用并发执行方案**         

##### ③Exhibition展览信息

##### a.Exhibition展览信息爬取测试（顺序执行）：

	运行命令：python start.py Exhibition

![image-20210514142013087](https://gitee.com/zhu-an/picture-bed/raw/master/img/20210514142013.png)

	运行时间：283.60秒

##### b.Exhibition展览信息爬取测试（并发执行）：
**该字段数据量较大，并发执行对数据库压力较大，容易导致time out丢失数据，且scrapy官方文档推荐使用CrawlerRunner顺序执行的方式运行多个爬虫，故不采用并发执行方案**             

#### 4.All启动所有爬虫

##### ①All启动所有爬虫测试（顺序执行）：

	运行命令：python start.py All

![image-20210514150102155](https://gitee.com/zhu-an/picture-bed/raw/master/img/20210514150102.png)

	运行时间：2341.07秒

##### ②All启动所有爬虫测试（并发执行）：
**该字段数据量较大，并发执行对数据库压力较大，容易导致time out丢失数据，且scrapy官方文档推荐使用CrawlerRunner顺序执行的方式运行多个爬虫，故不采用并发执行方案**     

#### 5.定时启动

##### ①windows平台：
	此电脑 → 管理 → 任务计划程序 → 创建基本任务
	创建任务定时运行入口文件即可

##### ②Linux平台：
	通过crontab创建定时任务定时执行入口文件即可
##### crontab定时任务示例：
	#安装crontab
	yum install crontab
	#编辑crontab服务文件
	crontab -e
	#实现每月1号6:30定时执行所有爬虫脚本
	30 6 1 * * cd 工作目录/first_group && python start.py All
### 3.2 二组
#### 1.新闻入库时间
##### （1）新闻相关信息爬取
此部分爬取中为了防止网站反爬虫设置了一个随机延时，每爬取一条随机延时0~1s，爬取1000条数据的时间是200s。如果除去随机延时，时间会更快。        
##### （2）新闻内容爬取
1000条新闻爬取加入库用时370s。      
所以，入库1000条数据的总时间为（200+370）=570s      
#### 2.情感分析部分
测试数据1000条，用时180s.       
#### 3.数据入库更新对于其他子系统的影响	
数据入库更新采用添加没有出现过的数据，忽略已存在的数据。所以在数据更新期间，如果其他子系统想要获取博物馆的相关新闻，会出现暂时只有前段时间的新闻，但是过半小时左右（数据入库之后），会看到最新的新闻。除非该博物馆本来就没有新闻，否则不会出现大面积空白的停滞情况。            
### 3.3三组
#### 登录验证
输入等价类|	测试用例|	测试数据	|期望结果	|实际结果与期望对比
---|---|---|---|---
无效等价类|	用户名：空 密码：非空	|用户名： 密码：1	|登录不成功	|一致
无效等价类|	用户名：非空  密码：空|	用户名：r 密码：	|登录不成功	 |一致
无效等价类|	用户名：空 密码：空	|用户名： 密码：	|登录不成功	|  一致
无效等价类|	用户名：非空 密码：非空|	用户名：dudu 密码：124|	登录不成功|	  一致
有效等价类|	用户名：非空 密码：非空|	用户名：dudu 密码：1234	|登录成功|	  一致

偏差：无            
测试结果：能够验证用户名与密码的合法性与正确性，系统的登录功能正确实现          
#### 数据浏览
在数据库和网络连接均正常的情况下，点开某个博物馆的页面，正常显示博物馆简介信息，界面下方显示新闻信息、展览信息、藏品信息、活动信息四个按钮。按下相应按钮会发生跳转，跳转到博物馆的相应页，如：点【故宫博物院】详情页下方的【展览信息】按钮，会跳转到【博物馆的展览信息】，继续点击会跳转到【展览详情】          
偏差：无                
测试结果：在网络情况正常的情况下能够正常显示所有信息，在网络情况不好时，偶尔会卡顿，当网络无连接时或数据库连接不正常时，仅显示图形界面,无数据显示。     
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEBnJ7P5QbpK02TICyfTBzFHZpkgI7Bq4p89r6h6SP1wOFgty15CH8doVxkqhF*Yo0fj.vyyD4bwwo2ej0iTaDi0!/b&bo=IgFvAgAAAAADF3w!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEDdp81eN7hqgf4fFVq2x3BGn3mmZBjSfJOm1XY95OQFLSdffFBgnppI20sjAjFsx8fmb6uAIyNdM1AEJI*xJsk4!/b&bo=HwFpAgAAAAADF0c!&rf=viewer_4)  
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEDOOQ1ZsvgcpoOrfKRs75z7U97MDjPqw2lC87wDhCyxFgEX0aaahFqfqC1w09giog2PYnonM1TqF5ahOJ1*gFYM!/b&bo=IgFnAgAAAAADF3Q!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEEkkUY3cm1VxFaM5Dpp7hiFSoEC0sPcPEXJbgz4L2xNXUdpwR918MFdyyIofZtEmAFtelwrKTpXtZUIz8Rzws3w!/b&bo=IgFnAgAAAAADJ0Q!&rf=viewer_4)                
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEDAODLT2rQ7wP49eXKVn9XOFjbt9KwjzUq2w3h1AlWNIGr7CT08KgNeEyGSaDKgZowk7fEQAwJGf*nmcQh.HOnU!/b&bo=IgFnAgAAAAADF3Q!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEPkL9L2FVgMJguxhWA9mPEqeNZf25bhAL4cEWI.Ims5XdHosDBCjyIOSu6KefgAdEcYMUSC26qO6gA9IaJePWuY!/b&bo=IgFnAgAAAAADF3Q!&rf=viewer_4)    
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEL8vIpHERUi8i5eENXcwKFrOJrKkZcSHg51t*5b26r2PKo6lmuWPtK26WWJTFTFt9z18*CUNeV**zl2fk3iha4g!/b&bo=IgFnAgAAAAADF3Q!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEMQTQaHq4dGU866of5F89smxa0JxLFGE0P7CyIf38pFPxsc7zAEgzOXDUUqwW7SvAUeHC3iQX1N4BVdzje4p2qM!/b&bo=IgFnAgAAAAADF3Q!&rf=viewer_4)            
#### 数据查询
##### 无效输入查询
输入数字、英文均不能得到有效查询结果，界面显示空白      
##### 有效输入查询
1）.输入“北京”，点【按博物馆名称】搜索可查询到名称含北京两个字的不无关，点击具体博物馆可跳转        
2）.输入“北京”，点击【按展览名称】搜索可查到对应的展览，点击展览可查看展览详情      
3）.输入“珠宝”，点击【按藏品名称】搜索可查询到对应藏品，点击藏品可以查看藏品详情        
偏差：无            
测试结果：在网络和数据库均连接时，能够正确地通过搜索框搜到博物馆、展览、藏品（支持模糊查询）。在网络和数据库未连接时，输入正确关键字也不能得到查询结果。  
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEDsPmi2uAr32CwmnbeY2d3c58xz2QZ*Wc7IDMuDj.3dbdvL58spJnUI*cePOOk4LrOfU09HhAHjEz1Ougtcutmc!/b&bo=JgFrAgAAAAADF3w!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrENWpa9JAlvLoVvrGoa.t94JT3NE52BBvSqIdqdQq*.4z5FSrZN7m5EnVV7f*m0iHC3qYr9MXIhgkgfhZmq0ZYgA!/b&bo=JgFpAgAAAAADF34!&rf=viewer_4)                
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEM0Ejx0EZS8*OiXiGn2VKj8Fb5CWmtJC5hu*1tnvgn9vbgugspXQ0DjDmyc5eq.rGIhUlLYZ*WhOJHn9pTVIHb0!/b&bo=IgFnAgAAAAADF3Q!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEKWh*kKjMGjHPnzEVwb8H82VugNMV2LaAWTRuvmjXnq6kZGZwzNuFaoAo0gtcBKsVogwDR7h4igd89HjWBVwX3Q!/b&bo=IgFnAgAAAAADF3Q!&rf=viewer_4)    
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEJizALFZIol.gbsU4mBb*9yJ0UvBZZWs6wCR6ZyFI6RiG8VfTsNsQ0rOMI7CmOCQ4AF3Uwk9ejnAG3GacSncdGM!/b&bo=JQFvAgAAAAADF3s!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEBa9o42h3yldAw8CeWPNAkDXKTeNFtaE7oo6xg6iDUxyJJPG5uGXyF6qf1broZqm2UdJnflM5a8solhz9U5Xfio!/b&bo=IgFuAgAAAAADF30!&rf=viewer_4)                  
#### 用户反馈
对博物馆进行评分，并填写评价，正常显示反馈内容          
偏差：无                
测试结果：网络连接正常时在用户处于未登录状态时点击添加评论按钮后操作无效，用户登录后评价后在“我的”界面中的评价可查看已评价内容。网络未连接时个人信息界面只显示图形无数据            
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEKGLXahHZGnodT9rBcaDpeeJniyFtT5TRa01Jb6OLPv47UVqDPy1t8xwhl*wJ*SDamL0tmllhl7pBGP0nEn.7Zg!/b&bo=IgFnAgAAAAADJ0Q!&rf=viewer_4)    
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrELcf.DiIdoz9ZXbmvEvfnaTVzkEwVhNx*7S*uOMc9IQW3w9I9bnPgBuWEbbYkvpjQgPWMSJ*eP0wXFq9Z972MvU!/b&bo=IgFnAgAAAAADF3Q!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrELklIBV8pmwBraktTXKoWzWA51DX4wJN6QOBMNEt.h4623cbw8mWmlyJz9xRljwP**qOZWKafSo0ZTKo8TxAcCY!/b&bo=IgFtAgAAAAADF34!&rf=viewer_4)           
#### 数据分析
打开“排行榜”模块，按分数由高到低正常显示博物馆的排名信息        
偏差：无        
测试结果：网络和数据库正常连接时能够按要求由高到低的看所有博物馆地排名，网络和数据库未正常连接时，排行榜显示无数据。        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEHCBdDqigptOD8dnNTCDiwEdDtV30KlfPLSnvB5be0zHr9sDKROmh.Q4ZBT1zY*4rZyQpEcOMgbDxkGme.3SOrQ!/b&bo=IgFnAgAAAAADF3Q!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEA8GvXMEhjLixckOue0YU.OY*kcvLahE*u4voA0YzvcDBijYVxhkMtbxffWuCbpY.W.J1ZKMdVaYDjiy.IuDS8k!/b&bo=HwFpAgAAAAADF0c!&rf=viewer_4)        
### 3.4 四组
#### 注册：      
打开注册界面        
偏差：无        
测试结果：在网络状态良好时，用户注册的账号信息被正确存储在数据库。          
 ![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEGh9wxiQGxU60cm0ERFY.YXrzL2nmQVWPM.h.B2ye42Q1gzJTFE1i4KGt4QJwZDDfxCr5EQH*DgbSyD2eIUZBvQ!/b&bo=QgGpAgAAAAABF9g!&rf=viewer_4)        
 
#### 登录：      
打开登录界面        
偏差：无            
测试结果：在网络良好时可以正常地进行用户登录        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEN78Zlu1EWZ..xOmMYROqzL5MjecguaadEmlkeTfwhUg01q.XgaPoR1o06CE*1l403aEZFECj0EBHp2GdsGWn3k!/b&bo=kwFTAwAAAAABF*I!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEI3HOP2lwm3FaL7M8dtoF.BIein5wQlSLDDehCmfqgstdM2dVfS*EpbGirZrRSTAO.9nErUIIk7Grks.X2TuOuI!/b&bo=lAFVAwAAAAABF*M!&rf=viewer_4)   
#### 博物馆导览       
地图信息：      
	打开地图界面        
	偏差：无        
	测试结果：在网络状态良好时定位到当前位置并显示博物馆图标。      
  ![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrECQongVOLg0CSvOQYU59hDCJ*LNJUjSLfqLZl3mnu*ye68OwFN.9O5at7U8365Gjd0YO6LZAQqpPfgtYONrrMSQ!/b&bo=LwGBAgAAAAABF50!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEHCF2ofugk*MfVPMepBXkdWZNPP3NyvpBKSOgHTQG1y3mlqhkKy8Amr86yz3bdty51fVwAGDYH7*CE5Fnlan4gs!/b&bo=LwGAAgAAAAABF5w!&rf=viewer_4)   
进入博物馆简介界面：        
	点击地图上的博物馆图标      
	偏差：无        
	测试结果：能够显示博物馆的展览信息以及进入博物馆的按钮。        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEKOh7jNm9MKTZJwXMKK.DeaREncTucnQJ89EviAXlGuJEPu1E5hNZF7N*H277caG*tORzX1CAsDt6aLlWCB9hj8!/b&bo=MAGDAgAAAAABF4A!&rf=viewer_4)        
#### 博物馆总览
显示博物馆列表：        
打开博物馆总览界面      
偏差：无        
测试结果：在网络状态良好时可以显示博物馆列表        
 ![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEK2sHCrow*5MpqA7MQ7QMNW5HBDfOIKISvIlzjK4pCkigLfKjYNfgtx0d9ug99iOVWRbtlL7947EoYNSLaz4AGc!/b&bo=QQGmAgAAAAABF9Q!&rf=viewer_4)        
进入博物馆详细信息界面并切换子页面：        
点击博物馆列表中的列表项，并点击顶部导航栏的相应按钮或左右滑动页面      
偏差：无        
测试结果：能够正常进入博物馆详细信息界面、切换子页面并且各个子页面显示正常      
   ![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEF8Q8uDN.VL*dk*D6lZXfmVMffi9KHEB*7MZl7IqLWFz5co8DYOfsX1f3H2xZ55W8rxogw9X8PMtp2nYdXHcdvk!/b&bo=OAToCAAAAAABJ9w!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEHN4bzhwOYmvbgrARKQBV*ddU0NiuHzWSeFAog2dYkVfLpshdUo8TMhOtI2HIzDRb8wUIPw5xoAZD5FxHboU3mM!/b&bo=SgG5AgAAAAABF8A!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEMZxx.sSRkxNnaeCDvfFaFBBA8qgHtbHq3ZoE9DxaLkDYTmFdCfMnAT4aUHz8l2M8inTSyeWonlV0r9WsyTkR2w!/b&bo=SwG6AgAAAAABF8I!&rf=viewer_4)       
进入博物馆展览的详细信息弹窗：        
点击展览子页面的展览列表项      
偏差：无        
测试结果：能够正常弹出博物馆展览的详细信息弹窗      
  ![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrECTuWpjN6dhLzduF19AEn0hlERO97XTN9EdkwypJds.BqM1o.64lmj3bdgt*oZFY1NECVhzZiVp8O1oFL.jCf*Q!/b&bo=RAGsAgAAAAABF9s!&rf=viewer_4)       
进入博物馆藏品的详细信息弹窗：          
点击藏品子页面的藏品列表项      
偏差：无        
测试结果：能够正常弹出博物馆藏品的详细信息弹窗      
  ![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEGUaWN9AttJ5kLSEdW3u9Va43YyjJL4zE.muNy7*Da*MOekisqvJLIGBxol8z1qkjDEkoTn2M4df3YcC5iy5324!/b&bo=PwGjAgAAAAABF68!&rf=viewer_4)       
#### 播放讲解视频及上传视频
播放讲解：          
	打开视频浏览/我的视频界面，播放视频     
	偏差：无        
	测试结果：在网络状态良好时可以播放视频，调整进度及查看发布人和简介。    
数据库内容如下：        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEBcvrNi*G6rj8M84HAPYt7aKhlsnIBtNccGUYQQtN2jzkiv7sKsLL1oDifJw.541vstLpi3to60Tvs5HzdskWMc!/b&bo=owF2AwAAAAABF.c!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEIu8ZEO0jqjaxqsUHjnAOhDaY2xZb2yswyTu3A.BiqCdwFVDbhaTH98eol0N.OtIYe5vJydZjvoClZuTKqMAOyc!/b&bo=owF2AwAAAAABF.c!&rf=viewer_4)   
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEI8ZVP6N6qiI.Ng5Onl9KYBAN5djG0zhQWc690qQndD57Slby.7CnAxJ0AS2oHb8Q3AZExEyTeYMIKCnLijgQ9Y!/b&bo=pAJXAAAAAAADF8M!&rf=viewer_4)   
上传讲解视频：      
	选择本地视频并填写视频信息进行上传      
	偏差：无        
	测试结果：可以正常进行视频的上传        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEErrBMiLqMB1*k3rtEo.G0oIwPqloqdjErTxmV4lSivPrPBP59EM3xuKkAtA*bFQLkLAq*CTbAxuHnQ7dgwQQss!/b&bo=ZwH2AgAAAAABF6I!&rf=viewer_4)![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrED8YBSUqqlW90ST5ydSjEw8FSqhzHSLxT9qChkLCELXeVZ.qbZ4aJEKQMZKqapvlJo*5ZSFYBeWAxITUdpBgdA0!/b&bo=ZwH4AgAAAAABF6w!&rf=viewer_4)   
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrENMBas3cm6lHogCAxU1Yb*UGDfHSS4DQ3RN*hlMe0NEV8bNcSTv6bRDg5M*k8ZD0GgvVR5tQ0u5RIwP6qrgc7WQ!/b&bo=ZwH4AgAAAAABF6w!&rf=viewer_4)   
数据库内容如下：        
 ![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEP05R.o3lDKSWg6C9xuz8X.s9UDlzoz*62gtQJC8mNBLActH9eewfAv4vUABHhSzxYem5*W0bbpp72RDJzhgpBw!/b&bo=oAJvAAAAAAADF*8!&rf=viewer_4)       
查看上传视频的审核状态：        
	打开我的视频界面，查看视频的审核状态        
    偏差：无        
    测试结果：在网络状态良好时可以播放视频，可以查看到视频的审核状态。   
     ![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEC4X.4cuvcR5OWlxJvTuS.Q3ikVjWTPm4BviCtYePoLcvw11cXOjWpEGY1UMo8xDcTNXF3wUw8qN2Iz1ICD1y6I!/b&bo=pAF4AwAAAAABF.4!&rf=viewer_4)   
#### 个人界面及密码更改
个人界面：      
打开个人界面        
偏差：无        
测试结果：在网络良好时，可以正确的显示个人界面      
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEC.1DdIYbNdbR.Olm*Xh26VSQASzGVxSTaM4PcUW0vvjMVzsdc4UsdULVTDIUPU28KRjMXPQTYkSZkqzkAPZmYc!/b&bo=jgFIAwAAAAABF*Q!&rf=viewer_4)
关于我们：      
点击“关于我们”按钮           
偏差：无        
测试结果：在网络良好时，可以正确的显示“关于我们”界面        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEMUo10tYdV*KfgQI4..CXU08hedd2nDUwmrIYZjzNz3a16DfXj*I9za.BixTma.7.76H0HnXxSEPDkoMNLcBlnM!/b&bo=kwFUAwAAAAABF*U!&rf=viewer_4)    
更改密码：      
点击“设置”按钮      
偏差：无        
测试结果：在网络良好时，可以正确地更改密码，并给出正确响应      
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEMUo10tYdV*KfgQI4..CXU08hedd2nDUwmrIYZjzNz3a16DfXj*I9za.BixTma.7.76H0HnXxSEPDkoMNLcBlnM!/b&bo=kwFUAwAAAAABF*U!&rf=viewer_4)    
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEI8ZVP6N6qiI.Ng5Onl9KYBAN5djG0zhQWc690qQndD57Slby.7CnAxJ0AS2oHb8Q.ruD7YcigIFw*HeIk1vdHg!/b&bo=pAJXAAAAAAADF8M!&rf=viewer_4)
### 3.5五组
#### 登录及注销
**登录：**
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEMB3JC5kbHnb9kdijM.mRIJIj*Wbj3MrM0KkjhL0mCnVEpgpWnUJ*axgaRBcwviXjQ*IKY1LMDqmafez48qc9wA!/b&bo=gAepAwAAAAADV18!&rf=viewer_4)        
打开项目网址，输入管理员信息                
偏差：无                        
测试结果：在网络良好时能够正常登录              
**注销：**
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEGQn3eglZyk08X.trvSWkLyf6dnOrYCdDuWB.idAE46865SxcODJl.78QQztMcnemg3zcXmTmHYiYv5zk5zL60U!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)        
点击右上角注销按钮      
偏差：无            
测试结果：返回登录界面，且无法通过回退等操作进入主页        
#### 用户管理
**添加用户：**   
点击添加用户，进入添加用户界面；      
输入新用户信息，点击添加；      
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEAHHz4foNj21mjRzhB2dabMMRrs0S*BNSgrORxpM*D09AtKwNvTTrdbhez.5b9blors9FodPx1fETPVj1bmL7fI!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                   
偏差：无            
测试结果：在网络良好的情况下，从数据库能够看到新添加的用户信息      
**用户列表：**   
点击用户列表，显示出当前所有的用户信息；      
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEDsJQ41z6g*5qtVBDVBLsYxM7Bq8E6NspgGs0.OevKCW10qGjzbPdGBekijdrN5x5ZvGl.iAiCMm9ui8Ng2MlQA!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)            
点击修改弹出修改界面，修改信息后点击提交，若修改成功会更新用户信息；        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEO04obpRoXXTuVn40BYISQ9nxrOaJUG5dWhisq*xvRXBn64fIwSF1Loe3Z3xDWHXtGV8ZawgidKRnUqrIlLgJDw!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)            
点击删除弹出删除确认，点击确认后用户信息从数据库中删除；     
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEHPApWKqOV8eEH6eJqFDeVwiusE5lLGEwb6Xe8rrR3zxa4*xKy.U3X.8CvoETR8hqXYDeGjHipyskCKCRXEPKXQ!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)              
偏差：无            
测试结果：在网络良好的情况下，数据库中能够实现同步的修改和删除操作，并能够显示最新的用户信息            
**管理员日志：**   
点击管理员日志，会显示所有的管理员日志的记录；          
可在上方书写管理员日志，写好后点击提交；        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEIXtEnY7DRemKvI24nATeVZPQ*r50QNuugsmetdLTbGd3j0KYtgYawq3y5RVxr6FZBakz1uEvIIVBt7DM5*f9YU!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                
在管理员日志的记录右侧点击删除可删除一条日志；      
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEAwfQ5bhhln17rwLzeKbtsKhX1Tv5YuRPip.Le.RhTC6u55*0FgUAc7waOw2HgWYcondn4M5YLZmQfNGY.vNlbw!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                
偏差：无                
测试结果：在网络良好的情况下，数据库中能够实现同步的添加、删除操作，并能够显示出最新的管理员日志信息        
#### 讲解审核
**审核视频：**        
点击未审核，会显示所有待审核的讲解记录；                
点击视频链接可以观看用户提交的视频；                
点击右侧审核可以选择通过或者不通过，审核后记录移动到已审核列表中；       
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEF8EVzXAizE1nmpGua*1jd3fl1XXhSfEZtkTe*SCfdyT9WQ.jyrBDQpmqZBTxVePy9tVGkvZ5VUaQRCocjiXP7k!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)        
点击已审核，可查看所有审核记录；        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEKfIfpQmSkBOtW2iZkHg342qbzwjJoCFj1D0p69AWtzJ0I89VNmrncaLm7nr9pUbjpaY*FlCegEyXNFRVTpqW.o!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                
偏差：无                
测试结果：在网络良好的情况下，数据库中能够实现同步的修改、删除操作，并能够显示出最新的的未审核和已审核信息                    
#### 数据管理     
**博物馆信息管理：**   
点击博物馆，会显示所有的博物馆信息；        
点击介绍链接可观看博物馆的介绍视频；       
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEFA7rAcQFyiAevFzPueRHrJxYgd2d*qvapGLmO0K3LP0wvb9.gtKk.WzNM*Fiqt*oOoT3Wpi53OmTjuuU1cHZG4!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                
点击修改弹出修改界面，修改信息后点击提交，若修改成功会更新博物馆信息；        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEDUX21Qgy4MpRVZRam5OIprpmTUHclryDp7UFxQQ.98UjJnVXSaCeR5IBYqsj1BHGsOz7XkoLyROJ7jkOaqUGi8!/b&bo=gAepAwAAAAADJy8!&rf=viewer_4)            
点击删除弹出删除确认，点击确认后该条信息从数据库中删除；       
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrECtvrYvPmQvzQZE46*yCW7ojtyCNoWKMQNF8JwRc4WsvuSfkVRYMb7mTzm2BI7kO0djcPZunPZ6jL25FVvEgqq0!/b&bo=gAepAwAAAAADJy8!&rf=viewer_4)                
偏差：无            
测试结果：在网络良好的情况下，数据库中能够实现同步的修改、删除操作，并能够显示出最新的的博物馆信息                   
**用户点评管理：**     
点击用户点评，会显示所有的用户点评信息；          
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEPfwsMv9YSynN65vR0.cguxI7LcLI.mTZtj.nmpPjzNWZVYnwqFb6EQRa67O9seMMd31G5G*r5mBy8GQxr5mNog!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)            
点击删除弹出删除确认，点击确认后该条信息从数据库中删除；    
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEPFKig7Ie0VwuEoiTSLB.iauz7liRmMlDUnpuCSfxCYbQmbsCHqIZeLHP*Td70i3BWLNf.dbC5HYwC79b4rKgF8!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                
偏差：无        
测试结果：在网络良好的情况下，数据库中能够实现同步的删除操作，并能够显示出最新的的用户点评信息         
**藏品管理:**        
点击藏品，会显示所有的藏品信息；       
点击介绍链接可观看藏品图片；      
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEKR21a0Pu.qEivAxvYVeWffgyoN*lsvvNKweVoF.eeCAGsqhln*CXtjNPxePhy8kOoOYD5IRihXgk1u3JZZlLS0!/b&bo=gAepAwAAAAADJy8!&rf=viewer_4)              
点击修改弹出修改界面，修改信息后点击提交，若修改成功会更新藏品信息；        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEGyqEYRWV6IgV2CSk.yZwU3RUCTY6hTWFChjAwe8X8QzdkIcZB3Eo0vRQtLVpGP.7yxbjOTQBtsS28o93BGYQCE!/b&bo=gAepAwAAAAADJy8!&rf=viewer_4)            
点击删除弹出删除确认，点击确认后该条信息从数据库中删除；                
偏差：无       
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEHAl4fn2LN8YITYYtense5dwyJFJ3*7qYHDjNr4ywSkAE7y89z*8Bx*WCIotKBRNFNxTpv2JJmWDRQzce3DzU0I!/b&bo=gAepAwAAAAADJy8!&rf=viewer_4)            
测试结果：在网络良好的情况下，数据库中能够实现同步的修改、删除操作，并能够显示出最新的的藏品信息         
**新闻管理：**      
点击新闻显示所有的新闻信息；       
点击新闻链接可访问原新闻的网址；        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEJTv.PS.PHqOzQTxSsLhHxLYh.pvTu8OUuxidOy*AVBLviQmNFwfnOsFVSSfOlnWXq4pJrmYSW9a7Otv66IioAI!/b&bo=gAepAwAAAAADJy8!&rf=viewer_4)              
点击修改弹出修改界面，修改信息后点击提交，若修改成功会更新新闻信息；      
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEAj*8vB.*Fi8hjXeQpsFi4nmw1o0a6hTPoGRx.6B3FaOMTiuq2IgwdDB8LYea15YhIJZoxIQzg*wUDl0BHMBoGg!/b&bo=gAepAwAAAAADJy8!&rf=viewer_4)         
点击删除弹出删除确认，点击确认后该条信息从数据库中删除；     
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEFZhUk6p2T9L3VuUJ6jPzAYYTYwppowZ..c549X7P4BuOyi31NykL.sr2FT0FXf5SMRv.4ePiU.4eSQfn88EB*g!/b&bo=gAepAwAAAAADJy8!&rf=viewer_4)           
偏差：无            
测试结果：在网络良好的情况下，数据库中能够实现同步的修改、删除操作，并能够显示出最新的的新闻信息        
#### 数据库备份和恢复
**数据库备份：**        
点击数据库备份显示所有可备份的表；   
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEAcWm7Ky4bo3mVVvmlAJHW6MGDCTv7nikFZbLTFwXZMroaTE9dAOYwkG9.54mvFsuO2Hsk21InO6ArArnMQKVT8!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                            
点击备份弹出确认框，点击确认后服务器执行命令备份该表单；  
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEB2eox7Fzcc75i2B3C0fm6C.T17P*aZjgNnOOKq93KEl*TBD50LarWB3JlH1xOjaUku3P97jFX8BXMPxNydJklk!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                    
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEHWmQngaL6NIy1lpAYAjYW6miuTguznYehM4hdyFnNMxFQbKeXL3pZY1daEMb14Tohv7PbEaGsbBSGGyMTEyIys!/b&bo=FQKoAQAAAAADF4w!&rf=viewer_4)                
偏差：无            
测试结果：在网络良好的情况下，数据库中添加了最新的备份信息，服务器端可看到新备份的sql文件            
**数据库恢复：**        
点击数据库恢复显示所有已经备份的表；    
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEFdXzVrRmOljBuNx6ydyu88BGC07a9SfqyCJXutlr9OR0npa8X3arH3..oDce7YMeB5recvZ3NNISFEFriGbKmc!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                       
点击还原弹出确认框，点击确认后服务器执行命令还原该表单；            
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEEo453wiFwrnRBIt0PjTewx6WnOd8hJQbqUVaFZzYTOwmfBtSvox6Guf9GnVQZuJLbhf4EtKxaA0Q8DiC3mXl*0!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                
点击删除弹出确认框，点击确认后服务器执行命令删除对应的sql文件，数据库中删除该条记录                
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEEYku4UXq4x1b.pcYvuCE1YML*kHSFyDq3Np3Dp4fh1SnOt0ccI*Hko*4sSZreXUpNHNEUeEkMaHpPBlyToXhNE!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)            
偏差：无            
测试结果：在网络良好的情况下，数据库中修改了最新的备份信息，服务器端不再存在已经删除的sql文件           