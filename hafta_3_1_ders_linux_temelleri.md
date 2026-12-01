# Hafta 3 — 1. Ders: Linux Temelleri

Bu doküman; Linux işletim sisteminin temel mimarisinden dosya sistemi hiyerarşisine, terminal ve kabuk kullanımından kullanıcı/grup/izin yönetimine, süreç ve ağ yönetimine kadar **Linux Temelleri** dersinin 14 bölümünü ve uygulama/sınav rehberini kapsamaktadır.

---

## İçindekiler

1. [Bölüm 1: Giriş](#bölüm-1-giriş)
2. [Bölüm 2: Linux Dağıtımları](#bölüm-2-linux-dağıtımları)
3. [Bölüm 3: Linux Kabuğu (Shell)](#bölüm-3-linux-kabuğu-shell)
4. [Bölüm 4: Dizinlerde Gezinti](#bölüm-4-dizinlerde-gezinti)
5. [Bölüm 5: Dosya ve Dizin İşlemleri](#bölüm-5-dosya-ve-dizin-işlemleri)
6. [Bölüm 6: Linux'ta Dosya ve Dizinleri Bulma Yöntemleri](#bölüm-6-linuxta-dosya-ve-dizinleri-bulma-yöntemleri)
7. [Bölüm 7: Metin Düzenleme](#bölüm-7-metin-düzenleme)
8. [Bölüm 8: Filtreler, Yönlendirme ve Boru Hattı (Pipe)](#bölüm-8-filtreler-yönlendirme-ve-boru-hattı-pipe)
9. [Bölüm 9: Paket Yönetimi](#bölüm-9-paket-yönetimi)
10. [Bölüm 10: Kullanıcı Yönetimi](#bölüm-10-kullanıcı-yönetimi)
11. [Bölüm 11: Grup Yönetimi](#bölüm-11-grup-yönetimi)
12. [Bölüm 12: Dosya ve Dizin İzinleri](#bölüm-12-dosya-ve-dizin-izinleri)
13. [Bölüm 13: Süreç (Process) Yönetimi](#bölüm-13-süreç-process-yönetimi)
14. [Bölüm 14: Ağ Yönetimi ve SSH](#bölüm-14-ağ-yönetimi-ve-ssh)
15. [Linux Temelleri — Sınav ve Lab Uygulama Rehberi](#linux-temelleri--sınav-ve-lab-uygulama-rehberi)

---

## Bölüm 1: Giriş

Linux, 1991 yılında **Linus Torvalds** tarafından geliştirilen ve gelişimini sürdüren, Unix mimarisine dayanan ücretsiz ve açık kaynaklı bir işletim sistemidir (OS). Süper bilgisayarlardan sunuculara, mobil cihazlardan kişisel iş istasyonlarına kadar geniş bir alanda stabilitesi, güvenliği ve esnekliği nedeniyle tercih edilir.

### Linux ve Windows Karşılaştırması

| Özellik | Linux | Windows |
| :--- | :--- | :--- |
| **Kaynak Kodu** | Açık Kaynak (Open Source). Kod incelenebilir ve değiştirilebilir. | Kapalı Kaynak (Closed Source). Kod gizlidir ve Microsoft'a aittir. |
| **Lisans** | Genellikle ücretsiz (GPL vb. açık kaynak lisanslar). | Ücretli lisans gerektirir. |
| **Dosya Sistemi** | Tek kök dizin (`/`) ve hiyerarşik ağaç yapısı; sürücü harfi yoktur. | Sürücü harfleri (`C:\`, `D:\`) kullanılır. |
| **Kullanıcı Arayüzü** | İsteğe bağlıdır; birden çok masaüstü ortamı (GNOME, KDE vb.) seçilebilir. | Yerleşik ve standart bir arayüz sunar. |
| **Güvenlik** | İzin tabanlı yapı ve açık kaynak yapısı sayesinde zararlı yazılımlara karşı dirençlidir. | Yaygın kullanım alanı nedeniyle kötü amaçlı yazılımların sık hedefidir. |
| **Donanım Desteği** | Çekirdek (Kernel) içinde yerleşik sürücülerle gelir; çoğu donanımı otomatik tanır. | Sürücülerin ayrıca yüklenmesi gerekebilir. |

### Linux Felsefesi

* **Özgürlük:** Yazılımı kontrol etme, inceleme, değiştirme ve yeniden dağıtma özgürlüğü sunar.
* **İşbirliği:** Küresel ölçekte binlerce geliştiricinin katkısıyla güncel ve güvenli kalır.
* **Şeffaflık:** Kaynak kodun erişilebilir olması denetlenebilirlik ve güven sağlar.
* **Her Şey Bir Dosyadır (Everything is a File):** Dokümanlar, dizinler, diskler, çevre birimleri, işlemler (processes) ve ağ bağlantıları dosya arayüzü üzerinden temsil edilir.
* **Küçük ve Özelleşmiş Araçlar:** *"Bir şeyi yap ve onu iyi yap."* Komutlar tek bir görevi iyi yapmak üzere tasarlanır; karmaşık işlemler borulama (`piping`) ile birleştirilir.

### Linux Nasıl Çalışır?

Sistemin merkezinde **Linux çekirdeği (Kernel)** bulunur. Çekirdek; CPU, bellek ve çevre birimleri gibi donanım kaynaklarını yönetir ve yazılımların fiziksel donanımla etkileşim kurmasını sağlar. Uygulamalar donanım işlemi talep ettiğinde istek çekirdeğe iletilir ve donanımın anlayacağı talimatlara dönüştürülür.

Linux, **çoklu görev (multitasking)** ve **çok kullanıcılı (multi-user)** çalışma yapısını destekler; bu özellik özellikle birden fazla kullanıcının aynı anda farklı işler yürüttüğü sunucu ortamlarında avantaj sağlar.

### Linux Dosya Sistemi Hiyerarşisi (FHS)

Linux, sürücü harfleri yerine `/` (root) dizininden başlayan tek bir hiyerarşik ağaç yapısı kullanır. Bu yapı **Filesystem Hierarchy Standard (FHS)** ile standartlaştırılmıştır.

| Dizin | Açıklama | İçerik Örneği |
| :--- | :--- | :--- |
| `/` (Root) | Dosya sisteminin kök/başlangıç dizinidir. | Tüm sistem dizinleri |
| `/bin` | Temel kullanıcı komutlarını barındırır. | `ls`, `cp`, `cat`, `bash` |
| `/boot` | Sistemin açılması için gerekli dosyaları içerir. | `vmlinuz` (Kernel), `initrd`, `GRUB` |
| `/dev` | Donanım aygıt dosyalarını barındırır. | `/dev/sda` (Disk), `/dev/tty` (Terminal) |
| `/etc` | Sistem genelindeki yapılandırma dosyalarının merkezidir. | `/etc/passwd`, `/etc/ssh/sshd_config` |
| `/home` | Standart kullanıcıların kişisel dizinlerini tutar. | `/home/kullanici` |
| `/lib` | Programların ve çekirdek modüllerinin ihtiyaç duyduğu kütüphaneleri içerir. | `libc.so`, Kernel modülleri |
| `/mnt` & `/media` | Geçici bağlanan diskler ve çıkarılabilir medya/USB aygıtları için kullanılır. | `/media/usb-disk` |
| `/opt` | Elle kurulan üçüncü parti uygulamalar için kullanılır. | Harici uygulamalar |
| `/proc` | Sanal dosya sistemi; çekirdek ve sistem/işlem bilgilerini sunar. | `/proc/cpuinfo`, `/proc/meminfo` |
| `/root` | `root` (sistem yöneticisi) kullanıcısının ev dizinidir. | Yöneticiye özel dosyalar |
| `/sbin` | Sistem yönetimi ve bakımına yönelik kritik komutları içerir. | `iptables`, `fdisk`, `reboot` |
| `/tmp` | Geçici dosyalar ve uygulama önbellekleri için kullanılır. | Geçici çalışma dosyaları |
| `/usr` | İkincil hiyerarşidir; kullanıcı uygulamaları ve paylaşılan veriler yer alır. | `/usr/bin/python`, `/usr/share` |
| `/var` | Çalışma sırasında boyutu değişen değişken verileri tutar. | Loglar (`/var/log`), Web içerikleri (`/var/www`) |

### Linux Mimarisi

1. **Donanım Katmanı (Hardware):** CPU, RAM, disk, ağ kartı gibi fiziksel bileşenler.
2. **Çekirdek Katmanı (Kernel):** Sistem kaynaklarını yöneten çekirdek yapı.
   * **Kernel Space (Çekirdek Alanı):** Yalnızca çekirdeğin erişebildiği, sürücülerin çalıştığı ve donanımla doğrudan konuşan bellek alanı.
   * **User Space (Kullanıcı Alanı):** Kullanıcı uygulamalarının çalıştığı alan; donanıma erişmek için sistem çağrıları (`System Call`) kullanır.
3. **Sistem Kütüphaneleri (System Libraries):** Çekirdek arayüzlerini uygulamaların kullanabileceği standart fonksiyonlara dönüştürür (örneğin `glibc`).
4. **Kabuk Katmanı (Shell):** Kullanıcı komutlarını alıp çekirdeğe ileten arayüz (`Bash`, `Zsh` vb.).
5. **Uygulama Katmanı (Applications):** Tarayıcılar, editörler, veritabanları ve kullanıcı programları.

### Linux Açılış Süreci (Boot Process)

1. **BIOS/UEFI:** Donanım kontrolü (`POST`) yapar ve önyüklenebilir aygıtı seçer.
2. **MBR/GPT:** Diskteki bölümleme ve önyükleme kayıtlarını okur.
3. **Bootloader (GRUB):** İşletim sistemi/çekirdek seçimini sunar ve seçilen Linux çekirdeğini RAM'e yükler.
4. **Kernel:** Donanımı algılar, sürücüleri yükler ve kök dosya sistemini (`/`) bağlar.
5. **Init System (Systemd / SysVinit):** `PID 1` olarak çalışır; servisleri, ağı ve giriş ekranını başlatır.

---

## Bölüm 2: Linux Dağıtımları

Linux çekirdeği üzerine kurulu, paketlenmiş yazılım bileşenleri, kütüphaneler ve isteğe bağlı grafik arayüzlerle sunulan bütünleşik işletim sistemlerine **dağıtım** veya **distro** denir. Farklı kullanım senaryolarına göre özelleştirilmiş dağıtımlar bulunur.

### Bir Dağıtımın Temel Bileşenleri

* **Linux Çekirdeği:** Donanım ve sistem kaynaklarını yönetir.
* **Sistem Kütüphaneleri:** Uygulamaların çekirdekle iletişim kurmasını sağlar.
* **Yazılım Uygulamaları:** Sistem araçları ve son kullanıcı yazılımları.
* **Paket Yöneticisi:** Yazılım kurma, güncelleme ve kaldırma işlemlerini yönetir.
* **Önyükleyici (Bootloader):** Açılışta çekirdeğin belleğe yüklenmesini sağlar.
* **Grafik Kullanıcı Arayüzü (GUI):** İsteğe bağlıdır; GNOME, KDE, XFCE gibi masaüstü ortamları sunar.

### Kullanım Amacına Göre Dağıtım Seçimi

| İhtiyaç / Kullanıcı Tipi | Önerilen Dağıtım | Gerekçe |
| :--- | :--- | :--- |
| **Yeni Başlayanlar** | Linux Mint, Ubuntu | Kolay kurulum, tanıdık iş akışı ve yaygın donanım uyumluluğu. |
| **Siber Güvenlik / Sızma Testi** | Kali Linux, Parrot OS | Analiz, ağ tarama ve sızma testi araçlarının hazır gelmesi. |
| **Sunucu (Server)** | Ubuntu Server, Debian, Rocky Linux | Yüksek kararlılık, düşük kaynak tüketimi ve sunucu odaklı yapı. |
| **Geliştirici / Programcı** | Fedora, Manjaro | Güncel araç zincirleri, kütüphaneler ve geliştirme paketleri. |
| **Eski Donanımlar** | Lubuntu, Xubuntu | Düşük sistem gereksinimi ve hafif masaüstü ortamları. |
| **İleri Düzey / Özelleştirme** | Arch Linux | Adım adım kurulum ve tam sistem kontrolü. |

### Paket Yönetim Sistemine Göre Ana Aileler

| Aile | Paket Formatı | Paket Yöneticisi | Örnek Dağıtımlar | Özellik |
| :--- | :--- | :--- | :--- | :--- |
| **Debian** | `.deb` | `apt`, `dpkg` | Ubuntu, Kali, Mint, Debian | Geniş ekosistem ve yaygın topluluk desteği. |
| **Red Hat** | `.rpm` | `dnf`, `yum`, `rpm` | Fedora, CentOS, RHEL, Rocky | Kurumsal sunucu ve iş istasyonu ortamlarında yaygın. |
| **Arch** | `.pkg.tar.zst` | `pacman` | Arch, Manjaro | Sürekli güncel paket yaklaşımı (`Rolling Release`). |

### Öne Çıkan Dağıtımlar

* **Ubuntu:** Debian tabanlıdır; masaüstü ve sunucu alanlarında yaygındır, varsayılan masaüstü ortamı GNOME'dur ve geniş kaynak/dokümantasyon desteğine sahiptir.
* **Fedora:** Red Hat tabanlıdır; güncel teknolojileri erken sunmasıyla öne çıkar ve geliştiriciler tarafından sık tercih edilir.
* **CentOS / Rocky Linux:** RHEL uyumlu sunucu dağıtımlarıdır; uzun süreli kararlılık gerektiren sistemlerde kullanılır.
* **Debian:** Kararlılık ve güvenilirliğe odaklanır; paket sürümleri kapsamlı test süreçlerinden geçtiği için istikrarlıdır.
* **Kali Linux:** Debian tabanlıdır; sızma testi ve güvenlik analizine odaklanır (Wireshark, Nmap, Metasploit vb. araçlarla gelir; günlük kullanım için önerilmez).
* **Arch Linux:** Komut satırı ağırlıklı kurulum sunar ve **Rolling Release** modeliyle çalışır.

### Sürüm Modelleri: Fixed vs. Rolling

1. **Sabit Sürüm (Fixed Release):** Belirli aralıklarla yeni sürüm çıkarır (örneğin Ubuntu LTS/sürümleri); öngörülebilirlik ve kararlılık sağlar.
2. **Yuvarlanan Sürüm (Rolling Release):** Sabit sürüm numaraları yerine paket ve çekirdek güncellemeleri sürekli sunulur (örneğin Arch Linux); güncel yazılımlar sunar ancak güncelleme sonrası uyumsuzluk/hata riski daha yüksek olabilir.

---

## Bölüm 3: Linux Kabuğu (Shell)

**Kabuk (Shell)**, kullanıcının girdiği komutları yorumlayıp çekirdeğe ileten ve çekirdekten dönen çıktıları kullanıcıya sunan arayüzdür. Kullanıcılar sistemle **Komut Satırı (CLI)** veya **Grafik Arayüz (GUI)** üzerinden etkileşim kurabilir. CLI; hız, otomasyon (script yazımı) ve SSH üzerinden uzak sunucu yönetimi açısından kritik öneme sahiptir.

### Kabuk Çeşitleri ve Terminal

* **Bash (Bourne Again Shell):** Çoğu Linux dağıtımında varsayılan olarak gelen yaygın kabuktur.
* **Zsh (Z Shell):** Bash uyumluluğunun yanında gelişmiş tamamlama ve özelleştirme özellikleri sunar.
* **Fish:** Kullanıcı dostu sözdizimi vurgulama ve öneri özellikleri sunar.

Aktif kabuğu kontrol etmek için:

```bash
echo $SHELL
# /bin/bash
```

**Terminal**, kabukla etkileşim kurmak için komutların girildiği ve çıktıların görüntülendiği metin tabanlı pencere/uygulamadır.

### Temel Terminal Komutları

* **`clear`:** Terminal ekranındaki mevcut çıktıları temizler ve imleci üste taşır.
* **`history`:** Önceki komutları sıra numaralarıyla listeler; `!N` ifadesi (örneğin `!4`) ilgili sıradaki komutu yeniden çalıştırır.
* **`type <komut>`:** Bir komutun `alias`, kabuk yerleşik komutu (`builtin`) veya diskteki çalıştırılabilir dosya olduğunu gösterir:

```bash
type ls
# ls is aliased to `ls --color=auto'
type cd
# cd is a shell builtin
type grep
# grep is /usr/bin/grep
```

### Kabuk Yapılandırma Dosyaları (`.bashrc`, `.zshrc`)

Yeni bir etkileşimli kabuk oturumu açıldığında kullanıcı ev dizinindeki (`~` / `/home/kullanici`) yapılandırma dosyaları okunur (`~/.bashrc` veya `~/.zshrc`). Takma ad (`alias`) tanımlamak ve uygulamak için:

```bash
nano ~/.bashrc
# Dosyanın sonuna ekleyin:
# alias c='clear'

source ~/.bashrc
c
```

### Çevre Değişkenleri (Environment Variables)

Sistem ve uygulamaların davranışını etkileyen dinamik değerlerdir:

| Değişken | Açıklama |
| :--- | :--- |
| `$HOME` | Kullanıcının ev dizini (`/home/kullanici`). |
| `$USER` | Aktif kullanıcı adı. |
| `$PWD` | Bulunulan çalışma dizini (`Present Working Directory`). |
| `$SHELL` | Kullanılan kabuk programının yolu. |
| `$PATH` | Komutların aranacağı dizinlerin `:` ile ayrılmış listesi. |

```bash
echo $HOME
echo $USER
echo $PWD
printenv PATH
```

### Komut Zincirleme Operatörleri

* **`;` (Sıralı Çalıştırma):** İlk komut tamamlandıktan sonra, başarılı olsun veya hata versin, ikinci komutu çalıştırır:
  ```bash
  echo "Birinci Komut" ; date
  ```
* **`&&` (Başarılıysa Devam Et):** İlk komut hatasız (çıkış kodu `0`) tamamlanırsa ikinci komutu çalıştırır:
  ```bash
  mkdir test_dizinu && cd test_dizinu
  ```
* **`||` (Hata Varsa Çalıştır):** İlk komut başarısız olursa (sıfırdan farklı çıkış kodu dönerse) ikinci komutu çalıştırır:
  ```bash
  cd olmayan_dizin || echo "Böyle bir dizin yok!"
  ```

### Betiklerin Başlangıcı (Shebang `#!`)

Bir betik dosyasının hangi yorumlayıcı ile çalıştırılacağını belirtmek için ilk satıra `#!` (shebang) eklenir:

```bash
#!/bin/bash
echo "Merhaba Dünya"
```

---

## Bölüm 4: Dizinlerde Gezinti

Linux terminalinde dizinler arası geçiş, dosya listeleme ve dizin yapısını inceleme işlemleri temel komutlarla yürütülür.

### Dizin ve Yol (Path) Kavramları

* **Kök Dizin (`/`) (Root):** Dosya sisteminin en üst başlangıç noktasıdır.
* **Mutlak Yol (Absolute Path):** Kök dizinden (`/`) başlayarak tam adresi belirtir (örneğin `/home/mehmet/resimler/tatil.jpg`).
* **Göreceli Yol (Relative Path):** Bulunulan çalışma dizinine göre hedefi tarif eder (örneğin `resimler/tatil.jpg`).

### Bulunulan Dizin ve Yol Komutları

* **`pwd` (Print Working Directory):** Aktif çalışma dizininin mutlak yolunu yazdırır:
  ```bash
  pwd
  # /home/user
  ```
* **`realpath <dosya>`:** Dosyanın mutlak yolunu gösterir.
* **`basename <yol>`:** Yol ifadesindeki son bileşeni (dosya veya dizin adını) döndürür.
* **`dirname <yol>`:** Yol ifadesinin dizin kısmını döndürür.

### Dizin Değiştirme (`cd`)

| Komut | İşlev | Örnek Geçiş |
| :--- | :--- | :--- |
| `cd <dizin>` | Hedef dizine geçer (mutlak veya göreceli yol ile). | `cd /var/www` veya `cd projeler` |
| `cd ..` | Bir üst dizine çıkar. | `/var/www` $\rightarrow$ `/var` |
| `cd ~` | Kullanıcının ev dizinine döner. | `/var/log` $\rightarrow$ `/home/user` |
| `cd -` | Önceki çalışma dizinine geri döner. | `/etc` $\rightarrow$ önceki dizin |

### Dosya ve Dizin Listeleme (`ls`)

| Parametre | Açıklama |
| :--- | :--- |
| `-l` | Uzun liste: İzinler, hard link sayısı, sahip, grup, boyut (bayt) ve tarih/saat bilgisi. |
| `-a` | Gizli dosyalar (`.` ile başlayanlar) dahil tüm girdileri gösterir; `.` ve `..` girdilerini içerir. |
| `-h` | Boyutları insan tarafından okunabilir biçimde (`K`, `M`, `G`) gösterir (`-l` ile birlikte kullanılır). |
| `-t` | Son değiştirilme zamanına göre (en yeni en üstte) sıralar. |
| `-r` | Sıralamayı tersine çevirir. |
| `-R` | Alt dizinleri özyineli (`recursive`) olarak listeler. |
| `-S` | Dosya boyutuna göre (büyükten küçüğe) sıralar. |

Örnek kullanımlar:

```bash
ls -l
ls -la
ls -lh
ls -lt
ls -R
ls -lS
```

`ls -l` çıktısındaki alanlar sırasıyla şöyledir: **dosya türü ve izinleri** (`d` dizin, `-` düzenli dosya, `l` sembolik bağlantı), **hard link sayısı**, **sahip kullanıcı**, **sahip grup**, **boyut (bayt)**, **zaman damgası** ve **ad**.

### Dizin Yığını (`pushd` / `popd`) ve Ağaç Görünümü (`tree`)

* **`pushd <dizin>` ve `popd`:** Geçerli dizini yığına (`directory stack`) kaydedip yeni dizine geçer; `popd` ile yığındaki önceki dizine geri döner:
  ```bash
  pushd /var/log
  popd
  ```
* **`tree`:** Dizin hiyerarşisini ağaç yapısında gösterir (`-L <seviye>` derinlik sınırlar):
  ```bash
  tree -L 2
  ```

---

## Bölüm 5: Dosya ve Dizin İşlemleri

Linux'ta her dosya diskte **veri** ve **inode** (*Index Node* — sahip, izinler, boyut, zaman damgaları ve disk blok adresleri gibi üst verileri tutan kayıt) ile temsil edilir; dosya adı ise bir inode'a işaret eden giriş/etikettir.

### Dosya ve Dizin Oluşturma (`touch`, `mkdir`)

* **`touch <dosya>`:** Dosya yoksa `0` baytlık boş dosya oluşturur; varsa erişim/değiştirme zaman damgalarını günceller:
  ```bash
  touch notlar.txt
  touch dosya{1..3}.txt
  ```
* **`mkdir <dizin>`:** Yeni dizin oluşturur. Üst dizinler mevcut değilse `-p` (`--parents`) parametresiyle ara dizinler de oluşturulur:
  ```bash
  mkdir projeler
  mkdir -p projeler/python/uygulama
  ```

### Kopyalama, Taşıma ve Silme (`cp`, `mv`, `rm`, `rmdir`)

| Komut | İşlev |
| :--- | :--- |
| `cp <kaynak> <hedef>` | Dosyayı kopyalar. |
| `cp -r <dizin> <hedef>` | Dizini ve içeriğini özyineli kopyalar. |
| `cp -i <kaynak> <hedef>` | Üzerine yazmadan önce onay ister (`interactive`). |
| `cp --backup <kaynak> <hedef>` | Hedefte aynı isim varsa mevcut dosyayı `~` sonekli yedek olarak saklar. |
| `mv <kaynak> <hedef>` | Dosya/dizini taşır veya aynı dizinde yeniden adlandırır. |
| `rm <dosya>` | Dosyayı siler (terminalde geri dönüşüm kutusu yoktur; işlem kalıcıdır). |
| `rm -i <dosya>` | Silmeden önce onay ister. |
| `rm -r <dizin>` | Dolu dizinleri içeriğiyle birlikte siler. |
| `rm -rf <dizin>` | Zorla ve onay sormadan siler (dikkatli kullanılmalıdır). |
| `rmdir <dizin>` | Yalnızca içi boş dizinleri siler. |

### Dosya Türü, Inode ve Bağlantılar (`file`, `stat`, `ln`)

* **`file <dosya>`:** Uzantıdan bağımsız olarak dosyanın gerçek türünü (örneğin `ELF`, `ASCII text`) tespit eder.
* **`stat <dosya>`:** Inode numarası, boyut, blok bilgisi, izinler ve `Access` / `Modify` / `Change` zaman damgalarını gösterir.
* **`ls -i`:** Dosyaların inode numaralarını listeler.

#### Hard Link ve Soft Link (Sembolik Bağlantı)

* **Hard Link (`ln <kaynak> <hedef>`):** Aynı inode'a işaret eden ek bir dizin girdisi oluşturur. Orijinal ad silinse bile diğer bağlantı durduğu sürece veri korunur; yalnızca aynı dosya sistemi/bölüm içinde çalışır.
* **Soft Link / Sembolik Link (`ln -s <hedef_yol> <bag_adi>`):** Hedef yol bilgisini içeren ayrı bir bağlantı dosyası (`l` tipi, farklı inode) oluşturur. Farklı dosya sistemleri arasında çalışabilir; hedef silinirse bağlantı kırık (`broken symlink`) hale gelir.

### Düşük Seviyeli Kopyalama (`dd`)

Blok düzeyinde kopyalama ve disk/ISO işlemleri için kullanılır (örneğin bir ISO imajını USB belleğe yazmak):

```bash
sudo dd if=linux.iso of=/dev/sdb bs=4M status=progress
```

* `if`: Girdi dosyası (`input file`).
* `of`: Çıktı dosyası/aygıtı (`output file`).
* `bs`: Blok boyutu (`block size`).
* `status=progress`: İlerleme bilgisini gösterir.

---

## Bölüm 6: Linux'ta Dosya ve Dizinleri Bulma Yöntemleri

### `find` Komutu

Belirtilen dizin ağacında kriterlere göre arama yapar ve eşleşen öğeler üzerinde işlem çalıştırabilir:

```text
find [NEREDE] [KRİTER] [EYLEM]
```

* **İsim ve Tür Kriterleri:**
  ```bash
  find / -name "notlar.txt"
  find . -iname "ReSiM.Jpg"
  find /home -type d
  find /etc -type d -name "ssh"
  ```
* **Boyut ve Sahip Kriterleri:**
  ```bash
  find / -size +100M
  find / -size +1G
  find /var -user www-data
  ```
* **Mantıksal Operatörler (`-a` / VE, `-o` / VEYA, `-not` / DEĞİL):**
  ```bash
  find . -name "*.txt" -size +1M
  find . -name "*.jpg" -o -name "*.png"
  find . -not -user root
  ```
* **Eylem Çalıştırma (`-exec` ve `xargs`):**
  ```bash
  find . -name "*.tmp" -exec rm {} \;
  find . -name "*.log" | xargs rm
  ```

### `locate` ve `which` Komutları

* **`locate <desen>`:** `updatedb` tarafından oluşturulan dosya veritabanında hızlı arama yapar. Çok yeni dosyalar veritabanı güncellenene kadar görünmeyebilir; güncellemek için `sudo updatedb` çalıştırılır.
* **`which <komut>`:** Bir komutun `$PATH` üzerindeki çalıştırılabilir dosya yolunu gösterir:
  ```bash
  which python
  ```

### `grep` ile Dosya İçinde Arama

Dosya adları yerine dosya satırları içinde desen/metin arar (`-r` özyineli dizin araması, `-i` büyük/küçük harf duyarsız arama):

```bash
grep "Error" server.log
grep "^User" config.txt
grep -r -i "error" /var/log/
```

#### Temel Düzenli İfade (Regex) Sembolleri

| Sembol | Anlamı | Örnek |
| :--- | :--- | :--- |
| `^` | Satır başı | `grep "^Hata" log.txt` |
| `$` | Satır sonu | `grep "tamam$" log.txt` |
| `.` | Yeni satır hariç herhangi bir tek karakter | `grep "k.t" kelimeler.txt` |
| `*` | Öncekinin tekrarı (0 veya daha fazla) | `grep "ab*" kod.txt` |

---

## Bölüm 7: Metin Düzenleme

### `nano` Editörü

Çoğu dağıtımda hazır bulunan, alt menüsünde `^` (`Ctrl`) ile gösterilen kısayollarla çalışan kullanıcı dostu terminal metin düzenleyicisidir:

```bash
nano note.txt
cat note.txt
```

* **`Ctrl + O`:** Kaydet (`Write Out`).
* **`Ctrl + X`:** Çıkış (`Exit`).
* **`Ctrl + W`:** Metin içinde ara (`Where Is`).
* **`Ctrl + K`:** Satırı kes.
* **`Ctrl + U`:** Kesilen/kopyalanan satırı yapıştır.

### `vim` Editörü

Klavye odaklı, modal çalışmaya dayalı güçlü metin düzenleyicisidir:

```bash
vim script.sh
```

#### Temel Modlar

1. **Normal Mod:** Varsayılan moddur; gezinme ve komut/düzenleme kısayolları burada çalışır (`Esc` ile her zaman bu moda dönülür).
2. **Insert Modu:** Metin ekleme modudur; Normal modda `i` tuşuyla geçilir (`-- INSERT --`).
3. **Visual Mod:** Metin seçimi içindir; Normal modda `v` tuşuyla geçilir.

#### Sık Kullanılan `vim` Kısayolları

| Tuş / Komut | İşlev |
| :--- | :--- |
| `i` | Insert (ekleme) moduna geçer. |
| `Esc` | Normal moda döner. |
| `:w` | Dosyayı kaydeder (`write`). |
| `:q` | Çıkış yapar (`quit`). |
| `:wq` | Kaydedip çıkar. |
| `:q!` | Değişiklikleri kaydetmeden zorla çıkar. |
| `dd` | Bulunulan satırı siler/keser. |
| `yy` | Bulunulan satırı kopyalar. |
| `p` | Yapıştırır. |
| `u` | Son işlemi geri alır (`undo`). |
| `/<kelime>` | Belirtilen kelimeyi arar (`n` ile sonraki eşleşmeye geçer). |

### Diğer Editörler

* **`view <dosya>`:** Dosyayı salt-okunur (`read-only`) modda açarak yanlışlıkla değişiklik yapılmasını önler.
* **Grafiksel Editörler:** Masaüstü ortamı varsa `gedit`, `kate` veya `code .` (VS Code) gibi araçlar kullanılabilir.

---

## Bölüm 8: Filtreler, Yönlendirme ve Boru Hattı (Pipe)

Filtreler; düz metni standart girdiden (`STDIN`) alan, işleyip dönüştüren ve standart çıktıya (`STDOUT`) aktaran programlardır. Boru hattı (`|`) operatörüyle bir komutun çıktısı doğrudan bir sonraki komutun girdisine bağlanır.

### Standart Akışlar ve Yönlendirme (Redirection)

Linux'ta her sürecin üç standart veri akışı vardır:
* **`STDIN` (`0`):** Standart girdi (varsayılan: klavye).
* **`STDOUT` (`1`):** Standart çıktı (varsayılan: terminal ekranı).
* **`STDERR` (`2`):** Standart hata çıktısı (varsayılan: terminal ekranı).

| Operatör | Açıklama | Örnek Komut |
| :--- | :--- | :--- |
| `>` | `STDOUT` çıktısını dosyaya yazar (dosya varsa üzerine yazar). | `ls > liste.txt` |
| `>>` | `STDOUT` çıktısını dosyanın sonuna ekler. | `echo "Son satır" >> not.txt` |
| `2>` | `STDERR` hata mesajlarını dosyaya/aygıta yönlendirir. | `find / -name "gizli_dosya" 2> /dev/null` |
| `<` | Dosya içeriğini komuta `STDIN` olarak verir. | `wc -l < liste.txt` |
| `\|` | İlk komutun çıktısını ikinci komutun girdisine aktarır (`Pipe`). | `cat dosya \| grep "aranan"` |

### Temel Metin İşleme Araçları

* **`cat <dosya>`:** Dosya içeriğini terminale yazdırır.
* **`head -n <N> <dosya>`:** Dosyanın ilk `N` satırını gösterir (varsayılan: `10`).
* **`tail -n <N> <dosya>` / `tail -f <dosya>`:** Dosyanın son `N` satırını gösterir; `-f` (`follow`) canlı log takibi yapar.
* **`sort <dosya>`:** Satırları alfabetik/sayısal olarak sıralar.
* **`uniq` / `uniq -c`:** Ardışık tekrar eden satırları eler; `-c` tekrar sayısını gösterir (tüm dosyadaki tekrarları bulmak için önce `sort` ile sıralanmalıdır: `sort isimler.txt | uniq -c`).
* **`grep <desen> <dosya>`:** Eşleşen satırları filtreler (`-i` harf duyarsız, `-v` eşleşmeyenleri gösterir, `-r` dizin içi özyineli arama).
* **`wc <dosya>`:** Sırasıyla satır, kelime ve bayt/karakter sayısını verir (`wc -w` yalnızca kelime sayısını verir).
* **`cut -d "<ayirici>" -f <sutun> <dosya>`:** Belirtilen ayırıcıya göre sütun keser (örneğin `cut -d ":" -f 1 /etc/passwd`).
* **`awk`:** Satırları alanlara (`$1`, `$2`, ...) bölerek sütun bazlı işlem yapar:
  ```bash
  ps aux | awk '{print $1, $11}' | head -n 3
  ```
* **`sed 's/eski/yeni/' <dosya>`:** Akış düzenleyici olarak metin değiştirme/filtreleme yapar (kalıcı dosya değişikliği için `-i` kullanılır).
* **`tee <dosya>`:** Girdiyi hem ekrana yazdırır hem de belirtilen dosyaya kaydeder.
* **`diff <dosya1> <dosya2>`:** İki dosya arasındaki satır farklarını gösterir.
* **`tr "a-z" "A-Z"`:** Standart girdideki karakterleri dönüştürür veya siler.

---

## Bölüm 9: Paket Yönetimi

Linux dağıtımlarında yazılımlar; bağımlılıklarıyla birlikte paketlenmiş dosyalar (`.deb`, `.rpm`, `.pkg.tar.zst`) ve resmi sunucu depoları (**Repository**) üzerinden paket yöneticileriyle kurulur, güncellenir ve kaldırılır.

### Paket Yönetim Sistemleri Karşılaştırması

| Sistem | Paket Formatı | Paket Yöneticisi | Dağıtımlar | Örnek Komut |
| :--- | :--- | :--- | :--- | :--- |
| **APT** | `.deb` | `apt`, `dpkg` | Debian, Ubuntu, Kali | `apt install git` |
| **RPM** | `.rpm` | `dnf`, `yum` | Fedora, RHEL, CentOS | `dnf install git` |
| **Pacman** | `.pkg.tar.zst` | `pacman` | Arch, Manjaro | `pacman -S git` |
| **Snap / Flatpak** | Kapsayıcı paket | `snap`, `flatpak` | Çapraz dağıtım | `snap install spotify` |

### APT ve DPKG Kullanımı (Debian / Ubuntu)

* **Depo listesini güncelleme ve yükseltme:**
  ```bash
  sudo apt update
  sudo apt upgrade
  sudo apt dist-upgrade
  ```
* **Paket arama ve bilgi görüntüleme:**
  ```bash
  sudo apt search htop
  sudo apt search --names-only htop
  apt show htop
  apt-cache policy htop
  ```
* **Paket kurma, kaldırma ve temizlik:**
  ```bash
  sudo apt install htop
  sudo apt remove htop       # Yapılandırma dosyalarını korur
  sudo apt purge htop        # Yapılandırma dosyaları dahil kaldırır
  sudo apt autoremove        # Kullanılmayan bağımlılıkları temizler
  ```
* **Yerel `.deb` paketi kurma (`dpkg`):**
  ```bash
  sudo dpkg -i discord.deb
  sudo apt install -f        # Eksik bağımlılıkları tamamlar
  ```

---

## Bölüm 10: Kullanıcı Yönetimi

Linux çok kullanıcılı bir sistemdir. Her kullanıcının benzersiz bir kullanıcı adı, **UID** (*User ID*), ev dizini (`/home/<kullanici>`) ve yetki sınırları vardır. `root` kullanıcısı (`UID 0`) tam sistem yetkisine sahiptir; servisler için oluşturulan hesaplar ise sistem kullanıcılarıdır.

### Kullanıcı Oluşturma, Sorgulama ve Düzenleme

* **Kullanıcı oluşturma:**
  ```bash
  sudo adduser mehmet                   # Etkileşimli olarak ev dizini ve şifreyi ayarlar
  sudo useradd -m -s /bin/bash ali      # -m: ev dizini oluşturur, -s: varsayılan kabuğu ayarlar
  ```
* **Kullanıcı ve oturum bilgisi:**
  ```bash
  id mehmet      # UID, GID ve grup üyeliklerini gösterir
  who            # Sisteme bağlı aktif kullanıcıları listeler
  w              # Bağlı kullanıcıları ve çalıştırdıkları süreçleri gösterir
  last           # Geçmiş oturum açma kayıtlarını listeler
  ```
* **Kullanıcı güncelleme, parola süresi ve silme:**
  ```bash
  sudo usermod -aG sudo mehmet          # Kullanıcıyı ek gruba dahil eder
  sudo usermod -L mehmet                # Hesabı kilitler
  sudo usermod -U mehmet                # Hesap kilidini açar
  sudo chage -l mehmet                  # Parola geçerlilik bilgilerini listeler
  sudo chage -M 90 mehmet               # Parola geçerlilik süresini 90 gün yapar
  sudo userdel -r mehmet                # Kullanıcıyı ev diziniyle birlikte siler
  ```

### Kritik Kullanıcı Dosyaları ve Dizinleri

1. **`/etc/passwd`:** Sistemdeki tüm kullanıcıların temel hesap bilgilerini tutar (`:` ile ayrılmış 7 alan):
   `kullanici_adi:parola_yer_tutucu(x):UID:GID:aciklama(GECOS):ev_dizini:kabuk`
2. **`/etc/shadow`:** Parola özetlerini (*hash*, örneğin `$6$` SHA-512; `!` veya `*` kilitli hesap) ve parola yaşlandırma politikalarını tutar; yalnızca `root` tarafından okunabilir.
3. **`/etc/skel`:** Yeni kullanıcı oluşturulurken ev dizinine otomatik kopyalanan şablon dosya ve ayarları (örneğin `.bashrc`) barındırır.

---

## Bölüm 11: Grup Yönetimi

Gruplar, birden fazla kullanıcıya ortak dosya ve kaynak erişim izinlerini merkezi olarak tanımlamak için kullanılır. Grup tanımları `/etc/group` dosyasında (`grup_adi:x:GID:uyeler` biçiminde) tutulur.

### Temel Grup Komutları

* **`groupadd <grup>`:** Yeni grup oluşturur.
* **`groupdel <grup>`:** Mevcut grubu siler.
* **`groups [kullanici]`:** Kullanıcının üye olduğu grupları listeler.
* **`getent group <grup>`:** Belirtilen grubun `/etc/group` kaydını gösterir.
* **`usermod -aG <grup> <kullanici>`:** Kullanıcıyı mevcut gruplarını koruyarak (`-a`) yeni gruba ekler.
* **`gpasswd -d <kullanici> <grup>`:** Kullanıcıyı gruptan çıkarır.

### Pratik Senaryo: Ortak Proje Dizini

```bash
sudo groupadd proje
sudo usermod -aG proje ali
sudo mkdir /opt/proje
sudo chown :proje /opt/proje
sudo chmod 770 /opt/proje
```

---

## Bölüm 12: Dosya ve Dizin İzinleri

Linux'ta her dosya ve dizinin gizliliğini, bütünlüğünü ve güvenliğini sağlamak amacıyla sahiplik ve erişim izinleri tanımlanır.

### İzin Yapısını Okuma (`ls -l`)

`ls -l` çıktısındaki 10 karakterlik izin dizisinin ilk karakteri dosya türünü (`-` düzenli dosya, `d` dizin, `l` sembolik link), kalan 9 karakter ise üçerli gruplar halinde **Sahip (User - `u`)**, **Grup (Group - `g`)** ve **Diğerleri (Others - `o`)** yetkilerini belirtir:

```text
- rwx r-x r--
│ └─┬─┘ └─┬─┘ └─┬─┘
│   │     │     └── Diğerleri (Others - o)
│   │     └──────── Grup (Group - g)
│   └────────────── Sahip (User - u)
└────────────────── Dosya Türü (-: dosya, d: dizin)
```

| Yetki | Dosya Üzerindeki Anlamı | Dizin Üzerindeki Anlamı |
| :--- | :--- | :--- |
| **`r` (Read)** | Dosya içeriğini okuma | Dizin içeriğini listeleme (`ls`) |
| **`w` (Write)** | Dosyayı değiştirme / üzerine yazma | Dizin içinde dosya oluşturma / silme / yeniden adlandırma |
| **`x` (Execute)** | Dosyayı program veya betik olarak çalıştırma | Dizine giriş yapma (`cd`) ve içindeki öğelere erişme |
| **`-`** | İlgili yetkinin tanımlı olmadığını belirtir | İlgili yetkinin tanımlı olmadığını belirtir |

### Oktal (Sayısal) İzin Değerleri ve `chmod`

Her yetki ikilik tabanda bir sayısal değere karşılık gelir: **`r` = `4`**, **`w` = `2`**, **`x` = `1`**.

| Sembolik | Oktal | Anlamı |
| :--- | :--- | :--- |
| `rwx` | `7` (`4+2+1`) | Okuma, yazma ve çalıştırma |
| `rw-` | `6` (`4+2`) | Okuma ve yazma |
| `r-x` | `5` (`4+1`) | Okuma ve çalıştırma |
| `r--` | `4` | Yalnızca okuma |
| `---` | `0` | Yetki yok |

```bash
chmod 755 script.sh       # Sahip: rwx (7), Grup: r-x (5), Diğerleri: r-x (5)
chmod 600 ozel.txt        # Yalnızca sahip okuyup yazabilir
chmod o+w notes.txt       # Diğer kullanıcılara yazma izni ekler
chmod ugo+rwx notes.txt   # Tüm sınıflara tam yetki verir (777)
```

### Özel İzinler (SUID, SGID, Sticky Bit)

| Ad | Oktal Değer | Uygulandığı Yer | İşlevi | Örnek |
| :--- | :--- | :--- | :--- | :--- |
| **SUID** | `4000` | Dosya | Çalıştıran kişinin komutu dosya sahibinin yetkisiyle çalıştırmasını sağlar (`-rwsr-xr-x`). | `/usr/bin/passwd` |
| **SGID** | `2000` | Dizin / Dosya | Dizinde oluşturulan yeni dosyaların dizinin grubunu devralmasını sağlar (`drwxr-sr-x`). | Ortak proje dizinleri |
| **Sticky Bit** | `1000` | Dizin | Dizindeki dosyaların yalnızca dosya sahibi (veya `root`) tarafından silinebilmesini sağlar (`drwxrwxrwt`). | `/tmp` |

```bash
chmod 4755 dosya
chmod 1777 /tmp
```

### `umask` ve Dosya Öznitelikleri (`chattr`, `lsattr`)

* **`umask`:** Yeni oluşturulan dosya ve dizinlerin varsayılan izinlerinden çıkarılacak maske değeridir (varsayılan `0022` için dosyalar `666 - 022 = 644`, dizinler `777 - 022 = 755` olarak oluşturulur).
* **`chattr` / `lsattr`:** Dosya sistemine özel öznitelikleri yönetir. `+i` (*immutable*) özniteliği eklendiğinde dosya `root` dahil kimse tarafından silinemez veya değiştirilemez:
  ```bash
  sudo chattr +i kritik_dosya.conf
  lsattr kritik_dosya.conf
  sudo chattr -i kritik_dosya.conf
  ```

---

## Bölüm 13: Süreç (Process) Yönetimi

Linux'ta çalışan her program veya komut bellekte benzersiz bir **PID** (*Process ID*) ile temsil edilen bir süreçtir (**Process**). Süreçler ön planda (**Foreground**) veya arka planda (**Background**, komut sonuna `&` eklenerek) çalıştırılabilir.

### Oturum İçi İş Kontrolü (Job Control)

```bash
ping 127.0.0.1 &    # Süreci arka planda başlatır ([1] 54017)
jobs                # Arka plandaki işleri listeler
fg %1               # 1 numaralı işi ön plana getirir
# Ctrl + C          # Ön plandaki süreci sonlandırır (SIGINT)
# Ctrl + Z          # Ön plandaki süreci duraklatır (SIGSTOP)
```

### Sistem Genelinde Süreç İzleme (`ps`, `top`)

* **`ps aux`:** Sistemdeki tüm süreçlerin anlık durumunu (`USER`, `PID`, `%CPU`, `%MEM`, `STAT` — `R`: Çalışıyor, `S`: Uyuyor, `Z`: Zombi — `START`, `COMMAND`) listeler.
* **`top`:** Süreçleri ve CPU/RAM kullanımını canlı olarak izler (çıkmak için `q`).

### Süreç Sonlandırma ve Sinyaller (`kill`, `pkill`, `killall`)

| Sinyal No | Sinyal Adı | Anlamı |
| :--- | :--- | :--- |
| `1` | `SIGHUP` | Yapılandırmayı yeniden yükle / yeniden başlat. |
| `2` | `SIGINT` | Kesme sinyali (`Ctrl + C`). |
| `9` | `SIGKILL` | Süreci zorla ve derhal sonlandır (`kill -9 <PID>`). |
| `15` | `SIGTERM` | Varsayılan sinyal; sürecin temiz şekilde kapanmasını ister (`kill <PID>`). |
| `18` | `SIGCONT` | Duraklatılmış süreci devam ettirir. |
| `19` | `SIGSTOP` | Süreci duraklatır (`Ctrl + Z`). |

```bash
kill 5432
kill -9 5432
pkill python
killall firefox
```

### Önceliklendirme (`nice`, `renice`) ve Servis Yönetimi (`systemctl`)

* **Süreç Önceliği:** `-20` (en yüksek öncelik) ile `19` (en düşük öncelik) arasında değer alır (varsayılan `0`):
  ```bash
  nice -n 10 tar -czf yedek.tar.gz /home
  renice -n -5 -p 5432
  ```
* **Servis Yönetimi (`systemd`):**
  ```bash
  systemctl status nginx
  sudo systemctl start nginx
  sudo systemctl stop nginx
  sudo systemctl enable nginx
  ```

---

## Bölüm 14: Ağ Yönetimi ve SSH

Linux sistemlerde ağ yapılandırması, port/soket kontrolü ve uzak yönetim için klasik (`ifconfig`, `netstat`, `route`) ve modern (`ip`, `ss`) araç setleri kullanılır.

### Temel Ağ Kavramları ve Arayüz Yönetimi (`ifconfig` & `ip`)

* **IP Adresi:** Cihazın ağ üzerindeki mantıksal adresi (örneğin `192.168.1.50`).
* **MAC Adresi:** Ağ arayüz kartının fiziksel donanım adresi (örneğin `08:00:27:4e:66:a1`).
* **Ağ Arayüzü (NIC):** `eth0` (kablolu), `wlan0` (kablosuz), `lo` (yerel geri döngü — `127.0.0.1`).
* **Gateway (Ağ Geçidi):** Yerel ağ dışına çıkış sağlayan yönlendirici adresi.

```bash
# Arayüzleri ve IP bilgilerini listeleme
ifconfig -a
ip addr

# Arayüzü kapatma ve açma
sudo ifconfig eth0 down && sudo ifconfig eth0 up
sudo ip link set eth0 down && sudo ip link set eth0 up

# Geçici IP adresi atama
sudo ifconfig eth0 172.20.1.110 netmask 255.255.255.0
sudo ip addr add 172.20.1.110/24 dev eth0

# Promiscuous mod ve MAC adresi değiştirme
sudo ip link set eth0 promisc on
sudo ifconfig eth0 hw ether AA:BB:CC:DD:EE:FF
```

### Port, Bağlantı ve Yönlendirme Kontrolü (`ss`, `netstat`, `ip route`)

```bash
# Dinlenen TCP/UDP portlarını ve süreçleri listeleme (-t: TCP, -u: UDP, -l: Listen, -p: Process, -n: Numeric)
sudo ss -tulpn
sudo netstat -tulpn

# Yönlendirme (Routing) tablosunu görüntüleme
ip route
route -n
```

### Bağlantı Testi, DNS ve Dosya Transferi

* **Bağlantı ve Port Testi:**
  ```bash
  ping -c 3 google.com
  nc -zv 192.168.1.50 22
  tracepath google.com
  ```
* **DNS Sorgulama ve Yapılandırma (`/etc/resolv.conf`):**
  ```bash
  dig google.com +short
  nslookup google.com
  ```
  Sistem DNS sunucuları `/etc/resolv.conf` dosyasında tanımlanır:
  ```text
  nameserver 1.1.1.1
  nameserver 1.0.0.1
  ```
* **Dosya Transferi ve HTTP İstekleri:**
  ```bash
  wget https://example.com/dosya.zip
  curl -I https://google.com
  scp rapor.pdf user@192.168.1.50:/home/user/Belgeler
  ```

### SSH (Secure Shell) ile Uzaktan Yönetim

```bash
# Kurulum ve servis yönetimi (Debian/Ubuntu)
sudo apt-get update && sudo apt-get install openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh

# Uzak sunucuya bağlanma
ssh root@192.168.1.100

# Anahtar çifti oluşturma ve sunucuya kopyalama (parolasız giriş)
ssh-keygen
ssh-copy-id root@192.168.1.100
```

SSH sunucu yapılandırması `/etc/ssh/sshd_config` dosyasından düzenlenir (örneğin `Port 2222`); değişiklik sonrası servis `sudo systemctl restart ssh` ile yeniden başlatılır.

---

## Linux Temelleri — Sınav ve Lab Uygulama Rehberi

> **Lab Bağlantı Bilgileri:**
> * **Kullanıcı Adı:** `captain`
> * **Parola:** `shadow`
> * **Port:** `22`
> * **Bağlantı Komutu:** `ssh captain@<HEDEF_IP>`

### Teorik Sorular (1 – 7)

| # | Soru | Cevap |
| :---: | :--- | :--- |
| **1** | İşletim sistemi için kritik öneme sahip olan ve yazılım ile donanım arasında aracılık eden katman hangisidir? | **Çekirdek (Kernel)** |
| **2** | Sistem yapılandırma dosyalarının saklandığı dizin yolu nedir? | **`/etc`** |
| **3** | Linux işletim sisteminde kayıtlı kullanıcıların saklandığı dosyanın yolu nedir? | **`/etc/passwd`** |
| **4** | `sudo apt ... apache2` komutunda `...`, Apache paketini kaldırmak için hangi kelimeyle doldurulmalıdır? | **`remove`** (yapılandırma dosyalarıyla birlikte kaldırmak için `purge`) |
| **5** | Arka planda çalışmakta olan bir süreci tekrar ön plana getirmek için kullanılması gereken komut nedir? | **`fg`** |
| **6** | Linux işletim sisteminde ağ arayüzlerini listelemek ve IP adres bilgilerine ulaşmak için hangi komut kullanılabilir? | **`ip`** (`ip addr` / `ip a` veya **`ifconfig`**) |
| **7** | Linux işletim sisteminde DNS ayarlarını yapmak için hangi dosya güncellenmelidir? | **`/etc/resolv.conf`** |

### Uygulamalı Lab Soruları İçin Kullanılacak Komutlar (8 – 15)

| # | Soru | Çözüm Komutu |
| :---: | :--- | :--- |
| **8** | `/home/captain/files` dizininde bulunan dosyanın içerisinde yer alan bilgi nedir? | `ls -la /home/captain/files && cat /home/captain/files/*` |
| **9** | `/home/captain/moment.txt` dosyasının içeriğinin kelime sayısı kaçtır? | `wc -w /home/captain/moment.txt` |
| **10** | `/home/captain/emailpass.txt` dosyasının son satırında bulunan `e-posta:parola` bilgisi nedir? | `tail -n 1 /home/captain/emailpass.txt` |
| **11** | `/home/captain/emailpass.txt` dosyasında bulunan `whoami@securemail.hv` e-posta adresine ait parola nedir? | `grep "whoami@securemail.hv" /home/captain/emailpass.txt` |
| **12** | `hello` komutunun çalışma yolu nedir? | `which hello` |
| **13** | `database.conf` dosyasının bulunduğu konum nedir? | `find / -name "database.conf" 2>/dev/null` |
| **14** | `/home/captain/favorite_movie.txt` dosyasının içerisinde yer alan bilgi nedir? | `cat /home/captain/favorite_movie.txt` |
| **15** | `specter` kullanıcısının UID değeri nedir? | `id -u specter` (veya `grep "^specter:" /etc/passwd`) |