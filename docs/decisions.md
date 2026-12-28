# Teknik Karar Kayıtları

Bu dosya, proje ilerledikçe alınan önemli teknik kararları kısa biçimde kaydetmek için kullanılır.

## Karar Formatı

Her karar için şu yapı kullanılacaktır:

```text
## YYYY-AA-GG: Karar başlığı

Durum: Önerildi | Kabul edildi | Değiştirildi | İptal edildi

Bağlam:
Kararın neden gerektiği.

Karar:
Seçilen yaklaşım.

Sonuç:
Bu kararın etkileri, artıları ve riskleri.
```

## 2026-10-05: İlk odak yürüyebilen kameralı hexapod platformu olacak

Durum: Kabul edildi

Bağlam:
Projenin uzun vadeli fikri kamerayla çevresini algılayan ve gerektiğinde fiziksel temasla kararını doğrulayan bir hexapod robottur. Ancak bu özelliklerin sağlıklı geliştirilebilmesi için önce mekanik olarak yürüyebilen, elektronik olarak kararlı ve kamera taşıyabilen bir platform gereklidir.

Karar:
İlk sürümün ana hedefi, 3B yazıcıyla üretilmiş, Raspberry Pi ile kontrol edilen, kameradan görüntü alabilen ve temel yürüme / dönme hareketlerini yapabilen bir hexapod robot oluşturmaktır. YOLO, itilebilirlik tahmini, servo akımı ve ivmeölçerle doğrulama gibi özellikler ikinci aşama hedefleri olarak ele alınacaktır.

Sonuç:
Proje daha uygulanabilir bir sırayla ilerler. Önce mekanik, güç, servo kontrolü ve yürüyüş problemleri çözülür. Gelişmiş algı ve karar özellikleri, kararlı bir platform üzerinde daha sonra test edilir.

## 2026-10-11: İki aşamalı geliştirme ve tek bacakla itme testi

Durum: Değiştirildi

> Bu karar 2026-10-20 tarihli "Faz 2 engel davranışı" kararıyla değiştirilmiştir. İki fazlı geliştirme yaklaşımı korunmuş; tek bacakla standart itme testi kaldırılmıştır. Kayıt karar geçmişi olarak korunur.

Bağlam:
Güncel tasarımda mekanik platform ve yürüyüş ilk aşamada, kamera ve fiziksel testle engel yönetimi ikinci aşamada tamamlanacaktır. Önceki akış testi yalnızca belirsizlikte tanımlıyor; test bacağı ve gövdeyle itme ayrımını belirtmiyordu.

Karar:
İlk aşama mekanik tasarım, motor açıları, servo kalibrasyonu, ayakta durma ve yürüyüş testlerini kapsar. İkinci aşama kamera ve YOLO, tek bacakla kontrollü itme testi, görsel ve fiziksel verilerin birleştirilmesi ve hareket kararını kapsar. Güvenle değerlendirilebilen nesnelerde test standart adımdır. İtilebilir nesne gövdeyle itilerek ilerlenir; itilemez nesnenin etrafından dolaşılır.

Sonuç:
İlk platform odağı korunur; kamera çalışmaları ikinci aşamaya alınır. Yalnızca belirsizlikte test yaklaşımı değiştirilmiştir. Destek duruşu ve bacak testi ile gövdeyle itme başarısının ilişkisi doğrulanacaktır. Bu kayıt güncel yaklaşımı belirler; önceki kayıt karar geçmişi olarak korunur.

## 2026-10-20: Servo kontrol mimarisi

Durum: Değiştirildi

> Bu karar 2026-11-23 tarihli "Servo 2040 ve batarya güç sistemi" kararıyla değiştirilmiştir. Raspberry Pi 5'in ana bilgisayar olması ve servoların ayrı 6 V hattan beslenmesi korunmuştur; PCA9685 yerine Servo 2040 kullanılır. Kayıt karar geçmişi olarak korunur.

