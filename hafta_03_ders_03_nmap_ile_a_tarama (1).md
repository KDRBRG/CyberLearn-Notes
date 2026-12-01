# Hafta 03 — Ders 03: Nmap ile Ağ Tarama

> **Kapsam:** Temel Ağ Kavramları, Nmap Mimarisi, Host Keşfi, Port Tarama Teknikleri (SYN, Connect, UDP, FIN/NULL/Xmas, ACK, Idle), Zamanlama Şablonları, Versiyon/İşletim Sistemi Tespiti, NSE (Nmap Scripting Engine) ve Uygulamalı Bölüm Sonu Sınav Çözümleri (14 Bölüm).

## İçindekiler

1. [Giriş ve Temel Ağ Bilgisi](#1-giriş-ve-temel-ağ-bilgisi)
2. [Nmap Genel Bakış ve Tarama Aşamaları](#2-nmap-genel-bakış-ve-tarama-aşamaları)
3. [Host Keşfi (Host Discovery)](#3-host-keşfi-host-discovery)
4. [Port Tarama Temelleri](#4-port-tarama-temelleri)
5. [TCP SYN (Stealth) Tarama (`-sS`)](#5-tcp-syn-stealth-tarama--ss)
6. [TCP Connect Tarama (`-sT`)](#6-tcp-connect-tarama--st)
7. [UDP Tarama (`-sU`)](#7-udp-tarama--su)
8. [TCP FIN, NULL ve Xmas Taramaları (`-sF`, `-sN`, `-sX`)](#8-tcp-fin-null-ve-xmas-taramaları--sf--sn--sx)
9. [TCP ACK Tarama (`-sA`)](#9-tcp-ack-tarama--sa)
10. [TCP Idle (Zombie) Tarama (`-sI`)](#10-tcp-idle-zombie-tarama--si)
11. [Zamanlama Şablonları (`-T0` – `-T5`)](#11-zamanlama-şablonları--t0---t5)
12. [Servis Versiyon Tespiti (`-sV`)](#12-servis-versiyon-tespiti--sv)
13. [İşletim Sistemi Tespiti (`-O`)](#13-işletim-sistemi-tespiti--o)
14. [Nmap Scripting Engine (NSE)](#14-nmap-scripting-engine-nse)
15. [Bölüm Sonu Değerlendirme Sınavı ve Çözümleri](#15-bölüm-sonu-değerlendirme-sınavı-ve-çözümleri)

---

## 1. Giriş ve Temel Ağ Bilgisi

**Ağ Tarama:** Bir ağdaki aktif cihazların, çalışan servislerin ve bu servislerin dinlediği portların tespit edilerek ağın mevcut güvenlik durumunun haritalanması işlemidir.

### Ağ Tarama Çeşitleri

* **Host Tarama:** Belirli bir IP aralığında hangi cihazların aktif olduğunu belirler.
* **Port Tarama:** Hedef IP veya host üzerinde çalışan servisleri ve açık portları tespit eder.
* **Ağ Haritalama:** Aktif cihazları, ağ topolojisini ve güvenlik duvarı (firewall) kurallarını çıkarır.
* **İşletim Sistemi Belirleme:** Ağdaki cihazların işletim sistemi türünü ve sürümünü tespit eder.
* **Zafiyet Tarama:** Cihazları bilinen güvenlik açıklarına karşı inceler.

### TCP İletişim Bayrakları (Flags)

| Bayrak | Açılımı | İşlevi |
| :--- | :--- | :--- |
| **SYN** | Synchronize | Yeni bir TCP bağlantısı başlatma isteği gönderir. |
| **ACK** | Acknowledgment | Gönderilen paketin alındığını onaylar. |
| **FIN** | Finish | TCP bağlantısını düzenli şekilde sonlandırma isteği gönderir. |
| **RST** | Reset | Bağlantıyı hata veya reddetme durumunda anında keser. |
| **PSH** | Push | Verinin tamponda bekletilmeden doğrudan uygulamaya iletilmesini sağlar. |
| **URG** | Urgent | Pakette acil işlenmesi gereken veri olduğunu belirtir. |

### TCP/IP Protokol Ailesi (4 Katman)

1. **Uygulama Katmanı (Application Layer):** Kullanıcıların ağ servisleriyle etkileşime girdiği katmandır (`HTTP`, `FTP`, `DNS`, `SSH`).
2. **Taşıma Katmanı (Transport Layer):** Uçtan uca veri aktarımının yönetildiği katmandır (`TCP`, `UDP`).
3. **İnternet Katmanı (Internet Layer):** Paketlerin mantıksal adreslendiği ve yönlendirildiği katmandır (`IP`).
4. **Ağ Erişim Katmanı (Network Access Layer):** Fiziksel ağ donanımı üzerinden veri iletiminin gerçekleştiği katmandır.

---

## 2. Nmap Genel Bakış ve Tarama Aşamaları

1997 yılında Phrack dergisinin 51. sayısında yayımlanan **Nmap (Network Mapper)**; ağ keşfi, port tarama, servis/işletim sistemi tespiti ve **NSE (Nmap Scripting Engine)** ile zafiyet analizi gerçekleştiren temel sızma testi aracıdır.

### Temel Kullanım Sözdizimi

```bash
nmap [Scan Type(s)] [Options] {target specification}
```

### Standart Nmap Tarama Aşamaları

1. **Hedef Belirleme:** IP adresi, alan adı veya CIDR aralığının çözümlenmesi.
2. **Host Keşfi:** Ağdaki çevrimiçi cihazların ayıklanması.
3. **Port Taraması:** Hedef üzerindeki portların durumlarının belirlenmesi.
4. **Versiyon Tespiti (`-sV`):** Açık portlarda çalışan servis yazılımlarının ve sürümlerinin saptanması.
5. **İşletim Sistemi Tespiti (`-O`):** TCP/IP parmak izi analiziyle işletim sisteminin tahmin edilmesi.
6. **Traceroute (`--traceroute`):** Paketlerin hedefe ulaşırken geçtiği yönlendirici (hop) yolunun çıkarılması.
7. **NSE Kullanımı (`-sC` / `--script`):** Özel Lua betikleri ile hedefler üzerinde testler yapılması.
8. **Raporlama (`-oN`, `-oX`, `-oG`, `-oA`):** Çıktıların istenen dosya formatlarında kaydedilmesi.

---

## 3. Host Keşfi (Host Discovery)

Geniş IP aralıklarını yalnızca aktif veya ilgi çekici cihazlara indirgeyerek zaman ve bant genişliği tasarrufu sağlar.

| Parametre | Tarama Türü | Açıklama |
| :--- | :--- | :--- |
| **`-sL`** | List Scan | Hedefe paket göndermez; IP aralığını listeler ve reverse-DNS çözümlemesi yaparak kapsamı doğrular. |
| **`-sn`** | Ping Scan | Port taramasını devre dışı bırakır; yalnızca ağda yanıt veren aktif cihazları listeler. |
| **`-Pn`** | No Ping | Host keşfi aşamasını atlar ve tüm hedefleri çevrimiçi kabul ederek doğrudan port taramasına geçer (ICMP engelleyen firewall arkasındaki sistemler için). |

### Alt Ağ (Subnet) ve Keşif Örnekleri

```bash
# 192.168.1.0 - 192.168.1.255 aralığındaki 256 IP adresini tarar (Maske: 255.255.255.0)
nmap 192.168.1.0/24

# Paket göndermeden DNS çözümlemesi ile hedef listesi oluşturur
nmap -sL stanford.edu/24

# Port taraması yapmadan yalnızca aktif cihazları tespit eder
nmap -sn stanford.edu/24

# Ping engelli hedefe doğrudan port taraması uygular
nmap -Pn scanme.nmap.org
```

---

## 4. Port Tarama Temelleri

Varsayılan `nmap <hedef>` komutu en sık kullanılan **1.000 TCP portunu** tarar.

### Sık Kullanılan Portlar

* **Popüler TCP Portları:** `21` (FTP), `22` (SSH), `23` (Telnet), `25` (SMTP), `53` (DNS), `80` (HTTP), `110` (POP3), `111` (RPCBind), `135` (MSRPC), `139` (NetBIOS-SSN), `143` (IMAP), `443` (HTTPS), `445` (Microsoft-DS / SMB), `993` (IMAPS), `995` (POP3S), `1723` (PPTP), `3306` (MySQL), `3389` (ms-term-server / RDP), `5900` (VNC), `8080` (HTTP-Proxy).
* **Popüler UDP Portları:** `53` (DNS), `67/68` (DHCP), `69` (TFTP), `123` (NTP), `135` (MSRPC), `137/138/139` (NetBIOS), `161/162` (SNMP / SNMPTrap), `445` (Microsoft-DS), `500/4500` (ISAKMP / NAT-T-IKE), `514` (Syslog), `520` (RIP), `631` (IPP), `1434` (MS-SQL-DS), `1900` (UPnP).

### Nmap Port Durumları

| Durum | Anlamı |
| :--- | :--- |
| **Open (Açık)** | Port üzerinde aktif bir uygulama dinliyor ve bağlantıları kabul ediyor. |
| **Closed (Kapalı)** | Port erişilebilir ve yanıt veriyor ancak üzerinde dinleyen bir servis yok. |
| **Filtered (Filtrelenmiş)** | Güvenlik duvarı veya yönlendirici kuralları paketleri engellediği için port durumu belirlenemiyor. |
| **Unfiltered (Filtrelenmemiş)** | Port erişilebilir fakat açık/kapalı ayrımı yapılamıyor (yalnızca `-sA` ACK taramasında görülür). |
| **Open\|Filtered** | Açık portların yanıt döndürmediği taramalarda (UDP, FIN, Null, Xmas) durum netleştirilemiyor. |
| **Closed\|Filtered** | Portun kapalı mı yoksa filtrelenmiş mi olduğu ayırt edilemiyor (IP ID Idle taraması). |

### Temel Port ve Agresif Tarama Komutları

```bash
# Hızlı tarama (en yaygın 100 port)
nmap -F 192.168.1.1

# En sık kullanılan ilk 10 portu tarama
nmap --top-ports 10 192.168.1.1

# Tek port veya virgülle ayrılmış spesifik portları tarama
nmap -p 80 192.168.1.1
nmap -p 22,80,443 192.168.1.1

# Belirli port aralığını veya tüm 65535 TCP portunu tarama
nmap -p 1000-2000 192.168.1.1
nmap -p- 192.168.1.1

# Agresif tarama (-O OS tespiti, -sV versiyon, -sC varsayılan scriptler, --traceroute)
nmap -A 192.168.1.1
```

---

## 5. TCP SYN (Stealth) Tarama (`-sS`)

Tam bir TCP bağlantısı kurmadan bağlantının yalnızca başlatma aşamasını kullandığı için **Half-Open (Yarı Açık) Tarama** olarak adlandırılır. `root` veya `Administrator` yetkileriyle çalıştırıldığında Nmap'in varsayılan tarama yöntemidir.

### Çalışma Mantığı

1. Nmap hedef porta `SYN` paketi gönderir.
2. Port **açıksa** hedef `SYN/ACK` döndürür; Nmap el sıkışmayı tamamlamak yerine bağlantıyı `RST` paketiyle sonlandırır.
3. Port **kapalıysa** hedef doğrudan `RST` döndürür; yanıt alınmazsa port **filtrelenmiş** kabul edilir.

```bash
nmap -sS -p22,113,139 scanme.nmap.org
```

* **Avantajları:** Hızlıdır, tam oturum açmadığı için daha az iz bırakır ve port durumlarını net ayırır.
* **Dikkat Edilecek Nokta:** Modern IDS/IPS ve güvenlik duvarları tarafından tespit edilebilir.

---

## 6. TCP Connect Tarama (`-sT`)

Kullanıcının raw paket gönderme ayrıcalığı bulunmadığında veya **IPv6** ağları taranırken tercih edilir. İşletim sisteminin `connect()` sistem çağrısını (Berkeley Sockets API) kullanarak tam bir TCP bağlantısı kurar.

### Çalışma Mantığı

1. Hedefe `SYN` gönderilir ve `SYN/ACK` alınır.
2. SYN taramasından farklı olarak Nmap `ACK` paketi göndererek **3'lü el sıkışmayı tamamlar**.
3. Bağlantı kurulduğu doğrulandıktan hemen sonra oturum `RST` paketiyle kapatılır.

```bash
nmap -sT scanme.nmap.org
```

* **Avantajları:** Özel yönetici yetkisi gerektirmez ve IPv6 hedeflerinde çalışır.
* **Dezavantajları:** Daha fazla paket trafiği üretir ve tam bağlantı kurulduğu için hedef sistem loglarına düşme olasılığı yüksektir.

---

## 7. UDP Tarama (`-sU`)

DNS (`53`), DHCP (`67/68`), NTP (`123`) ve SNMP (`161`) gibi UDP tabanlı servisleri tespit etmek için kullanılır. İstenirse TCP taramalarıyla aynı komutta birleştirilebilir (`nmap -sS -sU <hedef>`).

### Port Durumu Değerlendirmesi

* **Open:** Hedeften herhangi bir UDP yanıtı döndüğünde.
* **Open|Filtered:** Hedeften hiçbir yanıt alınamadığında (boş UDP paketlerine açık servislerin yanıt vermemesi sık görülen bir durumdur).
* **Closed:** `ICMP Port Unreachable` hatası alındığında (`Tip 3, Kod 3`).
* **Filtered:** Diğer ICMP erişilemez hataları alındığında (`Tip 3, Kod 1, 2, 9, 10 veya 13`).

```bash
nmap -sU scanme.nmap.org
```

* **Zorlukları:** Hedef sistemlerin ICMP hata mesajlarını hız sınırlamasına (rate-limiting) tabi tutması ve yeniden iletimler nedeniyle TCP taramalarına kıyasla oldukça yavaş tamamlanır.

---

## 8. TCP FIN, NULL ve Xmas Taramaları (`-sF`, `-sN`, `-sX`)

**RFC 793** standardındaki kurala dayanır: Kapalı bir porta `SYN`, `RST` veya `ACK` bayrakları içermeyen bir paket geldiğinde sistem `RST` döndürür; açık portlar ise bu paketleri yanıt vermeden düşürür.

* **FIN Taraması (`-sF`):** Yalnızca `FIN` bayrağı ayarlı paketler gönderir.
* **NULL Taraması (`-sN`):** Hiçbir TCP bayrağının ayarlanmadığı (`0`) boş başlık gönderir.
* **Xmas Taraması (`-sX`):** `FIN`, `PSH` ve `URG` bayraklarının aynı anda aktif olduğu paketler gönderir.

### Yanıt Analizi

* **Open|Filtered:** Yeniden iletimlere rağmen yanıt alınamazsa.
* **Closed:** Hedef `TCP RST` paketi döndürürse.
* **Filtered:** `ICMP Unreachable` hata mesajı alınırsa.

```bash
nmap -sF scanme.nmap.org
nmap -sN scanme.nmap.org
nmap -sX scanme.nmap.org
```

* **Kısıtlamalar:** Durum bilgisi tutmayan (stateless) güvenlik duvarlarını aşabilse de çoğunlukla Unix/Linux tabanlı sistemlerde doğru sonuç verir. RFC 793'e tam uymayan sistemler (ör. Windows) port açık olsa dahi `RST` döndürerek tüm portların `closed` görünmesine neden olabilir.

---

## 9. TCP ACK Tarama (`-sA`)

Açık portları bulmak için değil, **güvenlik duvarı kurallarını haritalamak**, kuralların durum bilgisine sahip (stateful) olup olmadığını anlamak ve hangi portların filtrelendiğini belirlemek için kullanılır.

* **TCP RST Yanıtı (`Unfiltered`):** Paket güvenlik duvarını geçip hedef porta ulaşmıştır; ancak portun açık mı kapalı mı olduğu ayırt edilemez.
* **Yanıtsız veya ICMP Hatası (`Filtered`):** Paket güvenlik duvarı tarafından engellenmiştir.

```bash
nmap -sA scanme.nmap.org
```

---

## 10. TCP Idle (Zombie) Tarama (`-sI`)

1998 yılında Antirez tarafından geliştirilen bu teknik, saldırganın kendi IP adresinden hedefe tek bir paket dahi göndermeden **aracı bir "zombi" makine** üzerinden kör tarama yapmasını sağlar.

### 3 Adımlı Çalışma Prensibi

Zombi makinenin boşta (idle) olması ve `IP ID` değerlerini global olarak ardışık artırması gerekir:

1. **Başlangıç IP ID Sorgusu:** Nmap, zombi makineye paket göndererek mevcut `IP ID` numarasını öğrenir.
2. **Sahte (Spoofed) SYN Paketi:** Nmap, kaynak IP adresi olarak zombi makinenin IP'sini kullanarak hedef porta `SYN` paketi gönderir.
   * Hedef port **açıksa** zombiye `SYN/ACK` gönderir; zombi bu beklenmedik pakete `RST` ile yanıt verir ve kendi `IP ID` değerini **1 artırır**.
   * Hedef port **kapalı/filtrelenmişse** zombiye yanıt gitmez ve zombinin `IP ID` değeri değişmez.
3. **Kontrol IP ID Sorgusu:** Nmap zombinin `IP ID` değerini tekrar sorgular. İlk değere göre **+2 artış** varsa port **açık**, **+1 artış** varsa port **kapalı veya filtrelenmiş** kabul edilir.

```bash
nmap -sI 10.10.10.10 10.10.10.192
```

---

## 11. Zamanlama Şablonları (`-T0` – `-T5`)

Nmap, tarama hızı ve gizlilik dengesini yönetmek için 6 adet zamanlama şablonu sunar:

| Parametre | Şablon Adı | Özellik ve Kullanım Amacı |
| :--- | :--- | :--- |
| **`-T0`** | **Paranoid** | IDS atlatma amaçlıdır; paketler arasına çok uzun gecikmeler koyar. |
| **`-T1`** | **Sneaky** | IDS algılamasından kaçınmak için düşük profilli, çok yavaş tarama yapar. |
| **`-T2`** | **Polite** | Bant genişliğini ve hedef sistem kaynaklarını korumak için taramayı yavaşlatır. |
| **`-T3`** | **Normal** | Nmap'in varsayılan zamanlama modudur. |
| **`-T4`** | **Aggressive** | Hızlı ve güvenilir ağlarda önerilen hızlandırılmış tarama modudur. |
| **`-T5`** | **Insane** | Çok hızlı tarama yapar ancak paket kaybı nedeniyle doğruluk oranından ödün verebilir. |

```bash
nmap scanme.nmap.org -T4
nmap scanme.nmap.org -T5
```

---

## 12. Servis Versiyon Tespiti (`-sV`)

Açık portlara bağlanıp servislerle etkileşime girerek yalnızca port numarasını değil, **çalışan yazılımın adını ve tam sürümünü** belirler.

* **Önemi:** Zafiyet değerlendirmesi (CVE eşleştirmesi), ağ envanteri çıkarma ve standart dışı portlarda çalışan gizli servislerin (ör. `34359` portunda çalışan HTTP sunucusu) tespiti için kritiktir.

```bash
nmap -sV scanme.nmap.org
```

---

## 13. İşletim Sistemi Tespiti (`-O`)

Hedef sistemin TCP/IP ağ yığını davranışlarını (paket yanıtlarını) analiz ederek işletim sistemi türünü, sürümünü ve **ağ mesafesini (hop sayısı)** tahmin eder. Doğru sonuç alabilmek için hedefte en az **1 açık ve 1 kapalı port** bulunması idealdir.

```bash
nmap -O scanme.nmap.org
```

---

## 14. Nmap Scripting Engine (NSE)

**Lua** programlama dili ile yazılmış betikler kullanarak ağ keşfi, gelişmiş versiyon tespiti, zafiyet taraması, arka kapı (backdoor) tespiti ve zafiyet sömürüsü işlemlerini otomatikleştirir.

### NSE Script Kategorileri

| Kategori | Açıklama | Örnek Scriptler |
| :--- | :--- | :--- |
| **`auth`** | Kimlik doğrulama mekanizmalarını ve anonim erişimleri kontrol eder. | `x11-access`, `ftp-anon`, `oracle-enum-users` |
| **`broadcast`** | Yerel ağda yayın yaparak belirtilmemiş cihazları keşfeder. | `dns-sd`, `nbns-queries` |
| **`brute`** | Kimlik bilgilerini tahmin etmek için kaba kuvvet saldırıları uygular. | `http-brute`, `oracle-brute`, `snmp-brute` |
| **`default`** | `-sC` veya `-A` kullanıldığında çalışan varsayılan güvenli/hızlı betiklerdir. | `identd-owners`, `http-auth`, `ftp-anon` |
| **`discovery`** | Ağ ve servisler hakkında aktif olarak ek bilgi toplar. | `html-title`, `smb-enum-shares`, `snmp-sysdescr` |
| **`dos`** | Hizmet reddi (Denial of Service) zafiyetlerini test eder. | `http-slowloris` |
| **`exploit`** | Bilinen güvenlik açıklarını aktif olarak sömürmeye çalışır. | `jdwp-exec`, `http-shellshock` |
| **`external`** | Verileri üçüncü taraf kaynaklara/veritabanlarına sorgular. | `whois-ip` |
| **`fuzzer`** | Yazılım hatalarını bulmak için beklenmedik/rastgele veriler gönderir. | `dns-fuzz` |
| **`intrusive`** | Hedef sistemi çökertebilecek veya yönetici dikkatini çekecek riskli betiklerdir. | `http-open-proxy`, `snmp-brute` |
| **`malware`** | Sistemin zararlı yazılım veya arka kapı ile enfekte olup olmadığını kontrol eder. | `smtp-strangeport`, `auth-spoof` |
| **`safe`** | Servislere zarar vermeyen ve aşırı kaynak tüketmeyen güvenli betiklerdir. | `ssh-hostkey`, `html-title` |
| **`version`** | Versiyon tespitinin (`-sV`) uzantısı olarak otomatik çalışan betiklerdir. | `skypev2-version`, `pptp-version` |
| **`vuln`** | Bilinen güvenlik açıklarını kontrol eder ve raporlar. | `realvnc-auth-bypass`, `afp-path-vuln` |

### NSE Kullanım Örnekleri

```bash
# Varsayılan script setini çalıştırma
nmap -sC scanme.nmap.org

# Belirli bir kategoriye ait scriptleri çalıştırma
nmap --script=vuln scanme.nmap.org

# Tek bir scripti argümanlarıyla çalıştırma
nmap --script=ftp-anon -p 21 192.168.1.1
```

---

## 15. Bölüm Sonu Değerlendirme Sınavı ve Çözümleri

> **Laboratuvar Ortamı:** `10.64.1.2` hedef makinesi üzerinde gerçekleştirilen keşif ve tarama adımları ile 12 soruluk değerlendirme sınavının tam çözümleri (12/12).

### Adım 1: Varsayılan Port ve Servis Taraması (İlk 1.000 Port)

Öncelikle en yaygın 1.000 TCP portunu ve çalışan servis versiyonlarını görmek için `-sV` ve `-T4` parametreleri ile tarama gerçekleştirilmiştir:

```bash
nmap -sV -T4 10.64.1.2
```

**Terminal Çıktısı:**
```text
Starting Nmap 7.94SVN ( https://nmap.org )
Nmap scan report for 10.64.1.2
Host is up (0.00023s latency).
Not shown: 994 closed tcp ports (reset)
PORT     STATE SERVICE VERSION
21/tcp   open  ftp     vsftpd 3.0.3
22/tcp   open  ssh     OpenSSH 8.4p1 Debian 5+deb11u3 (protocol 2.0)
23/tcp   open  telnet  Linux telnetd
111/tcp  open  rpcbind 2-4 (RPC #100000)
2049/tcp open  nfs     3-4 (RPC #100003)
3306/tcp open  mysql   MariaDB (unauthorized)
```

### Adım 2: Tüm TCP Portlarının Taranması (`-p-`)

Apache web sunucusu ve `48390` numaralı port ilk 1.000 port dışında yer aldığı için tüm 65.535 port `-p-` parametresi ile taranmıştır:

```bash
nmap -p- -sV -T4 10.64.1.2
```

**Terminal Çıktısı:**
```text
Starting Nmap 7.94SVN ( https://nmap.org )
Nmap scan report for 10.64.1.2
Host is up (0.00048s latency).
Not shown: 65523 closed tcp ports (reset)
PORT      STATE SERVICE  VERSION
21/tcp    open  ftp      vsftpd 3.0.3
22/tcp    open  ssh      OpenSSH 8.4p1 Debian 5+deb11u3 (protocol 2.0)
23/tcp    open  telnet   Linux telnetd
111/tcp   open  rpcbind  2-4 (RPC #100000)
2049/tcp  open  nfs      3-4 (RPC #100003)
3306/tcp  open  mysql    MariaDB (unauthorized)
17320/tcp open  http     Apache httpd 2.4.56 ((Debian))
38957/tcp open  mountd   1-3 (RPC #100005)
42989/tcp open  nlockmgr 1-4 (RPC #100021)
47417/tcp open  mountd   1-3 (RPC #100005)
48390/tcp open  http     nginx 1.18.0
49449/tcp open  mountd   1-3 (RPC #100005)
```

---

### Uygulama Soruları ve Çözüm Açıklamaları (Soru 1–4)

#### Soru 1: Apache httpd servisinin çalıştığı portu tespit edin, ilgili portta çalışan servisin versiyonu nedir? *(Cevap formatı: `Apache ***** *.*.** ((Debian))`)*
* **Çözüm:** Tüm port taramasında (`nmap -p- -sV -T4 10.64.1.2`) `17320/tcp` portunda HTTP servisi olarak Apache tespit edilmiştir.
* **Cevap:** `Apache httpd 2.4.56 ((Debian))`

#### Soru 2: 48390 portunda çalışan servisin versiyonu nedir? *(Cevap formatı: `***** *.**.*`)*
* **Çözüm:** Doğrudan `nmap -p 48390 -sV 10.64.1.2` veya tüm port taraması çıktısında `48390/tcp` satırı incelenerek çalışan servis belirlenmiştir.
* **Cevap:** `nginx 1.18.0`

#### Soru 3: En sık kullanılan 100 porttan, port numarasına göre sıralandığında en son hangi port açıktır?
* **Çözüm:** `nmap -F 10.64.1.2` (veya `nmap --top-ports 100 10.64.1.2`) komutu çalıştırıldığında açık portlar küçükten büyüğe sıralanır; en sık kullanılan 100 port listesi içinde açık olan en büyük port `3306/tcp` (MySQL) portudur.
* **Cevap:** `3306`

#### Soru 4: FTP servisi hangi portta çalışıyor?
* **Çözüm:** Tarama çıktısındaki `21/tcp open ftp vsftpd 3.0.3` satırından FTP servisinin standart 21 numaralı portta çalıştığı doğrulanmıştır.
* **Cevap:** `21`

---

### Teorik Parametre Soruları ve Cevap Anahtarı (Soru 5–12)

| Soru | Soru Metni | Doğru Cevap | Açıklama |
| :--- | :--- | :--- | :--- |
| **5** | Port taramasını devre dışı bırakan parametre nedir? | **`-sn`** | Ping Scan modunu etkinleştirir; yalnızca aktif cihazları (host discovery) tespit eder. |
| **6** | Sık kullanılan portları taramak için kullanılan parametre nedir? | **`--top-ports`** | Belirtilen sayıda en sık kullanılan portu taramak için kullanılır (ör. `--top-ports 100`). |
| **7** | Tarama yapılacak port ya da portları belirtmek için kullanılan parametre nedir? | **`-p`** | Tek port (`-p 80`), çoklu port (`-p 22,80`), aralık (`-p 1-1000`) veya tüm portları (`-p-`) belirtir. |
| **8** | Agresif tarama olarak da bilinen ve OS tespiti, versiyon tespiti, script tarama ve traceroute taramalarını çalıştıran parametre nedir? | **`-A`** | `-O`, `-sV`, `-sC` ve `--traceroute` özelliklerini tek parametrede birleştirir. |
| **9** | TCP Connect taraması yapmak için kullanılan parametre nedir? | **`-sT`** | İşletim sisteminin `connect()` sistem çağrısını kullanarak tam 3'lü el sıkışma ile tarama yapar. |
| **10** | TCP Idle taraması yapmak için kullanılan parametre nedir? | **`-sI`** | Aracı bir zombi makinenin `IP ID` artışlarını kullanarak tamamen kör tarama yapar. |
| **11** | Paranoyak olarak da bilinen zamanlama şablonu parametresi nedir? | **`-T0`** | IDS/IPS sistemlerinden kaçınmak için paketler arasına çok uzun gecikmeler koyan en yavaş şablondur. |
| **12** | Versiyon taraması için kullanılan parametre nedir? | **`-sV`** | Açık portlarla iletişim kurarak çalışan servislerin yazılım adını ve sürümünü tespit eder. |