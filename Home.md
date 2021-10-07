# Technical Design Document

**Incremental Game**


# Content version history

| Time      | Ver | Author  | Changes/improvement  |
| --------- | --- | ------  | -------------------- |
| 6/10/2021 | 0.0 | Devaldi | Initial Document |
| 7/10/2021 | 0.1 | Devaldi | Introduction & Technical Content | 
| 7/11/2021 | 0.2 | Devaldi | Pembuatan Game Save Lokal| 
| 7/12/2021 | 0.3 | Devaldi | Penambahan Fungsi Save Firebase | 		

# 1. Introduction #
Incremental Game merupakan game yang dikenal sebagai game clicker, game mengklik, atau game ketuk, adalah game video yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. Game ini akan memiliki sistem upgrade item untuk meningkatkan 
kemampuan dalam game, Game ini mampu menyimpan data permainan secara offline dan online dengan menggunakan Firebase.
## 1.1 Purpose & Objective
Incremental Game ditargetkan untuk pemain casual, terutama penggemar game passive clicker agar dapat dimainkan disela-sela aktifitas para pemain. Target utama dalam game ini mendapatkan score dan koin sebanyak mungkin dibantu dengan fitur upgrade. Pemain dapat memilih fitur mana yang mau ditingkatkan dengan memiliki cukup koin.
## 1.2 Project Scope
Fitur yang diimplementasi pada game ini
* Tap / Click
* Auto-collect system
* Upgrade level
* Audio
* Unlock resources
* Achievement
* Load from local
* Load from cloud firebase
# 2 Technical Overview
## 2.1 Target System Requirements

**Platform/OS**: Android Nougat 7.0 API Level 24
**RAM**: 512 MB

## 2.2 Tools Used

| Users      | Tool               | Use                       |
| ---------- | ------------------ | ------------------------- |
| Prog | Unity              | 2018.3.3f1                |
| Prog | OpenJDK            | jdk_v1.8.0 and jre_v1.8.0 |
| Prog | Firebase SDK for Unity  | 8.3                          |
| Prog | Visual Studio Code  | 1.60.0                          |		
		
## 2.3 Engines & Middleware
Unity 2018.3.3f

## 2.4 File Format
| File type | Extension | Description       |
| --------- | --------- | ----------------- |
| Assets    | .png      | Image asset       |
| Scripts   | .cs       | Game script |
| Audio | .wav or .mp3       | Audio asset |
		
		

## 2.5 Technical Code
### 2.5.1 Technical specification
| Type                 | Description |
| -------------------- | ----------- |
| Platform             | Android     |
| Programming Language | C#          | 

# 3. Technical Feature
## 3.1 Auto Collect Coin
Pada game, koin akan selalu dihasilkan dengan cara tap playfield game namun itu akan membuang waktu yang cukup lama untuk mengumpulkan koin sebanyak mungkin.

**Solution 1**     
Pada game diberikan fitur autocollect system, dengan fitur itu meski pemain tidak tap area bermain tetap bisa mendapatkan pemasukan koin meski dengan jumlah yang ditentukan oleh system autocollect tsb.

**Solution 2**    
Pada game diberikan fitur upgrade item, dengan ini pemain mampu meningkatkan system autocollect bahkan bisa mendapatkan pendapatan koin dalam sekali klik dengan jumlah banyak berdasarkan level peningkatan item yang sudah dibeli sebelumnya.

**Selected Implementation**     
Solusi kedua tampak lebih memiliki sisi FUN terdahadap pemain yang mana bisa meningkatkan kemampuan tap dalam mengumpulkan koin dengan berinteraksi langsung kepada game.

## 3.2 Achievement
Player dapat mendapatkan achievement saat kondisi yang dibutuhkan terpenuhi

**Solution 1**
Menggunakan singleton berupa "AchievementManager" yang mengatur dan mencek kondisi untuk achievement, dan juga bertugas untuk memberi informasi (dapat berupa UI maupun Audio) bahwa player telah men-unlock achievement.     

**Solution 2**     
Menggunakan event, ini adalah salah satu implementasi dari observer pattern namun built-in pada bahasa C# dan Unity. Event tersebut akan di-invoke saat kondisi yang dibutuhkan terpenuhi dan membuat semua listener merespon event tersebut. Listener dapat berupa "UIController" maupun "AudioController" untuk memberikan informasi bahwa player telah men-unlock sebuah achievement.

**Selected Implementation**     
Implementasi yang dipilih adalah menggunakan singleton, karena scope project sudah tidak membutuhkan event yang memiliki banyak listener, menggunakan singleton dapat memudahkan proses development karena tidak harus membuat semua listener.

## 3.3 Save System (Local)
**Solution 1**      
Menggunakan Unity PlayerPrefs, PlayerPrefs memungkinkan untuk menyimpan data berupa Key-Value pair, dan lokasi untuk penyimpanannya sudah didefinisikan oleh Unity. Namun cara ini hanya dapat digunakan untuk data primitif (string, float dan int).
  
**Solution 2**        
Menggunakan File, dengan cara ini data yang disimpan dapat berupa object yang kompleks juga file format dapat disesuaikan dengan kebutuhan. Namun cara ini membutuhkan waktu untuk mengimplementasinya.

**Selected Implementation**     
Implementasi yang dipilih adalah menggunakan PlayerPrefs, cara ini mudah untuk digunakan, dan cocok pada scope game ini yang tidak membutuhkan data yang terlalu kompleks.

## 3.4 Save System (Cloud)
**Solution 1**
Menggunakan server dan database yang dibuat sendiri. Membutuhkan waktu untuk membuat servernya, namun spesifikasi server dapat disesuaikan dengan kebutuhan.     

**Solution 2**    
Menggunakan cloud service provider, seperti firebase. Membutuhkan SDK yang didapat dari providernya, juga harus mengikuti dengan EULA yang dimiliki provider, dan juga berbayar walaupun memiliki fitur gratis yang terbatas.

**Selected Implementation**      
Implementasi yang dipilih adalah menggunakan firebase. Karena scope gamenya hanya membutuhkan untuk menyimpan data sederhana, dan menggunakan fitur gratis yang disediakan firebase sudah cukup.
# 4. Technical Design
## 4.1 Class Diagram
![Class Diagram](https://user-images.githubusercontent.com/19890311/136327312-8e39fb0f-41dd-4b8f-9981-68db6df078a7.png)
## 4.2 Activity Diagram
![Activity Diagram](https://user-images.githubusercontent.com/19890311/136327315-eb675afd-5f34-470f-9b9d-e77f68a9de62.PNG)
![1](https://user-images.githubusercontent.com/19890311/136327321-db468c13-2860-4e43-83e1-c9f6e6ef7f14.png)
# 5. Administrative Data
Firebase Account : hackmedev@gmail.com
