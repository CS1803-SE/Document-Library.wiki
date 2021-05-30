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