Bağlam:
Servo kontrolü için ana bilgisayar ve PWM üretim yöntemi kesinleştirilmeliydi. ESP32 ve Servo2040 gibi ara denetleyiciler değerlendirilmişti.

Karar:
Raspberry Pi 5 ana bilgisayar olacaktır. PCA9685, I2C üzerinden servo PWM kontrolü için kullanılacaktır.

- Tek bacak: 1 PCA9685 + 3 MG996R (CH0 Coxa, CH1 Femur, CH2 Tibia)
- Tam robot: 2 PCA9685 + 18 MG996R

ESP32 ve Servo2040 ilk sürümde kullanılmayacaktır. Servolar Raspberry Pi üzerinden beslenmeyecek; ayrı 6 V yüksek akım hattından beslenecek ve GND referansı Raspberry Pi 5 ile ortak olacaktır. İlk tek bacak testlerinde laboratuvar güç kaynağı kullanılacaktır.

Sonuç:
Tek bir yazılım platformu (Raspberry Pi 5) üzerinde IK, gait, YOLO ve karar birlikte geliştirilir. Ara denetleyici firmware'i gerekmez. Servo güç sistemi, batarya ve final güç dönüştürücü ayrıca belirlenecektir (TBD).

## 2026-10-20: Mekanik referans platform

Durum: Kabul edildi

Bağlam:
Bacak ve gövde mekaniğini sıfırdan tasarlamak yerine MG996R ile çalışan, açık kaynaklı bir hexapod tasarımı başlangıç noktası olarak seçilmek istendi.

Karar:
Mekanik başlangıç noktası olarak https://github.com/ggldnl/Hexapod-Hardware kullanılacaktır.

MG996R montaj geometrisi, F686ZZ rulmanlı yataklama, M3 vida ve M3 heat-set insert yaklaşımı korunacaktır.

Raspberry Pi 5, PCA9685, kamera, güç sistemi ve ön tampon projeye göre yeniden tasarlanacaktır.

Sonuç:
Faz 1A'da tek bacak hızlıca üretilebilir. Upstream CAD dosyaları lisans/izin teyit edilene kadar bu repoya kopyalanmaz; yalnızca kaynak ve kullanılan parçalar belgelenir (bkz. docs/cad-reference.md).

> 2026-11-24 güncellemesi: Lisans (CERN-OHL-W-2.0) incelendi; CAD dosyaları kaynak ve lisans korunarak `hardware/` klasörüne kopyalandı.

## 2026-10-20: Faz 2 engel davranışı

Durum: Kabul edildi

Bağlam:
2026-10-11 kararındaki tek bacakla standart itme testi, destek duruşunun korunması ve bacak ölçümünün gövdeyle itme başarısını öngörmesi açısından riskliydi.

Karar:
Tek bacakla standart nesne yoklama kaldırılmıştır.

YOLO sonucu yeterince güvenliyse robot doğrudan PUSH veya AVOID davranışı uygulayacaktır.

Görsel karar belirsizse ön tampon ile kontrollü gövde teması yapılacak ve servo güç hattı akımı + IMU + ilerleme bilgisi kullanılarak karar doğrulanacaktır. Güvenli hareket mümkün değilse robot STOP/BACK uygular.

Sonuç:
Tek bacak prototipi yalnızca Faz 1 mekanik ve IK doğrulaması için kullanılır. Fiziksel ölçüm, itme işini yapacak olan gövde/ön tampon ile yapılır. Güven eşikleri ve PUSH/AVOID eşikleri deneylerden sonra belirlenecektir.

## 2026-10-26: Kalibrasyon şeması v2, eklem konvansiyonu ve yazılım katmanları

Durum: İptal edildi

> 2026-11-24 tarihli "Upstream H-0996 elektronik ve yazılım mimarisi" kararıyla geçersiz kalmıştır. Kalibrasyon ve kinematik artık `firmware/` ve `controller/hexapod/config/config.yml` ile yapılır. İlgili kod (`software/kinematics`, `software/hardware`, `software/servo_test`, `software/single_leg`) repodan kaldırılmıştır; `ef46a24` commit'inde incelenebilir.

