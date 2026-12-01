# Hafta 3 — 2. Ders: Ağ Trafiği Analizi (NTA)

Bu doküman; ağ trafiği analizinin temel kavramlarından `tcpdump` kullanımına, `Wireshark` ile paket inceleme, yakalama/görüntüleme filtreleri, istatistikler ve akış/dosya çıkarma yöntemlerine kadar **Ağ Trafiği Analizi** dersinin 9 bölümünü ve uygulama/sınav rehberini kapsamaktadır.

---

## İçindekiler

1. [Bölüm 1: Giriş](#bölüm-1-giriş)
2. [Bölüm 2: Hatırlatmalar](#bölüm-2-hatırlatmalar)
3. [Bölüm 3: Temel Araçlar](#bölüm-3-temel-araçlar)
4. [Bölüm 4: Ağ Analizi Süreci](#bölüm-4-ağ-analizi-süreci)
5. [Bölüm 5: `tcpdump`](#bölüm-5-tcpdump)
6. [Bölüm 6: Wireshark ile Ağ Analizi](#bölüm-6-wireshark-ile-ağ-analizi)
7. [Bölüm 7: Yakalama ve Görüntüleme Filtreleri](#bölüm-7-yakalama-ve-görüntüleme-filtreleri)
8. [Bölüm 8: Wireshark İstatistikleri](#bölüm-8-wireshark-istatistikleri)
9. [Bölüm 9: Wireshark Analiz Araçları](#bölüm-9-wireshark-analiz-araçları)
10. [Ağ Trafiği Analizi — Sınav ve PCAP Analiz Rehberi](#ağ-trafiği-analizi--sınav-ve-pcap-analiz-rehberi)

---

## Bölüm 1: Giriş

**Ağ Trafiği Analizi** (*Network Traffic Analysis* — NTA), bir bilgisayar ağındaki veri paketlerinin akışını izleme ve analiz etme sürecidir. Ağ performansını optimize etmek, güvenlik açıklarını ve tehditleri belirlemek, kullanım trendlerini anlamak ve güvenlik standartlarına/düzenlemelere uyumu desteklemek amacıyla kullanılır.

### Başlıca Kullanım Alanları

* **Anormallik Tespiti:** Ağdaki sıra dışı ve şüpheli trafik modellerini belirleyerek siber saldırıların erken aşamada tespit edilmesini sağlar.
* **Uyumluluk Raporlama:** Ağ güvenliğinin ilgili yasalara ve düzenlemelere uyumluluğunu destekler.
* **Monitörleme:** Standart dışı portlardan gelen trafiğin, şüpheli kaynakların ve HTTP hataları veya TCP sorunları gibi protokol arızalarının tespit edilmesini sağlar.
* **Botnet Aktivitelerini ve Uzaktan Erişim Saldırılarını Tespit:** Botnet kontrolündeki cihazların ağ faaliyetlerini izleyerek saldırıların önlenmesine yardımcı olur.

---

## Bölüm 2: Hatırlatmalar

`tcpdump` ve `Wireshark` gibi paket analiz araçlarına geçmeden önce temel ağ yapıları, cihazları ve protokolleri özetlenmiştir.

### Ağ Yapıları ve Ağ Cihazları

* **LAN (Yerel Alan Ağı):** Bina, ofis veya ev gibi sınırlı bir alandaki cihazların kablolu veya kablosuz bağlantısıdır.
* **WAN (Geniş Alan Ağı):** Şehirler veya kıtalar arası geniş coğrafi alanları kapsayan ağdır.
* **MAN (Metropoliten Alan Ağı):** Bir şehir gibi belirli bir coğrafi bölgeyi kapsayan ağ yapısıdır.
* **Yönlendirici (Router):** Farklı ağlar arasındaki veri paketlerini yönlendirir.
* **Anahtar (Switch):** Aynı yerel ağdaki cihazlar arasındaki veri iletişimini sağlar.
* **Modem:** İnternet servis sağlayıcısının (İSS) ağına bağlantıyı sağlar.
* **Ağ Arabirimi Kartı (NIC):** Cihazın ağa bağlanmasını sağlayan donanım bileşenidir.

### Temel Ağ Kavramları ve TCP/IP

* **Ağ Protokolü:** Ağdaki cihazların iletişim kurallarını tanımlayan standartlar bütünüdür (**TCP/IP** en yaygın protokol ailesidir).
* **IP Adresi:** Ağdaki her cihaza atanan benzersiz sayısal/mantıksal kimliktir.
* **MAC Adresi:** Ağ arabirimi kartına (NIC) atanan benzersiz fiziksel adrestir.
* **Alt Ağ (Subnet):** Bir ağın performansı iyileştirmek ve güvenliği artırmak amacıyla daha küçük parçalara bölünmesidir.
* **VPN (Sanal Özel Ağ):** İnternet üzerinden güvenli ve şifreli bağlantı kurarak özel bir ağ tüneli oluşturur.
* **DNS (Alan Adı Sistemi):** Alan adlarını IP adreslerine çözümler.
* **DHCP (Dinamik Ana Bilgisayar Yapılandırma Protokolü):** Ağdaki istemcilere otomatik IP adresi ve ağ ayarları atar.
* **NAT (Ağ Adresi Çevirisi):** Özel ağdaki birden fazla cihazın tek bir genel IP adresi üzerinden internete erişmesine olanak tanır.
* **Güvenlik Duvarı (Firewall):** Yetkisiz erişimi engellemek ve ağ güvenliğini sağlamak için trafiği denetler.
* **TCP/IP (*Transmission Control Protocol / Internet Protocol*):** Farklı donanım ve yazılımlara sahip cihazların ağlar üzerinden kesintisiz veri alışverişi yapabilmesi için verinin paketlenmesi, yönlendirilmesi, iletilmesi, birleştirilmesi ve hata kontrolü kurallarını tanımlar.

### Yaygın Portlar ve Servisler

**Port**, bir uygulamanın ağ üzerinden veri gönderip alabildiği sanal bağlantı noktasıdır.

| Port Numarası | Servis | Açıklama |
| :--- | :--- | :--- |
| `21` | FTP | Dosya Transfer Protokolü |
| `22` | SSH | Güvenli Kabuk Protokolü |
| `23` | Telnet | Uzaktan Erişim Protokolü |
| `25` | SMTP | Basit E-posta Aktarım Protokolü |
| `53` | DNS | Alan Adı Sistemi |
| `80` | HTTP | Hiper Metin Transfer Protokolü (Web) |
| `443` | HTTPS | Güvenli HTTP (TLS/SSL) |
| `110` | POP3 | Postane Ofisi Protokolü 3 (Gelen E-posta) |
| `143` | IMAP | İnternet Mesaj Erişim Protokolü (Gelen E-posta) |
| `161` | SNMP | Basit Ağ Yönetim Protokolü |
| `3389` | RDP | Uzaktan Masaüstü Protokolü |

---

## Bölüm 3: Temel Araçlar

### Paket Yakalama ve Analiz Araçları

* **`tcpdump`:** Komut satırı tabanlı paket yakalama aracıdır. Protokol, IP adresi ve port gibi filtrelere göre ağ arabirimindeki trafiği yakalar.
  * *Avantajları:* Son derece hızlı, esnek ve hafiftir; çoğu Unix benzeri sistemde yerleşik gelir.
  * *Zorlukları:* Grafik arayüzü yoktur; büyük yakalamaları tek başına incelemek zor olabilir.
* **`Wireshark`:** Zengin grafik kullanıcı arayüzüne (GUI) sahip popüler paket analiz aracıdır; protokol ayrıştırıcıları, derin paket incelemesi, filtreleme ve `.pcap` kayıt/yükleme özellikleri sunar.

### Merkezi Analiz Platformları

* **Elastic (ELK) Stack:** Büyük ölçekli arama, analiz ve görselleştirme sunan açık kaynaklı platformdur:
  * **Elasticsearch:** Ölçeklenebilir arama ve analiz motoru.
  * **Logstash:** Log toplama ve işleme hattı.
  * **Beats** (örneğin *Packetbeat*): Ağ verileri için hafif veri taşıyıcılar.
  * **Kibana:** Veri görselleştirme ve gösterge panosu (dashboard) arayüzü.
* **SIEM (*Security Information and Event Management*):** Ağ trafiği dahil çeşitli kaynaklardan gelen log ve olay verilerini korele eden, tehdit algılama, uyarı ve olay müdahale (SOAR) desteği sunan güvenlik platformlarıdır (örneğin *Splunk*, *QRadar*, *ArcSight*).

---

## Bölüm 4: Ağ Analizi Süreci

Ağ trafiği analizi, basit canlı izlemeden TAP cihazları, PCAP kayıtları ve SIEM entegrasyonuyla yürütülen kapsamlı güvenlik incelemelerine kadar uzanır ve genel olarak **3 aşamada** ilerler:

1. **Ingest (Veri Alımı):**
   * `tcpdump`, `Wireshark` veya `Beats` ile ağ trafiğinin yakalanması.
   * Güvenlik duvarı, uygulama ve web sunucusu loglarının toplanması.
   * Yakalanan verinin `.pcap` dosyaları olarak saklanması veya Elastic Stack / SIEM gibi merkezi sistemlerde dizine eklenmesi (*index*).
2. **Filter (Filtreleme):**
   * Analiz hedefinin netleştirilmesi (saldırı tespiti, sorun giderme, performans analizi vb.).
   * Protokol, kaynak/hedef IP veya port kriterleriyle ilgisiz trafiğin elenmesi.
3. **Analyze (Analiz):**
   * Trafik artışları/düşüşleri, şüpheli portlar ve başarısız erişim denemeleri gibi kalıp ve anomalilerin aranması.
   * Normal trafik profili (*baseline*) ile karşılaştırma yapılması.
   * Bulguların derinlemesine araştırılması, not alınması ve raporlanması.

### Analiz Yaklaşımı İlkeleri

* **Önce standart protokoller:** HTTP, DNS, DHCP gibi yaygın protokollerdeki olağan dışı hareketleri kontrol edin (örneğin iç ağda aniden birden çok sunucuya giden SSH istekleri).
* **Hedef odaklı olun:** Belirli bir IP adresine yapılan TCP bağlantılarını izole edip yük (*payload*) incelemesi yapın.
* **Kalıpları arayın:** Çok sayıda istemcinin aynı sunucuya eşzamanlı istek atması (olası C&C iletişimi) veya tekrarlayan başarısız oturum denemeleri gibi desenleri takip edin.
* **Uçtan uca bağlantıları inceleyin:** Normalde beklenmeyen istemci-istemci iletişimlerini veya yetkisiz RDP/VNC erişimlerini denetleyin.
* **Ayrışan olayları arayın:** Web sunucusu rolü olmayan bir makinenin `443` portu üzerinden haberleşmesi gibi istisnaları inceleyin.
* **İşbirliği yapın:** Karmaşık vakalarda deneyimli analistlerle birlikte çalışın.

---

## Bölüm 5: `tcpdump`

### Kurulum ve Sürüm Doğrulama

```bash
# Debian / Ubuntu
sudo apt-get install tcpdump

# RHEL / Fedora
sudo dnf install tcpdump

# Doğrulama
which tcpdump
tcpdump --version
```

### Trafik Yakalama

```bash
# Mevcut ağ arabirimlerini listeleme
tcpdump -D

# Belirtilen arabirimde paket yakalama (yetki gerektirebilir)
sudo tcpdump -i eth0
```

### `tcpdump` Çıktısını Anlama

Örnek çıktı satırı:

```text
13:38:45.232106 IP 192.168.122.59.58774 > 93.184.216.34.http: Flags [.], ack 1021, win 501, options [nop,nop,TS val 1034903020 ecr 4089339606], length 0
```

| Alan | Değer / Örnek | Açıklama |
| :--- | :--- | :--- |
| **Zaman Damgası** | `13:38:45.232106` | Paketin yakalandığı zaman (saat:dakika:saniye.mikrosaniye). |
| **Protokol** | `IP` | Ağ katmanı protokolü. |
| **Kaynak** | `192.168.122.59.58774` | Kaynak IP adresi ve kaynak port numarası. |
| **Hedef** | `93.184.216.34.http` | Hedef IP adresi ve hedef port/servis (`80`/`http`). |
| **Bayraklar (`Flags`)** | `[.]` | `ACK` bayrağının aktif olduğunu gösterir (`SYN`, `FIN`, `RST`, `PSH`, `URG` pasif). |
| **ACK & Pencere** | `ack 1021, win 501` | Onaylanan sıra numarası ve alıcı pencere boyutu. |
| **Seçenekler (`options`)** | `[nop,nop,TS val ..., ecr ...]` | TCP seçenekleri, gönderen zaman damgası (`TS val`) ve alıcı onay zaman damgası (`ecr`). |
| **Uzunluk (`length`)** | `0` | Uygulama veri yükünün (*payload*) bayt cinsinden uzunluğu. |

### Filtreleme ve PCAP Dosya İşlemleri

```bash
# Protokole göre filtreleme
tcpdump 'tcp'

# Ana bilgisayara (IP) göre filtreleme
tcpdump 'host 192.168.1.100'

# Bağlantı noktasına (Port) göre filtreleme
tcpdump 'port 80'

# Mantıksal operatörlerle birleştirme (and, or, not)
tcpdump 'tcp and port 22'

# Yakalamayı .pcap dosyasına kaydetme ve dosyadan okuma
tcpdump -i eth0 -w output.pcap
tcpdump -r output.pcap
```

---

## Bölüm 6: Wireshark ile Ağ Analizi

**Wireshark**, Ethernet, Wi-Fi, Bluetooth gibi arayüzlerden canlı trafik yakalayabilen, yüzlerce protokolü katman katman çözümleyebilen ve TCP/HTTP oturumlarını yeniden oluşturabilen açık kaynaklı grafiksel paket analiz aracıdır.

### Kurulum ve Yetkilendirme

```bash
# Debian / Ubuntu
sudo apt update
sudo apt install wireshark

# RHEL / Fedora
sudo dnf install wireshark

# Root olmadan canlı yakalama yapabilmek için kullanıcıyı wireshark grubuna ekleme
sudo usermod -aG wireshark <KULLANICI_ADI>
# Değişikliğin geçerli olması için oturumu kapatıp yeniden açın ve başlatın:
wireshark
```

### Wireshark Arayüz Bileşenleri

1. **Araç Çubuğu:** Yakalamayı başlatma (yüzgeç simgesi), durdurma (kırmızı kare), kaydetme, açma ve filtre uygulama kısayolları.
2. **Görüntüleme Filtresi Çubuğu:** Yakalanan veriyi değiştirmeden yalnızca filtrelenen paketlerin görünmesini sağlar.
3. **Son Dosyalar ve Arabirimler:** Açılış ekranında kayıtlı `.pcap`/`.pcapng` dosyalarına erişim ve canlı yakalama öncesi arayüz/yakalama filtresi seçimi sunar.
4. **Durum Çubuğu:** Toplam paket sayısı, görüntülenen paket sayısı, aktif profil ve zaman bilgilerini gösterir.

#### PCAP İnceleme Bölmeleri

* **Paket Listesi Bölmesi (Üst):** Her paketi tek satırda özetler (paket numarası, zaman damgası, kaynak/hedef IP, protokol, uzunluk ve özet bilgi).
* **Paket Detayları Bölmesi (Orta):** Seçili paketin katmanlarını ağaç yapısında gösterir:
  * *Frame:* Fiziksel/çerçeve düzeyi bilgileri.
  * *Ethernet (Data Link):* Kaynak ve hedef MAC adresleri, Ethernet tipi.
  * *Network Layer (IP):* Kaynak/hedef IP adresleri, TTL, protokol numarası.
  * *Transport Layer (TCP/UDP):* Kaynak/hedef portlar, bayraklar, sıra/onay numaraları.
  * *Application Layer:* HTTP, DNS, FTP vb. uygulama verileri.
* **Paket Baytları Bölmesi (Alt):** Seçili paketin ham içeriğini onaltılık (*hexadecimal*) ve ASCII biçiminde gösterir.

### Paket Renklendirme ve Paketlerde Gezinme

* **Varsayılan Renk Kuralları (`View > Coloring Rules`):** TCP açık mor, UDP açık mavi, HTTP açık yeşil, hatalı/sorunlu paketler siyah renkle vurgulanır.
* **Pakete Git (`Go > Go to Packet...`):** Paket numarası girilerek doğrudan ilgili pakete atlanır.
* **Paket Bul (`Edit > Find Packet...` / `Ctrl + F`):** Paket listesi, detayları veya baytları içinde string, hex veya görüntüleme filtresiyle arama yapılır.

---

## Bölüm 7: Yakalama ve Görüntüleme Filtreleri

### Yakalama Öncesi Filtreleme (Capture Filters)

Paketler ağ arayüzünden alınırken belleğe yazılmadan önce uygulanır; **BPF (*Berkeley Packet Filter*)** sözdizimini kullanır.

* **İlkel Öğeler (*Primitives*):** `host 192.168.1.10`, `ether src 00:11:22:33:44:55`, `port 80`, `tcp`, `udp`, `icmp`.
* **Mantıksal Operatörler ve Parantezler:** `and` (`&&`), `or` (`||`), `not` (`!`), `( )`.

```text
tcp port 80
host 192.168.1.10
port 53 or port 80
not tcp dst host 192.168.1.10
```

### Yakalama Sonrası Filtreleme (Display Filters)

Belleğe yüklenmiş veya dosyadan açılmış trafik üzerinde detaylı analiz için kullanılır. Alan adları (`ip.addr`, `tcp.port`, `http.request.method`), karşılaştırma operatörleri (`==`, `!=`, `>`, `<`, `>=`, `<=`) ve mantıksal operatörler (`and`, `or`, `not`) desteklenir.

#### Temel ve Protokol Bazlı Örnekler

```text
# Protokol filtreleri
tcp
udp
http
http.request
http.response
http.response.code == 200
dns
dns.resp.name
dns.qry.name == "example.com"

# Koşul ve aralık filtreleri
http.request.method == "POST"
ip.addr >= 192.168.1.0 and ip.addr <= 192.168.1.255
http.response.code >= 400 and http.response.code <= 599
frame.len > 1000
```

#### Gelişmiş Filtre Operatörleri (`contains`, `matches`, `in`)

* **`contains`:** Belirtilen alt dizeyi (büyük/küçük harf duyarlı) içeren paketleri bulur:
  ```text
  http contains "example.com"
  ```
* **`matches`:** Düzenli ifadeye (*regex*) uyan paketleri bulur:
  ```text
  http.request.uri matches "[0-9]{4}$"
  ```
* **`in`:** Belirtilen değer kümesiyle eşleşen paketleri filtreler:
  ```text
  tcp.port in {80, 443, 53}
  ```

---

## Bölüm 8: Wireshark İstatistikleri

`Statistics` menüsü altındaki araçlar yakalama dosyasının genel görünümünü ve özet metriklerini sunar:

* **Resolved Addresses:** Yakalanan MAC ve IP adreslerinin çözümlenmiş makine adlarını (*hostname*) listeler.
* **Protocol Hierarchy:** Trafikteki protokol dağılımını, paket/bayt sayılarını ve yüzdelerini hiyerarşik olarak gösterir.
* **Conversations:** İki uç nokta arasındaki iletişim akışlarını *Ethernet*, *IPv4/IPv6*, *TCP* ve *UDP* sekmeleri altında listeler.
* **Endpoints:** En fazla trafik gönderen ve alan cihazları/IP adreslerini belirlemeyi sağlar.
* **DNS:** DNS sorgu/yanıt sayılarını, sorgulanan alan adlarını ve olası DNS gecikme/hatalarını gösterir.
* **HTTP:** HTTP istek yöntemleri (`GET`, `POST` vb.), durum kodları ve istek URL'lerinin dağılımını sunar.
* **IPv4 / IPv6 Statistics:** IP paket hacmini, kaynak/hedef dağılımını ve paket boyutu istatistiklerini görüntüler.

---

## Bölüm 9: Wireshark Analiz Araçları

### TCP Akışlarını Takip Etme ve Filtreleme

* **Follow TCP Stream:** Bir TCP oturumuna ait pakete sağ tıklayıp **`Follow > TCP Stream`** seçildiğinde tüm oturum verisi tek pencerede birleştirilmiş ve okunabilir biçimde görüntülenir.
* **Belirli Akışı İzole Etme:** Pakete sağ tıklayıp **`Apply as Filter > Selected`** (veya `Prepare as Filter`) seçilerek yalnızca ilgili akışa ait paketler filtrelenir.

### Yakalama Dosyasından Nesne / Dosya Çıkarma

HTTP veya FTP gibi protokoller üzerinden aktarılan dosyaları dışa aktarmak için:

1. Menüden **`File > Export Objects > HTTP`** (veya ilgili protokol) yolunu izleyerek listelenen dosyaları kaydedin.
2. Alternatif olarak ilgili pakete sağ tıklayıp **`Follow > HTTP Stream`** (veya `TCP Stream`) penceresinden **`Save As`** ile içeriği dışa aktarın.

---

## Ağ Trafiği Analizi — Sınav ve PCAP Analiz Rehberi

### Teorik ve `tcpdump` Soruları (1 – 3)

| # | Soru | Cevap |
| :--- | :--- | :--- |
| **1** | Mevcut arabirimleri listelemek için hangi komut kullanılır? *(Format: `command -X`)* | **`tcpdump -D`** |
| **2** | Belirli bir IP adresini filtrelemek için kullanılan anahtar kelime nedir? | **`host`** |
| **3** | `"example.pcap"` adlı dosyayı okumak için yazılacak komut nedir? | **`tcpdump -r example.pcap`** |

### PCAP Dosyaları Üzerinden Çözülecek Sorular İçin Wireshark Yol Haritası (4 – 20)

> Sınav arşivindeki **`capture.pcapng`** ve **`http_jpeg.pcapng`** dosyaları Wireshark ile açılarak aşağıdaki adımlarla ilgili değerler okunabilir:

| # | Soru | Dosya | Wireshark İnceleme Yolu / Filtre |
| :--- | :--- | :--- | :--- |
| **4** | Toplam paket sayısı nedir? | `capture.pcapng` | Alt **Durum Çubuğu** (`Packets: ...`) veya `Statistics > Summary / Capture File Properties` |
| **5** | Paket 73'ün hedef portu? | `capture.pcapng` | `Ctrl + G` (`Go to Packet: 73`) $\rightarrow$ **Transport Layer (`TCP`/`UDP`) > Destination Port** |
| **6** | Paket 5'in TTL (*time-to-live*) değeri? | `capture.pcapng` | `Go to Packet: 5` $\rightarrow$ **Internet Protocol Version 4 > Time to Live** |
| **7** | Bu TTL değeri genellikle hangi işletim sistemini işaret eder? | `capture.pcapng` | Varsayılan TTL referansları: **`64` $\rightarrow$ Linux/Unix**, **`128` $\rightarrow$ Windows**, **`255` $\rightarrow$ Cisco/Ağ Cihazı** |
| **8** | Paket 3'ün ICMP Data değeri nedir? | `capture.pcapng` | `Go to Packet: 3` $\rightarrow$ **Internet Control Message Protocol > Data** |
| **9** | `http` filtresi ile paket sayısı kaça düştü? | `capture.pcapng` | Görüntüleme filtresine `http` yazın $\rightarrow$ Alt **Durum Çubuğu** (`Displayed: ...`) |
| **10** | Paket 41'de TCP akışı takip edildiğinde gelen dosyanın adı nedir? | `capture.pcapng` | `Go to Packet: 41` $\rightarrow$ Sağ tık **`Follow > TCP Stream`** (veya `File > Export Objects > HTTP`) |
| **11** | Protokol hiyerarşisi istatistiklerine göre Frame toplam kaç byte? | `capture.pcapng` | **`Statistics > Protocol Hierarchy`** $\rightarrow$ `Frame` satırındaki **Bytes** sütunu |
| **12** | Durum kodu `200` olan HTTP paket sayısı kaçtır? | `capture.pcapng` | Görüntüleme filtresi: `http.response.code == 200` $\rightarrow$ Alt **Durum Çubuğu** (`Displayed`) |
| **13** | Paket 12'nin Transaction ID'si nedir? | `capture.pcapng` | `Go to Packet: 12` $\rightarrow$ **Domain Name System (DNS) > Transaction ID** |
| **14** | `redir.espn.gns.go.com` ile eşleşmiş IP adresi nedir? | `capture.pcapng` | Filtre: `dns.qry.name == "redir.espn.gns.go.com"` $\rightarrow$ DNS yanıt paketindeki **Answers > Address** |
| **15** | `80` portundan en çok bağlantıya sahip IPv4 adresi? | `capture.pcapng` | **`Statistics > Conversations > TCP`** (Port `80` filtreli konuşmalarda en yüksek paket/bayt sayısına sahip IP) |
| **16** | `10.2.2.101` adlı IP adresinin yaptığı saldırının ismi nedir? | `capture.pcapng` | Filtre: `ip.src == 10.2.2.101` (trafik desenine göre port taraması / SYN flood / brute-force vb. aktiviteyi inceleyin) |
| **17** | `POST` methoduna sahip paketin numarası nedir? | `capture.pcapng` | Filtre: `http.request.method == "POST"` $\rightarrow$ En soldaki **No.** sütunu |
| **18** | `admin` kullanıcısının parolası nedir? | `capture.pcapng` | `POST` paketine sağ tık **`Follow > HTTP Stream`** (veya **HTML Form URL Encoded** katmanı) |
| **19** | Trafikten yakalanmış dosyanın ismi nedir? | `http_jpeg.pcapng` | **`File > Export Objects > HTTP`** penceresindeki **Filename** sütunu |
| **20** | Dosyadaki söz kime ait? | `http_jpeg.pcapng` | `File > Export Objects > HTTP` üzerinden `.jpeg` dosyasını **Save** ile kaydedip görseli açın |