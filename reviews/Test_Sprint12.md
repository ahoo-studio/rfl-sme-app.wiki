NewSMELink (comment_11/10/2016)

1. Join Now
	1.1 Login Info  ไม่มีส่วนของ Terms of Use และ Privacy Policy  (รายละเอียดในเอกสาร Business Requirement (SME Link)_RegisterAndLogin_Final version_28072016.doc  หน้า 26)
	
	
	1.2 Personal Profile
- การเลือก Occupation  แต่ละแบบจะมีการแสดงผลต่างกัน  รายละเอียดตาม comment จากการประชุมที่ RFl เมื่อวันที่ 19/8/2016
- การเลือก Birthday  ปี ยังคงเป็นปีตามการ set ภาษาของเครื่อง   ข้อมูลเดือนที่ให้เลือกเป็นภาษาอังกฤษ ปีก็ควรเป็น คศ (ตอนนี้เครื่องที่ test แสดงเป็น BE : พศ)

	1.3 Business Profile
		- ยังกดเมื่อ upload ภาพ logo บริษัทไม่ได้
	- Field ข้อมูลที่ต้องกรอก ต้องเป็นไปตามรายละเอียดในไฟล์ Business Requirement (SME Link)_RegisterAndLogin_Final version_28072016.doc  หน้า 35   เพราะข้อมูลที่อยู่ฝั่ง BOL มีการเก็บแยก field ตามนั้น  หากเก็บข้อมูลฝั่ง app ไม่ล้อกัน จะมีผลกับการ update ข้อมูลกลับมากเก็บที่ฝั่ง BOL ได้
			* ยังไม่มี Organization Type  (master อยู่ในไฟล์ word ที่แจ้งไว้ด้านบน)
			* ยังไม่ได้แยก field : Building Name และ Village
			* field : จังหวัด, อำเภอ, ตำบล  ยังไม่แก้เป็นภาษาอังกฤษ (ภาษาตามการ set up)
			* Post Code ยังไม่ได้ fill ให้อัตโนมัติ ตามการแก้ จังหวัด, อำเภอ, ตำบล

	* master ของนิคมอุตสาหกรรม  ทาง BOL จะส่งให้ต่อไป (ทำเป็น drop down โดยมีตัวเลือกสุดท้ายเป็น  อื่นๆ และเปิดช่องให้กรอกเพิ่มได้
	1.4 Customize Card
		- การ set privacy  ปุ่มที่ให้ set  ให้เหมือนปุ่มเลื่อนซ้าย-ขวา ของ IOS
		     
  
	1.5 Claim (pop up หลังจากเสร็จขั้นตอน Join Now)
		- ที่ pop up นี้  ตอนกด Claim Now  ระบบต้องไปเปิดหน้าที่ให้ attach เอกสาร
		- หากกดปุ่ม Later  ระบบจะต้องเช็คว่า ก่อนเข้ามาที่ pop up นี้  user คลิกมาจากปุ่มใด
			* ถ้า click มาจากปุ่ม Log in ให้เปิดหน้า Login
			* ถ้า click มาจากปุ่ม Close ให้เปิดหน้า Homepage
2. Setting
 	2.1 Business Information การ setting ยังทำได้ไม่ครบทุกชุดข้อมูล (ยังไม่มี action เมื่อกด)
- Business Contact    ตัดออก  เพราะตอนนี้ข้อมูลอยู่ในหัวข้อ Role&Official Contact
- Website & Social Media    เฉพาะ User ที่เป็น Claimer ของบริษัทนั้น จึงจะเห็น  เพราะเป็นการ set ข้อมูลโดย Claimer  เมื่อกด ให้เปิดหน้า Business Page ของบริษัทนั้นๆ ที่หน้าที่มีข้อมูล Website และ Social…
- Google Map    เฉพาะ User ที่เป็น Claimer ของบริษัทนั้น จึงจะเห็น  เพราะเป็นการ set ข้อมูลโดย Claimer  เมื่อกด ให้เปิดหน้า Business Page ของบริษัทนั้นๆ ที่หน้าที่มีข้อมูล Website และ Social…
- Manage Team    เฉพาะ User ที่เป็น Claimer ของบริษัทนั้น จึงจะเห็น  เพราะเป็นการ set ข้อมูลโดย Claimer  เมื่อกด ให้เปิดหน้า Links -> My Team
- Page Privacy Setting (VIP) ให้ dim ไว้ก่อน 
- Privacy Setting  
	2.2 Setting -> Default Language ยังเลือกเปลี่ยนไม่ได้ (เป็นการเปลี่ยนเฉพาะภาษาของข้อมูลที่แสดงบนระบบ  ส่วนของ menu และหัวข้อต่างๆ มีแค่ภาษาอังกฤษภาษาเดียว)
	2.3 Notification ยังเลือกเปลี่ยนไม่ได้	
Notification  เป็นการเลือกว่าจะให้ระบบแจ้งเตือนเรื่องอะไรบ้าง (ใช้การเลือกแบบเลื่อน on/off  เหมือนของ ios)
	 	- Links (Request and Response)
		- Follow (Request and Response)
		- Like (Post, Product, . . . )
		- Share (Post, News, Explore, Product, . . .)
		- Chat
		- Loan Request (Request and Status)
	2.4 Privacy ยังเลือกเปลี่ยนไม่ได้
Privacy  ให้กำหนดความเป็นส่วนตัวในการ Links, Chat, Contact, . . .	
		- Links  เลือกให้ user อื่น สามารถ request Links ถึงเราได้หรือไม่
		- Chat  เลือกให้ user อื่น สามารถส่ง Chat ถึงเราได้หรือไม่
		- Contact  เลือกให้ user อื่น สามารถส่ง Contact ถึงเราได้หรือไม่
3. Search  จะต้อง search ด้วย Product ได้ด้วย (PD Text) -> BOL เตรียมข้อมูลสำหรับ search ให้

4. Filter  Status และ Industry ยังใช้ filter ไม่ได้  (Status = Active/Inactive และ Industry = 5 Group)  

5. Return Result  ส่วนที่แสดง Industry ยังไม่ได้แสดง Group Industry (5 group)
6. Business Page  ยังไม่เรียบร้อย (เมื่อแก้ไขเรียบร้อย จะ check อีกครั้ง)
	6.1 การจัดวาง Sub Menu : Home, Profile, Director, ……
	6.2 การแสดง Claimer / Employee 
                    
7. Relationship
	7.1 การแสดง logo บริษัท (แสดงตัวอักษรแรกของชื่อบริษัท กรณีไม่มี logo  ให้แสดงเหมือนที่หน้า Return Result  ตอนนี้แสดงตัวอักษรใหญ่มาก)

8. Links  ยังไม่ได้ทดสอบ  
9. Chat  ยังไม่ได้ทดสอบ  เพราะยัง dev ไม่เสร็จ