Bağlam:
v1 kalibrasyon şeması (`neutral_deg`, `min_deg`, `max_deg`, `direction`) servo komut açısını gerçek eklem açısına çevirmeye yetmiyordu: "nötr" anlamsal olarak tanımsızdı, yönün neye göre olduğu belirtilmemişti ve 750..2250 µs eşlemesinin MG996R'nin gerçek açısına oturmaması (ölçek) hesaba katılmıyordu. Şema ayrıca tek kart ve sabit CH0..CH2 varsayıyordu; tam robotta 2 × PCA9685 kullanılacaktır.

Karar:
- Eklem açı konvansiyonu ve kinematik sıfır pozu tanımlandı (coxa montaj yönünde, femur yatay, tibia ayak ucu tibia ekseninin altında; bkz. `software/kinematics/README.md`).
- Kalibrasyon şeması v2: her eklem için kart adresi, kanal, sıfır pozu komutu, bilinen bir referans açıdaki komut ve güvenli min/max komut saklanır. Yön ve ölçek iki pozdan türetilir; ayrı alan olarak tutulmaz.
- Bacak ölçüleri (coxa 68.0 mm, femur 76.7 mm, tibia ≈100 mm) upstream URDF'ten hesaplanıp `config/robot_geometry.yaml` dosyasına kaynağıyla yazıldı; tibia montajdan sonra ölçülecektir.
- Yazılım katmanlara ayrıldı: kinematik yalnızca eklem açısı üretir; `software/hardware` kalibrasyon, hız sınırlı hareket ve çoklu PCA9685 çıkışını yönetir.

Sonuç:
Faz 1A'da IK ve XYZ testi kalibrasyon tamamlanır tamamlanmaz yapılabilir. Sürücü değişikliği (ör. Servo2040) veya simülasyon yalnızca çıkış katmanını etkiler. v1 formatındaki yerel kalibrasyon dosyaları geçersizdir; eklemler yeniden kalibre edilmelidir. Konvansiyon ekipçe onaylanınca durum "Kabul edildi" yapılmalıdır.

## 2026-11-23: Servo 2040 ve batarya güç sistemi

Durum: Değiştirildi

> 2026-11-24 tarihli "Upstream H-0996 elektronik ve yazılım mimarisi" kararıyla değiştirilmiştir. Servo 2040 ve 2S LiPo korunmuştur. USB bağlantısı, kendi MicroPython firmware'imiz, Pi üzerinde IK/gait ve "aynı modelden iki 10 A UBEC" planı yerine upstream'in UART bağlantısı, C++ firmware'i ve iki farklı Hobbywing UBEC kullanılır. Kayıt karar geçmişi olarak korunur.

Bağlam:
Tam robot için planlanan 2 × PCA9685, ayrı voltaj düşürücüler ve güç dağıtımı hem gövdede fazla yer kaplıyordu hem de kablolaması karmaşıktı. Batarya ve final güç dönüştürücü de henüz belirlenmemişti (TBD). 2026-10-26 kararında yazılımın çıkış katmanı, sürücü değişikliği yalnızca bu katmanı etkileyecek şekilde ayrılmıştı.

Karar:
- Servo PWM kontrolü için 2 × PCA9685 yerine tek bir Pimoroni Servo 2040 kullanılır. Kart 18 servo çıkışına, servo güç hattında akım/voltaj ölçümüne, 6 analog sensör girişine ve Qw/ST konnektörüne sahiptir.
- Raspberry Pi 5 ana bilgisayar olarak kalır; Servo 2040'a USB ile bağlanır. USB hem seri haberleşmeyi hem kartın lojik beslemesini sağlar. PWM zamanlaması RP2040'ta üretilir.
- Güç: 2S LiPo → 25 A sigorta → anahtar → XT60 Y-ayırıcı → aynı modelden iki UBEC (10 A sürekli / 20 A tepe, 2S–6S giriş). UBEC #1 6,0 V'ta servoları (Servo 2040 klemensi), UBEC #2 5,0 V'ta Raspberry Pi 5'i (USB-C güç kablosu) besler.
- 6 V servo hattı nedeniyle Servo 2040'ın "Separate USB and Ext. Power" izi kesilir.
- Kanal ataması ve bağlantılar [wiring.md](wiring.md) dosyasındadır.
- ESP32 kullanılmaz.

