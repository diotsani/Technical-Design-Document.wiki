# **Technical Design Document**

![](RackMultipart20211007-4-kfkqpm_html_16f89748a8082b37.png)

# **[Incremental Game]**

**Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **12 September 2021** | 0.0 | Dio | Tahap pembuatan Incremental Game |
| **4 Oktober 2021** | 0.1 | Dio | Setup Save/Loda User Progress (Local &amp; Cloud) |
| **5 Oktober 2021** | 0.2 | Dio | Setup and Fire Analytics |

**Table of Content**

[Template Version history](about:blank)[1](about:blank)

[Content version history](about:blank)[2](about:blank)

[Table of Content](about:blank)[3](about:blank)

[1Introduction](about:blank)[4](about:blank)

[2Technical Overview](about:blank)[4](about:blank)

[2.1Target System Requirements](about:blank)[4](about:blank)

[2.2Tools Used](about:blank)[4](about:blank)

[2.3Engines &amp; Middleware](about:blank)[5](about:blank)

[2.4File Format](about:blank)[5](about:blank)

[2.5Technical Code](about:blank)[5](about:blank)

[3Technical Feature](about:blank)[5](about:blank)

[3.1Feature A](about:blank)[5](about:blank)

[3.2Feature B](about:blank)[6](about:blank)

[4Technical Design](about:blank)[6](about:blank)

[4.1System Architecture](about:blank)[6](about:blank)

[4.2Class Diagram](about:blank)[7](about:blank)

[4.3Database Diagram](about:blank)[8](about:blank)

[5Administrative Data](about:blank)[8](about:blank)

[5.1Server](about:blank)[8](about:blank)

[5.2Database](about:blank)[8](about:blank)

[5.3Other](about:blank)[8](about:blank)

[6Reusable Codes](about:blank)[8](about:blank)

[6.1FB Module](about:blank)[8](about:blank)

[6.2Blablabla Module](about:blank)[9](about:blank)

[7Other Notes](about:blank)[9](about:blank)

￼

1. **Introduction**

Incremental game merupakan sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Pada game ini akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player dan membuat sistem Auto Collect Resource. Game ini mengimplementasikan Unlock, Upgrade Resource dan Achievement dalam game.

  1. _ **Purpose &amp; Objective** _

Incremental Game memiliki tujuan uncuk memperoleh gold sebanyak mungkin yang memperkaya player. Objective game ini adalah memperkaya atau memperbanyak gold player yang digunakan untuk mengunlock dan mengupgrade Resource supaya gold yang diperoleh atau dihasilkan lebih besar.

  1. _ **Project Scope** _

Pada game ini akan diimplementasikan fitur-fitur berikut:

- Membuat sistem Auto Collect Resource pada Incremental Game.
- Membuat sebuah Singleton pada script.
- Membuat fungsi Tap Tap untuk collect resource beserta angka output yang ditampilkan.
- Mengimplementasi fitur Unlock dan Upgrade Resource.
- Memahami cara kerja dan implementasi Achievement dalam Game.

1. **Technical Overview**
  1. _ **Target System Requirements** _

**Platform/OS** : Android 4.1 API level 16

**RAM** : 512MB

  1. _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Java SDK | **jdk\_v1.8.0 and jre\_v1.8.0** |
| **Prog** | Unity | **Ver 2018.3.6f1** |

  2. _ **Engines &amp; Middleware** _

Game ini akan dibuat dengan menggunakan Unity2D game engine.

  1. _ **File Format** _

| **Assets** | .png | Image used in gametion |
| --- | --- | --- |
| **Code Script** | .cs | Game script |
|
 |
 |
 |

  1. _ **Technical Code** _
    1. **Technical specification**

| **Platform:** | Android Mobile Programming |
| --- | --- |
| **Programming language:** | C# |
|
 |
 |

1. **Technical Feature**
  1. _ **Fitur Create Auto-Collect System pada game** _

_Ketika game dimulai/dimainkan maka fitur auto collect gold akan otamtis berjalan Penjelasan fitur dan problem yang dihadapi, dan solusinya_

    1. **Solution 1 Game Manager**

Setelah membuat UI Text Gold info dan Auto Collect info, kompenen itu akan memunculkan pop up text tersebut. Membuat object game manager dan menambahkan script kedalam game manager untuk mengatur kedua pop up text dapat berfungsi

    1. **Solution 2**

Membuat script yang berbeda-beda untuk Gold info dan Auto Collect dan menambahkan script ke setiap game object tersebut

    1. **Selected Implementation**

Game manager akan digunakan untuk mengsimulasikan auto collect system, dengan menggunakan game manager akan lebih mempermudah mengatur banyak fitur-fitur.

  1. _ **Fitur Achievement** _

_Saat kita mencapat goal tertentu atau mengupgrade resources maka akan muncul pop achievement tersebut._

    1. **Solution Achievement Controller**

Membuat game object image dan memliki child UI Text sebagai pop up text. _Menambahkan script Achievement controller__pada game object tersebut untuk memunculkan pop up achievement ketika achievement berhasil dicapai dan menambahkan beberapa kode pada script ResourceController_

    1. **Solution 2**

Menambahkan beberapa kode pada script game manager untuk mengatur pop up achievement controller.

    1. **Selected Implementation**

_Menambahkan script Achievement controllerpada game object tersebut karena pop up achievement memiliki variable yang cukup banyak, jika kita memakai game manager maka tidak akan teratur_

  1. _**Save/Loda User Progress (Local)**_

_Saat di-play, maka game akan berada pada loading screen dan selama bermain akan selau tersimpan pada penyimpanan local._

    1. **Solution Setup User Progress Data**

Membuat script userprogressdata untuk penyimpan progress user. Membuat script UserDataManager untuk mengatur script UserProgressData agar dapat disimpan atau di-load. Mengganti beberapa kode pada script game manager dan resources controller supaya save/load dapat berjalan.

    1. **Solution 2**
    2. **Selected Implementation**

1. **Technical Design**
  1. _ **Class Diagram** _
[Class Diagram](https://drive.google.com/file/d/1wvURTs0ncWJ_uA-PIEiIvicOlV18mXpi/view?usp=sharing)
![](RackMultipart20211007-4-kfkqpm_html_9d6792c26d712613.png)

  1. _ **Activity Diagram** _
[Activity Diagram](https://drive.google.com/file/d/1X8vsESIAkOHXFaV_IhCpCA9BZUjNZ-wR/view?usp=sharing)
![](RackMultipart20211007-4-kfkqpm_html_7cc311e135d059d8.png)

1. **Administrative Data**
  1. _ **Server** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP | 192.168.100.1 |
 |
| Domain name | com.dilo.incrementalgame |
 |
| Username | diotsani |
 |
| Password | diotsani |
 |

  2. _ **Database** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP |
 |
 |
| Domain name |
 |
 |
| Server username |
 |
 |
| Sserver password |
 |
 |
| DB username |
 |
 |
| DB password |
 |
 |

  3. _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Google store account |
 |
 |
| Apple developer id |
 |
 |
| Username |
 |
 |
| Password |
 |
 |

1. **Reusable Codes**

_-_

  1. _ **Modul A** _
    1. **Description**

-

    1. **How to Use**

**-**

1. **Other Notes**

_-_