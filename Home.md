Technical Design Document
 [ Incremental Game Firebase]

 
Content version history

Time	Ver	Author	Changes/improvement
03-10-2021	0.0	Farid	Update README.md
03-10-2021	0.0	Farid	Initial Document Project di bagian
Branches.
03-10-2021	1.0	Farid	Initial Commit Assets Build Gameplay Incremental Firebase di
                                bagian Releases.


Table of Content
Template Version history1
Content version history2
Table of Content3
1Introduction4
2Technical Overview4
2.1Target System Requirements4
2.2Tools Used4
2.3Engines & Middleware5
2.4File Format5
2.5Technical Code5
3Technical Feature5
3.1Feature A5
3.2Feature B6
4Technical Design6
4.1System Architecture6
4.2Class Diagram7
4.3Database Diagram8
5Administrative Data8
5.1Server8
5.2Database8
5.3Other8
6Reusable Codes8
6.1FB Module8
6.2Blablabla Module9
7Other Notes9
￼
 
1	Introduction
	Incremental game merupakan sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Inzcremental, juga dikenal sebagai game clicker , game mengklik (di PC) atau game ketuk (di game seluler), adalah video game yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. " Penggilingan " ini menghasilkan mata uang dalam game pemain yang dapat digunakan untuk meningkatkan tingkat perolehan mata uang.
1.1	Purpose & Objective
	Incremental Game ditargetkan untuk pemain casual, terutama penggemar game Tap tap agar dapat dimainkan di sela-sela aktifitas para pemain.
Target utama dalam game ini adalah untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Di game ini akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.


1.2	 Project Scope

Pada game ini akan diimplementasikan fitur-fitur berikut:
•	 Area Tap player 
•	Gold information
•	Auto collect information
•	Upgrade and unlocked Resource dengen meng-klik button level yang tersedia
•	Information acvhievement Unlocked
•	Dapat berlanjut Ketika game ini disimpan kedalam Firebase/Ketika kita pilih Load From Cloud.

2	Technical Overview
2.1	Target System Requirements
Platform/OS: Android 4.1 API Level 16
RAM: 512MB
2.2	Tools Used
Users	Tool	Use
Programming	Java SDK	Jdk_v8.3.0 dan Jre_v8.3.0
Programming	Unity	Ver 2018.3.3f1
Programming	Unity Setup Android Support	Ver 2018.3.3f1
Programming	Firebase Analiytics &Storage	Dotnet4 v8.3.0
		
		

2.3	Engines & Middleware
Deskripsi mengenai engine yang akan digunakan dan middleware jika bila diperlukan

Game ini akan dibuat dengan menggunakan Unity2D game engine. Physics dalam game pun akan menggunakan fitur Physics2D dari Unity untuk mempermudah pengerjaan.
2.4	File Format
File type	Extension	Description
Assets	.png	Image used in game
Code Script	.cs	Game Script
SFX	.mp3/.ogg	Sound in game
SDK	.json	Google services/Implementation game
into firebase
Build	.apk	StandAlone Application Android

2.5	Technical Code
2.5.1	Technical specification
Type	Description
Platform :	Android Mobile
Programming Language :	C#
OS Version :	Android 4.1 API Level 16

 
3	Technical Feature
3.1	Button Klik Objek
Penjelasan fitur dan problem yang dihadapi, dan solusinya
	Pada game, objek-objek seperti Coin, Upgrade dan Achievement akan terpengaruh pada Klik Button, sehingga Button Coin, Upgrade tidak akan bisa di klik, ketika dimainkan
3.1.1	Implementation 1 - Physics 2D Unity  
Technical klik untuk menyelesaikan fitur ini.
	Setiap game object akan diberikan komponen Rigidbody2D. Komponen ini akan mensimulasikan Physics2d pada Unity, termasuk dengan gaya gravitasi.
3.1.2	Solution 2
Technical klik lainnya yang dapat digunakan untuk menyelesaikan fitur yang ada
Ex.
	Membuat script yang akan mensimulasikan pengklikan dengan mengimplementasikan rumus fisika ke dalam script dan menambahkan script ke setiap game object.
3.1.3	Selected Implementation
Solusi yang dipilih dan alasannya
	Physics2D dari Unity akan digunakan untuk mensimulasikan pengklikan pada setiap objek game yang membutuhkan. Dengan menggunakan Rigidbody2D, selain Klik, kita juga dapat mengatur komponen physics lainnya dari sebuah objek, misalnya Notifikasi Achievement ketika button upgrade/membuka objek lain.
3.2	Coin
Penjelasan fitur dan problem yang dihadapi, dan solusinya
	Pada game ini, kita akan menggambarkan Coin Ketika di klik.
3.2.1	Implementation 1 - Instantiate image object  
	Image dari Coin akan diinisiasi dengan menginisiasi objek baru yang memiliki komponen image dari Coin setiap x seconds.
3.2.2	Implementation 2 - Coin renderer
	Menambahkan komponen CoinRenderer pada Coin yang akan kita klik agar menambah suatu objek angka yang akan menaikan gelar/jabatan


3.2.3	Selected Implementation
Solusi yang dipilih dan alasannya
	Inisiasi gameobject dengan image Coin akan digunakan Ketika coin di klik. Hal ini dikarenakan Coin yang diinginkan bersifat statis (tidak terus bergerak mengikuti Coin). Selain itu ukuran Coin yang dihasilkan oleh CoinRenderer lebih mudah untuk diubah sesuai dengan ukuran yang diinginkan.

4	Technical Design
4.1	 Class Diagram

 https://scratched-waitress-02f.notion.site/Class-Diagram-Activity-Diagram-131452ccfeda49ab974119789f5b3bf9


4.2	 Activity Diagram

 https://scratched-waitress-02f.notion.site/Class-Diagram-Activity-Diagram-131452ccfeda49ab974119789f5b3bf9


5	Administrative Data
5.1	Server
Item	Value	Note
Host IP		
Domain name		
Username		
Password		
5.2	Database
Item	Value	Note
Host IP		
Domain name		
Server username		
Sserver password		
DB username		
DB password		
5.3	Other
Item	Value	Note
Google store account		
Apple developer id		
Username		
Password		

6	Reusable Codes
Dokumentasikan seluruh reusable code dalam project bila ada.









6.1	Object Pools Module
6.1.1	Description
1.1.1	Description
Modul ini digunakan untuk mengimplementasikan konsep object pooling. Misalkan object pooling untuk game object meteor pada Space Shooter tutorial Unity. Modul ini dapat menginisiasi objek sejumlah N (bergantung pada nilai yang dimasukkan oleh developer), kemudian menentukan apakah pools akan terus bertambah jika objek yang dibutuhkan melebihi jumlah objek yang terdapat dalam pools. Setelah objek selesai digunakan, maka objek akan dikembalikan ke dalam pools agar dapat digunakan untuk kebutuhan yang mendatang.
Modul ini terdiri dari class bernama ObjectPools.cs. 

6.1.2	How to Use

7	Other Notes
Notes lain yang perlu dicatat dalam project yang ada.
dapat dilihat pada tugas Shapter-8, link ada dibawah :
https://github.com/faridtaufik/incrementalgamefirebase.git

