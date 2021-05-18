学生表
name-string-学生名字  
grade-int-年级  
sId-string-学号

课程信息的数据格式：  
className-string-课程的名字  
classId-string-课头号  
classStartWeek-string-课程开始(年+周,源自于momentjs格式,以下类推)
classEndWeek-string-课程结束  
classWeeklySchedule-String-json字符串，课程的授课周期和时间  
classWeek-string-数组转string，授课的周  
teacher-string-保存老师的id  
haveExprement-bool-是否有实验课

课程-学生的表  
classId-string-课头号  
studentId-string-学生学号  
label-string-学生标签（课代表啥的例如）  

课程授课记录表  
classId-string-课头号  
date-Date-授课日期  
abstract-string-主要内容  
detail-string-详细备注  
contentLabel-string-课程内容标签  

