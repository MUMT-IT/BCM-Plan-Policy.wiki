1.	Remote 10.4.101.16 
2.	Copy ไฟล์ฐานข้อมูล cmsLIS_backup_XXXX_XX_XX_XXXXXX_XXXXXXX.BAK ที่ได้จากการ Backup ไว้แล้วที่ C:\DatabaseBackup\cmsLIS ไว้ที่ local drive ของเครื่องที่ต้องการ restore database
3.	Login เข้า Microsoft SQL Server Management Studio ของเครื่องที่ต้องการ restore database
4.	ถ้ายังมีฐานข้อมูลชื่อ cmsLIS แล้วให้ข้ามไปทำข้อที่ 5 แต่ถ้ายังไม่มีฐานข้อมูลชื่อ cmsLIS ให้ทำการสร้างฐานข้อมูลขึ้นมาก่อน โดยคลิกขวาที่ Databases > New Database…
5.	พิมพ์ cmsLIS ในช่อง Database Name: จากนั้นคลิกปุ่ม OK
6.	เลือก Databases ชื่อ cmsLIS จากนั้นให้ผู้ใช้คลิกขวาเลือก Tasks > Restore > Database…
7.	คลิกเลือกที่ Form device: จากนั้นที่ปุ่ม …
8.	จะปรากฏหน้าต่าง Specify Backup ให้คลิกปุ่ม Add จากนั้นให้เลือกไฟล์ที่ copy มาตามข้อ 1 และคลิกปุ่ม OK
9.	ที่หน้าต่าง Specify Backup ให้คลิกปุ่ม OK
10.	คลิกที่ Check box เลือก Database ที่ต้องการ Restore อีกครั้ง
11.	จากนั้นในส่วนของ Select a page ให้คลิกปุ่มเลือก Options > Overwrite the existing database > OK
12.	จากนั้นให้รอ Progress แสดงผล 100%
13.	ระบบจะแสดงหน้าต่าง Microsoft SQL Server Management Studio ขึ้นมา เพื่อยืนยันการ Restore ข้อมูลเสร็จสิ้น จากนั้นให้คลิกปุ่ม OK

