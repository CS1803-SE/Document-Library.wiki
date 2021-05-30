<!-- TOC -->

- [1.引言](#1引言)
  - [1.1编写目的](#11编写目的)
  - [1.2背景](#12背景)
- [2.测试概要](#2测试概要)
  - [2.1测试环境与配置](#21测试环境与配置)
- [3.系统测试详情](#3系统测试详情)
  - [3.1登录及注销](#31登录及注销)
  - [3.2用户管理](#32用户管理)
  - [3.3讲解审核](#33讲解审核)
  - [3.4数据管理](#34数据管理)
  - [3.5数据库备份和恢复](#35数据库备份和恢复)
  - [4.测试评估](#4测试评估)

<!-- /TOC -->
# 1.引言
## 1.1编写目的
本测试报告为博物馆平台后台管理子系统的测试报告，目的在于总结测试阶段的测试以及分析测试结果，描述系统是否符合需求。预期参考人员包括用户、测试人员、开发人员、项目管理者。          
测试工具：笔记本电脑。        
## 1.2背景          
测试软件名称：后台管理子系统
测试人员：宋宜炜      
测试时间：2021-5-13至2021-5-19      
# 2.测试概要
## 2.1测试环境与配置
**服务器基本配置：**        
选用阿里云的轻量应用服务器      
内存：2GB           
系统盘：40GB            
操作系统采用CentOS7.3       
**应用部署：**          
Web服务器选用Apache      
数据库选用mysql5.7.34   
# 3.系统测试详情
## 3.1登录及注销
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
## 3.2用户管理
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
## 3.3讲解审核
**审核视频：**        
点击未审核，会显示所有待审核的讲解记录；                
点击视频链接可以观看用户提交的视频；                
点击右侧审核可以选择通过或者不通过，审核后记录移动到已审核列表中；       
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEF8EVzXAizE1nmpGua*1jd3fl1XXhSfEZtkTe*SCfdyT9WQ.jyrBDQpmqZBTxVePy9tVGkvZ5VUaQRCocjiXP7k!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)        
点击已审核，可查看所有审核记录；        
![avatar](http://m.qpic.cn/psc?/V54BUAbS1L5l5C3cWE180H8yAN3cZNSD/TmEUgtj9EK6.7V8ajmQrEKfIfpQmSkBOtW2iZkHg342qbzwjJoCFj1D0p69AWtzJ0I89VNmrncaLm7nr9pUbjpaY*FlCegEyXNFRVTpqW.o!/b&bo=gAepAwAAAAADFx8!&rf=viewer_4)                
偏差：无                
测试结果：在网络良好的情况下，数据库中能够实现同步的修改、删除操作，并能够显示出最新的的未审核和已审核信息                    
## 3.4数据管理     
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
## 3.5数据库备份和恢复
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
## 4.测试评估
需求分析中的基本功能全部实现，但是对于用户的一些隐含的要求（如搜索功能等）未能完成，在管理大量数据时未免有些不便。受时间限制，工作也只能到此为止，但是开发过程中的问题是我们一定要牢牢记住的。