Sonuç:
- Elektronik tek kart + iki UBEC'e iner; I2C kablolaması ve kart adresleri ortadan kalkar.
- Servo 2040 klemensleri sürekli 10 A için tasarlanmıştır; yürüyüş akımı bunu aşarsa servo gücü ikinci bir 6 V UBEC ile bölünecektir. Akım ilk testlerde ölçülmelidir.
- Servo 2040 için MicroPython firmware'i (seri komut protokolü) ve Raspberry Pi tarafında yeni bir çıkış sürücüsü yazılmalıdır. `software/servo_test` araçları ve kalibrasyon şemasındaki `board` alanı (PCA9685 I2C adresi) bu geçişte güncellenecektir. Bu iş tamamlanana kadar mevcut PCA9685 kodu referans olarak korunur.
- PCA9685 osilatör farkı nedeniyle alınmış kalibrasyonlar Servo 2040'a taşınmaz; eklemler yeniden kalibre edilmelidir.
- Kart üstü akım ölçümü Faz 2C'deki servo güç hattı akımı ihtiyacını karşılayabilir; yeterliliği deneyle belirlenecektir.
- Batarya kapasitesi yürüyüş akımı ölçüldükten sonra kesinleşecektir.

## 2026-11-24: Upstream H-0996 elektronik ve yazılım mimarisi

Durum: Kabul edildi

Bağlam:
Mekanik tasarım zaten upstream H-0996 projesinden alınmıştı. 2026-11-23 kararıyla Servo 2040'a geçilmişti, ancak kart için kendi firmware'imizi ve Pi tarafında kendi IK/yürüyüş kodumuzu yazmamız gerekiyordu. Upstream'in aynı mekanik ve aynı kart için çalışan, test edilmiş firmware'i (durum makinesi, tripod/wave/ripple yürüyüşü, IK, akım/voltaj koruması, watchdog) ve Pi tarafı istemcisi vardır. Ekibin önceliği robotu kısa sürede güvenle ayakta durdurup yürütmek ve proje katkısını Faz 2'ye (kamera, YOLO, itilebilirlik) ayırmaktır.

Karar:
- Elektronik ve hareket kontrolü upstream ile birebir aynıdır: Servo 2040 üzerinde [H-0996-Firmware](https://github.com/ggldnl/H-0996-Firmware), Raspberry Pi 5 üzerinde [H-0996-Controller](https://github.com/ggldnl/H-0996-Controller). Upstream depolar (mekanik için [H-0996-Hardware](https://github.com/ggldnl/H-0996-Hardware) de dahil) bu repoya `firmware/`, `controller/` ve `hardware/` klasörleri olarak kopyalanmıştır. Kod satırları aynıdır; kod içi yorumlar ve README'ler Türkçeye çevrilmiştir. Her klasörün README'sinde kaynak commit ve lisans yazar.
- Pi ↔ Servo 2040 bağlantısı UART'tır (921600 baud, Pi GPIO14/15 ↔ GP21/GP20). Servo 2040'ın lojik beslemesi Pi'nin 5 V pininden gelir.
- Upstream'in özel PCB'si kullanılmaz; `electronics_mount` ve elle kablolama kullanılır.
- Güç: 2S LiPo → 25 A sigorta (upstream'de yok, ekledik) → Hobbywing UBEC 10A V2-Car (6,0 V, servolar, Servo 2040 klemensi) ve Hobbywing UBEC 5A V2-Air (5,0 V, Raspberry Pi 5 GPIO 5 V). Upstream iki adet iki kanallı 8 A UBEC kullanır; 10A V2-Car 5 V veremediği için Pi hattına ayrı bir model seçilmiştir.
- Servo 2040'ın "Separate USB and Ext. Power" izi kesilir.
- Robota özel tüm ayarlar `controller/hexapod/config/config.yml` dosyasındadır. Kalibrasyon `controller/calibrate.py` ile yapılır ve sonucu bu dosyaya yazar.
- Pi tarafında devreye alma, ayakta durma ve yürüyüş kaydı için `software/bringup.py` yazıldı; upstream istemcisini kullanır.
- Önceki PCA9685 tabanlı Python kodu (kinematik, kalibrasyon v2, çıkış katmanı, bring-up araçları) kaldırıldı.

Sonuç:
- Faz 1'de firmware veya IK yazmak gerekmez; iş kurulum, kalibrasyon, ölçüm ve tripod/wave karşılaştırmasına iner.
- Yürüyüş Servo 2040'ta gerçek zamanlı çalıştığı için Faz 2'de YOLO'nun Pi'deki yükü yürüyüşü bozmaz.
- Yürüyüş algoritmasını değiştirmek C++ firmware'de değişiklik gerektirir. Böyle bir ihtiyaç doğarsa ayrı karar kaydı açılır ve değişiklik kodda yorumla işaretlenir.
- Kilitli upstream firmware sürümünde bazı host testleri başarısızdır; donanımda doğrulanana kadar bu not edilmiştir. CI controller testlerini ve config testlerini çalıştırır.
- Upstream firmware'in akım kesmesi 12 A'dir; Servo 2040 klemensleri 10 A sürekli için tasarlanmıştır. İlk ayağa kalkma ve yürüyüşte akım ölçülerek gerekirse `safety.current_max` düşürülür.
- Lisans: firmware ve controller GPL-3.0, mekanik tasarım CERN-OHL-W-2.0'dır. Lisans metinleri ilgili klasörlerde korunur; yorumların çevrilmesi gibi değişiklikler klasör README'lerinde belirtilmiştir.
- Upstream'deki yeni sürümler otomatik gelmez; elle incelenip aktarılır (bkz. [setup.md](setup.md#upstreamden-güncelleme-almak)).

## 2026-12-21: Rulman yataklaması için orijinal servo kapaklarına delik

Durum: Değiştirildi

> Bu karar 2026-12-25 tarihli "Rulman yataklamasında basılı servo_mod" kararıyla değiştirilmiştir. Kayıt karar geçmişi olarak korunur.

Bağlam:
Upstream, F686ZZ rulmanı servonun orijinal alt kapağı yerine basılan `servo_mod` parçasıyla tutar. Bu parça 18 adet basılmalı ve her servonun alt kapağı değiştirilmelidir.

Karar:
`servo_mod` basılmadı. MG996R'lerin orijinal alt kapaklarına F686ZZ için Ø13,0 mm delik açıldı (atölye desteğiyle). Delik konumu upstream `servo_mod.step` modelinden ölçüldü: genişlikte ortada, çıkış mili tarafındaki uçtan ~9,8 mm içeride (ayrıntı: [hardware.md](hardware.md#rulman-yataklaması)).

Sonuç:
- Baskı ve montaj süreci kısaldı.
- Rulmanın orijinal kapakta servo içine ne kadar girdiği ve servo kartına temas edip etmediği kontrol edilmelidir; upstream de rulmanla kart arasına kapton bant koyar.
- Deliğin çıkış mili ekseninde olmaması bracket'i yanlamasına zorlar; ilk testlerde eklemlerin sıkışmadan döndüğü kontrol edilir.

## 2026-12-21: İki UBEC'in bataryaya XT60 Y-kablosuyla bağlanması

Durum: Değiştirildi

> Bu karar 2026-12-25 tarihli "İki UBEC girişinin tek XT60 sokete lehimlenmesi" kararıyla değiştirilmiştir. Kayıt karar geçmişi olarak korunur.

Bağlam:
Bataryanın tek XT60 çıkışı vardır; iki UBEC'in girişleri paralel bağlanmalıdır. Upstream girişleri birbirine lehimler.

Karar:
Her UBEC girişine bir XT60 erkek soket lehimlenir ve ikisi bir XT60 paralel Y-kablosuyla (1 erkek → 2 dişi, 12 AWG) bataryaya bağlanır. Sigorta kullanılırsa batarya ile Y-kablosu arasına konur.

Sonuç:
- UBEC'ler lehim bozulmadan ayrı ayrı takılıp çıkarılabilir ve test edilebilir; kalibrasyonda yalnızca servo UBEC'i bağlanabilir.
- Lehimle birleştirmeye göre birkaç konnektör ve biraz daha yer gerekir.

## 2026-12-25: Rulman yataklamasında basılı servo_mod

Durum: Kabul edildi

Bağlam:
2026-12-21'de F686ZZ rulmanlar için orijinal MG996R alt kapaklarına delik açılmasına karar verilmişti. Son montajda upstream'in basılı `servo_mod` parçası tercih edildi. İlk alınan 3 servonun iç yapısının sonradan alınan 15 servodan farklı olduğu da montaj sırasında görüldü.

Karar:
18 servonun hepsinde basılı `servo_mod` kullanılır; F686ZZ bu kapağın içine oturur. Rulman ile servo kartı arasında kısa devre olmaması için 18 servonun hepsinde kartın üzerine elektrik bandı yapıştırılır. Bu ihtiyaç, iç yapısı farklı olan ilk 3 servoda fark edildi.

Sonuç:
- Rulman, upstream'deki gibi çıkış mili ekseninde konumlanır.
- Toplam baskı sayısı 18 parça artar.
- Bir servo değiştirildiğinde yeni servonun kartına da bant yapıştırılmalıdır.

## 2026-12-25: UBEC'lerin battery_mount'a kelepçeyle tutturulması

Durum: Kabul edildi

Bağlam:
Upstream `battery_mount`, iki kanallı 8 A UBEC'in köşe vida deliklerine göre tasarlanmıştır. Kullandığımız Hobbywing 10A V2-Car ve 5A V2-Air daha küçük olduğu için bu deliklerle tutturulamaz.

Karar:
`battery_mount` taban plakasına iki adet 35 × 15 mm pencere açıldı ve UBEC'ler bu pencerelerden geçirilen plastik kelepçelerle tutturulur. Dosya: [hardware/CAD/modified/battery_mount_delikli.stl](../hardware/CAD/modified/battery_mount_delikli.stl).

Sonuç:
- UBEC'ler kolayca takılıp çıkarılabilir; bağlantı sağlamdır.
- Parçanın geri kalanı upstream ile aynıdır.

## 2026-12-25: Tibia ucuna ayak kapağı

Durum: Kabul edildi

Bağlam:
Upstream tasarımda tibia ucu doğrudan zemine basar; bu, düz zeminde kaymaya yol açabilir.

Karar:
Her tibia ucuna basılı bir ayak kapağı takılır (6 adet, PETG) ve altına çift taraflı bant yapıştırılır. Dosya: [hardware/CAD/modified/ayak.stl](../hardware/CAD/modified/ayak.stl).

Sonuç:
- Zeminle temas yüzeyi büyür ve kayma azalır.
- Kapak tibia ucunu biraz uzatır; kinematikteki tibia uzunluğu (`kinematics.legs.tibia`) gerekirse ölçülerek güncellenir.
- Bant zamanla aşınır ve yenilenmesi gerekir.

## 2026-12-25: İki UBEC girişinin tek XT60 sokete lehimlenmesi

Durum: Kabul edildi

Bağlam:
2026-12-21'de iki UBEC'in bataryaya XT60 Y-kablosuyla bağlanması planlanmıştı. Kurulumda Y-kablosu kullanılmadı.

Karar:
İki UBEC'in giriş kabloları tek bir XT60 erkek sokete birlikte lehimlendi: kırmızı teller + ucuna, siyah teller − ucuna. Batarya bu sokete takılır.

Sonuç:
- Konnektör sayısı ve kablo boyu azalır; bağlantı upstream'deki gibi lehimlidir.
- UBEC'ler ayrı ayrı çıkarılamaz; kalibrasyonda iki UBEC birlikte enerjilenir. Servoların gücü UBEC S'nin anahtarıyla kesilir.

## 2026-12-26: Faz 2 algı yöntemi: kamera + mesafe sensörü ile ağırlık tahmini

Durum: Kabul edildi

Bağlam:
Faz 2'de robotun önündeki nesneyi itip itmeyeceğine karar vermesi gerekiyor. Önceki plan YOLO çıktısından doğrudan görsel itilebilirlik tahmini yapmak ve özel bir veri seti eğitmekti. Tek kamerayla nesnenin uzaklığı, dolayısıyla boyutu ölçülemiyor.

Karar:
- Nesne tespiti için hazır COCO ağırlıklı YOLOv8n kullanılır; şu aşamada özel veri seti eğitilmez.
- Kameranın yanına VL53L1X ToF mesafe sensörü eklenir (Pi I2C hattı).
- İtilebilirlik fiziksel bir tahminle belirlenir: uzaklık + sınırlayıcı kutu → boyut, sınıfa göre şekil → hacim, sınıf başına boş/dolu etkin yoğunluk → kütle aralığı, gereken itme kuvveti ↔ robotun itme kapasitesi → PUSH / AVOID / BELİRSİZ.
- Belirsiz durumda 2026-10-20 kararındaki kontrollü gövde temasıyla fiziksel doğrulama yapılır.

Sonuç:
- Kararın gerekçesi açıklanabilir ve her adım (boyut, kütle, karar) ayrı ölçülüp raporlanabilir.
- Görüntü nesnenin içini göstermediği için kütle tek değer değil, aralıktır; boş/dolu belirsizliği fiziksel doğrulamayla giderilir.
- COCO sınıfları test nesnelerini karşılamazsa özel veri setiyle eğitim yeniden değerlendirilir.
- Ayrıntı: [perception.md](perception.md).

## 2026-12-28: Metal rulman yerine plastik burç

Durum: Kabul edildi (2026-12-25 tarihli rulman yataklama kararının yerine geçer)

Bağlam:
`servo_mod` kapaklarındaki F686ZZ metal rulmanlar, servo kartına yapıştırılan elektrik bandına rağmen karta temas edip kısa devre yaptı. Bazı servolar sinyale tepki vermedi; sağ ön tibia servosunun konum geri beslemesi bozuldu.

Karar:
Rulmanlar çıkarıldı. Yerine aynı yuvaya oturan, elektriği iletmeyen, flanşlı bir plastik burç kullanılır (`hardware/CAD/modified/servo_burc.stl`): gövde Ø13 mm, iç delik Ø6,3 mm, flanş Ø17 × 1,2 mm, gövde boyu 2 mm.

Sonuç:
- Kısa devre riski ortadan kalktı.
- Plastik–plastik sürtünme torku yaklaşık 0,1 kg·cm, MG996R torkunun (~10 kg·cm) yaklaşık %1'i; eklem hareketini fark edilir ölçüde zorlaştırmaz.
- Daha düşük sürtünme istenirse aynı ölçüde (686) cam bilyeli POM plastik rulmana geçilebilir.

## 2026-12-28: Faz 1 tamamlandı

Durum: Kabul edildi

Robot ayağa kalkıyor, tripod ve wave yürüyüşleriyle yürüyor ve oturuyor. Final raporu (TR/DE) ve sunumu `docs/teslimler/` altında. Yürüyüş ölçümleri ve bozuk servonun değişimi Faz 2'ye paralel olarak tamamlanacak (bkz. [progress.md](progress.md#açık-konular)).

