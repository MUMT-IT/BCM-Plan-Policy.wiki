# การ Restore ฐานข้อมูล LIS (SQL Server)
1. Copy ไฟล์ฐานข้อมูล LIS_backup_YYYYMMDDhhmm.bak ที่ได้จากการ Backup ไว้แล้วที่ \\10.4.101.5\SI-Backup\Database\LIS\NetBakData\adisak@MTOPD\Disk D\LIS MSSQL BACKUP หรือ \\10.51.1.5\SI-Backup\Database\LIS\NetBakData\adisak@MTOPD\Disk D\LIS MSSQL BACKUP ไว้ที่ local drive ของเครื่องที่ต้องการ restore database

2. Login เข้า Microsoft SQL Server Management Studio ของเครื่องที่ต้องการ restore database
3. ถ้ายังมีฐานข้อมูลชื่อ LIS แล้วให้ข้ามไปทำข้อที่ 5 แต่ถ้ายังไม่มีฐานข้อมูลชื่อ LIS ให้ทำการสร้างฐานข้อมูลขึ้นมาก่อน โดยคลิกขวาที่ Databases > New Database… 
4. พิมพ์ LIS ในช่อง Database Name: จากนั้นคลิกปุ่ม OK
5. เลือก Databases ชื่อ LIS จากนั้นให้ผู้ใช้คลิกขวาเลือก Tasks > Restore > Database…
6. คลิกเลือกที่ Form device: จากนั้นที่ปุ่ม …
7. จะปรากฏหน้าต่าง Specify Backup ให้คลิกปุ่ม Add จากนั้นให้เลือกไฟล์ที่ copy มาตามข้อ 1 และคลิกปุ่ม OK
8. ที่หน้าต่าง Specify Backup ให้คลิกปุ่ม OK
9. คลิกที่ Check box เลือก Database ที่ต้องการ Restore อีกครั้ง
10. จากนั้นในส่วนของ Select a page ให้คลิกปุ่มเลือก Options > Overwrite the existing database > OK
11. จากนั้นให้รอ Progress แสดงผล 100%
12. ระบบจะแสดงหน้าต่าง Microsoft SQL Server Management Studio ขึ้นมา เพื่อยืนยันการ Restore ข้อมูลเสร็จสิ้น จากนั้นให้คลิกปุ่ม OK