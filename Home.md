 
1.การติดตั้งjerkins จำเป็นต้องใช้ java เวอร์ชั่นเก่าเช่น java version 11.0.10

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture1.png)
 
2.ไปตามที่อยู่ไฟล์ของjerkinsเพื่อรับรหัสผ่าน

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture2.png) 

3.กด install suggested plugins

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture3.png)

4. รอ install ให้เสร็จ

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture4.png)
 
5.กรอกข้อมูล user

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture5.png)
 
6.เข้าสู่หน้า Jerkins

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture6.png)

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture7.png)
 
7.กด new item เพื่อ สร้าง file ใหม่ แล้วเลือก Freestyle project ทดสอบการ Pull Code จาด Git

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture8.png)
 
8.นำลิงค์ที่อยู่ของ Git Hub ที่ต้องการมาใส่ ใส่ที่อยู่ของ Git Hub ลงไปใน Source code management เลือก Git

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture9.png)

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture10.png)
 
9.เปลี่ยนbranch ให้เป็นmain แล้วกด Save

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture11.png)

10.กด Build now และ กดที่Build  History ล่าสุด

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture12.png)
 
11.ที่ output console สามารถpull code ได้ปกติ
 
![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture13.png)

12.ทดสอบการ compile code ภาษาpython โดยสร้างไฟล์ใหม่และเลือกการทำงานแบบ pipeline

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture14.png)
 
13.ให้Pipeline Definition เป็น pipeline script from SCM

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture15.png)
 
14.ใช้ visual studio code ที่เชื่อมกับ Jenkins และ dowmload python จะสามารถ รันได้

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture16.png) 
 
15.ติดตั้ง Robotfram work plugin โดยกด Manage Jenkins แล้วเลือก Manage Plugins

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture17.png)

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture18.png)

16.ค้นหา Robotframeworkแล้วทำการ Download

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture19.png) 

17.ทดสอบJenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้กดที่ new item แล้วเลือก Freestyle project 

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture20.png)
 
18.เลือก build ที่ทำการ Execute Windows batch command ได้ เพื่อให้ทำการ batch commandนำที่อยู่ของ Project Robot มาใส่เพื่อทำการ Execute Windows batch command
 
![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture21.png)

![](https://github.com/Napatkhamsing/Assignment-1/blob/main/image_jenkins/Picture22.png)





