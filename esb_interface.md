# xiaoer esb document


## 01 获取职位列表接口(含热门职位列表,推荐职位列表，收藏职位列表，浏览职位列表)

* URL:
http://140.207.168.154:9588/xiaoer/getJobListByType                   

* 参数:
type:00010001热门,00010002推荐,00010003收藏，00010004浏览  (默认不填 则是推荐=00010002)

* desc
1. name:职位名称;
1. salary:薪水;
1.  weal:福利;
1.  cnameAddr:公司名+地址;
1.  distance:距离;
1.  positionLevel:职位紧急程度 (一般,加急,火急);
1.  sPic:职位介绍缩率图;

* json demo
eg:[ {
  "id" : 1,
  "version" : null,                             
  "createDate" : null,                          
  "createUserId" : null,                        
  "editDate" : null,                            
  "editUserId" : null,                        
  "name" : "洗碗工",                                                                          
  "salary" : "3500元/月",                                                                     
  "weal" : "餐补,住房补",                                                                     
  "cnameAddr" : "麦德龙 (张江店)",                                                           
  "distance" : "1.3km",                                                                       
  "positionLevel" : null,                                                                     
  "sPic" : "http://tupian.baike.com/a4_48_54_01300000184180121751549799188_jpg.html",         
  "memo2" : null,
  "memo3" : null
}]



## 02 获取职位详情接口: 
* URL:http://140.207.168.154:9588/xiaoer/getJobDetailInfoById
* 参数:jobId(由joblist提供)
* 字段说明：(introduction:企业介绍, requiree:职位要求,bpic:职位大图片地址; 其他字段参见01接口)
* JSON
{
  "id" : 6,
  "version" : null,
  "createDate" : null,
  "createUserId" : null,
  "editDate" : null,
  "editUserId" : null,
  "name" : "大堂经理",
  "weal" : "餐补，交通补，三金五险,住房补",
  "requiree" : "1、带领员工认真做好餐前准备，确保质量标准；2、正式开餐后，督导服务员认真做好服务工作并亲自参加服务工作；3、及时跟踪、检查台面，对不合格的地方进行指正、改正；4、及时对餐台上菜速度、情况了解，及时催菜；5、餐后组织服务员及时清台，整理好餐厅桌椅卫生，保持餐厅整洁和环境良好；6、督导服务员认真落实酒店与部门规章制度；7、搞好本班组与其他班组的协调；8、做好班组员工考勤、培训工作。",
  "contName" : "九把刀",
  "contTel" : "1388888888",
  "addr" : null,
  "coordinate" : null,
  "salary" : "7500元/月",
  "positionLevel" : null,
  "memo" : null,
  "memo2" : null,
  "memo3" : null,
  "introduction" : "广州市展辉电子有限公司隶属柏力集团， 占地面积3.5万平方米，建筑面积5万平方米，是集研制、开发、生产、销售于一体的高科技企业，总部在香港，国内有多个生产基地，销售网络遍布世界各国，集团业务主要有：",
  "bpic" : "http://tupian.baike.com/a4_48_54_01300000184180121751549799188_jpg.html",
  "new" : false
}


## 03 职位申请接口
* URL:http://140.207.168.154:9588/xiaoer/resumeDelivery?jobId=1&candidateId=1
* 参数:jobId投递职位ID,candidateId应聘者ID(登陆后带入)

## 03 发送短信接口
* URL:http://140.207.168.154:9588/xiaoer/sendSMSByType?receiver=13
* 参数: