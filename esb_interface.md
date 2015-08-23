# xiaoer esb document


## 01 获取职位列表接口(含热门职位列表,推荐职位列表，收藏职位列表，浏览职位列表)

* URL:
http://140.207.168.154:9588/xiaoer/getJobListByType                   

* 参数:
type:00010001热门,00010002推荐,00010003收藏，00010004浏览  (默认不填 则是推荐=00010002)
customerId:客户ID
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
* 参数:jobId(由joblist提供) ;customerId:客户ID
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
* 参数:jobId投递职位ID,candidateId应聘者ID(登陆后带入);customerId:客户ID

## 04 发送短信接口
* URL:http://140.207.168.154:9588/xiaoer/sendSMSByType?receiver=13000000000&smsType=00010001&smsInfo=%E7%9F%AD%E4%BF%A1%E6%B5%8B%E8%AF%95
* 参数:receiver接受者;smsType=00010001 注册短信
json{
  "success" : true,
  "message" : "短信发送成功！",
  "attachment" : null
}


## 05 获取合同列表接口
* URL:http://140.207.168.154:9588/xiaoer/getContractListByCid
* 参数:customerId
json:{
  "success" : true,
  "message" : null,
  "attachment" : [ {
    "company" : "2015-01-10",
    "office" : "储备店长",
    "address" : "传奇广场",
    "contractDate" : null
  }, {
    "company" : "2013-03-10",
    "office" : "服务员",
    "address" : "传奇广场",
    "contractDate" : null
  }, {
    "company" : "2014-01-11",
    "office" : "服务员",
    "address" : "传奇广场",
    "contractDate" : null
  } ]
}

## 06 获取合同详情列表接口
* URL:http://140.207.168.154:9588/xiaoer/getContractDetialByCid
* 参数:customerId 客户ID ; contractId = 合同ID
* 参数说明:
corporate;// 法人
principalA;// 委托人
partyA甲方
partyB乙方
principalB;// 紧急联系人
principalBTel;// 紧急联系人
probationStartDate;// 试用期开始时间
probationEndDate;// 试用期结算时间
officialStartDate//正式合同开始时间
officialEndDate//正式合同结束时间
department部门
post职位
workplace工作地点
workingTime一周工作时间
probationSalary;//试用期薪水
OfficialSalary;//正式薪水
baseSalary;//基本薪水
otherSalary;//其他薪水



Json:
{
  "success" : true,
  "message" : null,
  "attachment" : {
    "contractInfo" : "1、试用期：&nbsp;自_____年_____月_____日起至_____年_____月_____日止。&nbsp;2、合同期限：&nbsp;合同自_____年_____月_____日起至_____年_____月_____日止。&nbsp;&nbsp;第二章&nbsp;工作内容与工作地点&nbsp;1、根据甲方工作需要和乙方自身技能特点，甲方聘用乙方在_________部门从事_________&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;岗位（工种）工作，工作地点在__________范围内。&nbsp;2、乙方工作内容界定以岗位职责说明书和甲方布置的阶段性或临时性工作要求为准。&nbsp;&nbsp;第三章&nbsp;工作时间与休息休假&nbsp;1、甲方实行标准工作制，每日工作不超过8小时，每周工作不超过_____小时。&nbsp;2、乙方应在规定的正常工作时间内完成本职工作，甲方不鼓励乙方加班。甲方安排乙方加班，应符合法律、法规的规定。甲方安排乙方延长工作时间又不能安排补休的，应支付不低于工资的150%的工资报酬；甲方安排乙方休息日工作又不能安排补休的，应支付不低于工资200%的工资报酬。甲方安排乙方法定节假日工作的，应支付不低于工资的300%的工资报酬。3、甲方对于国家规定的法定节假日、女员工生育假、带薪休假等休假应按照劳动法要求执行。甲方根据实际工作情况酌情安排乙方婚丧假期、女员工哺乳假、病假等。但乙方计划性的休假如生育假、带薪年假、婚假等应提前至少30天申请以便甲方安排工作，如遇直系亲属亡故、本人生病以及不可预见性的情况可临时申请临时安排。   第四章 劳动报酬  1、双方根据甲方《薪酬管理制度》规定确定乙方岗位工资。甲方根据乙方现任职务和工作岗位，试用期工资为______元/月，约定工资为_______元/月（其中基本工资_______元，其他为岗位工资_____元）。个人所得税由乙方承担，并由甲方在工资发放时代扣代缴。 2、乙方应发工资扣除个人应付费用后在次月10日以货币形式支付。遇不可抗力导致延迟发放须提前1个工作日说明。",
    "partyA" : "肯德基",
    "companyName" : "肯德基",
    "corporate" : "张胜男",
    "principalA" : "张三",
    "partyB" : "李四",
    "jobSeeker" : "服务员",
    "tel" : "13000000000",
    "scardId" : "511321000000000000000",
    "address" : "上海碧波路912弄",
    "principalB" : "张海南",
    "principalBTel" : "15000000000",
    "probationStartDate" : "2015-08-15",
    "probationEndDate" : "2015-12-15",
    "officialStartDate" : "2015-12-15",
    "officialEndDate" : "2015-12-15",
    "department" : "炸鸡部",
    "post" : "服务员",
    "workplace" : "张海浦东新区张东路",
    "workingTime" : "40",
    "probationSalary" : "5500.00",
    "baseSalary" : "6000.00",
    "otherSalary" : "1500.00",
    "officialSalary" : "7500.00"
  }
}


