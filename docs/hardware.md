# Donanım

Donanım upstream [H-0996-Hardware](https://github.com/ggldnl/H-0996-Hardware) malzeme listesiyle aynıdır; upstream'in özel PCB'si kullanılmaz. Farklar tablolarda "Upstream'den farkı" sütununda belirtilmiştir.

## Elektronik

| Bileşen | Adet | Görev | Upstream'den farkı |
| --- | --- | --- | --- |
| Raspberry Pi 5 | 1 | Ana bilgisayar: controller istemcisi, Faz 2'de kamera, YOLO, karar | — |
| Pimoroni Servo 2040 | 1 | RP2040 tabanlı 18 kanallı servo kartı. Upstream firmware ile durum makinesi, yürüyüş, IK, PWM, akım/voltaj ölçümü ve watchdog | — |
| MG996R 180° | 18 | Eklem servosu (Coxa / Femur / Tibia) | — |
| 2S LiPo (7,4 V), XT60 | 1 | Batarya | — |
| Hobbywing UBEC 10A V2-Car (HW30603003) | 1 | Servo hattı, **6,0 V**. Giriş 2–6S, 10 A sürekli / 15 A tepe, çıkış 6,0 / 7,4 / 8,4 V seçilebilir, açma/kapama anahtarı | Upstream: iki kanallı 8 A UBEC |
| Hobbywing UBEC 5A V2-Air (HW30607000) | 1 | Raspberry Pi 5 + Servo 2040 lojik, **5,0 V**. Giriş 2–8S, 5 A sürekli / 15 A tepe, çıkış 5,0 / 6,0 / 7,4 V seçilebilir | Upstream: iki kanallı 8 A UBEC |

## Kablolama (PCB'siz kurulum)

| Parça | Not |
| --- | --- |
| XT60 erkek soket | 1 adet: iki UBEC'in giriş kabloları bu sokete birlikte lehimlenir |
| 2,54 mm tek sıra erkek pin başlığı | Servo 2040 alt kenarı (5V, −, 3V3, SDA, SCL) |
| 14 AWG ve 18–20 AWG silikon kablo, makaron | Güç hatları |
| Servo uzatma kabloları | Arka bacaklar Servo 2040'a yetişmez |
| Qw/ST (STEMMA QT) → dişi jumper kablo, dişi-dişi jumper kablolar | Pi ↔ Servo 2040 UART ve 5 V |
| USB-C veri kablosu | Yalnızca firmware yüklemek için |
| LiPo şarj cihazı (balanslı), 2S voltaj alarmı | Batarya bakımı |
| Multimetre | UBEC çıkışlarını bağlamadan önce ölçmek için |

## Mekanik

| Bileşen | Adet | Not |
| --- | --- | --- |
| 3B baskı parçalar | base 1, top_stiffeners 1, bottom_stiffeners 1, femur 6, tibia 6, bracket_A 18, bracket_B 18, servo_mod 18, battery_mount 1 (değiştirilmiş), electronics_mount 1, ayak 6 (yeni) | Toplam 77 parça. PCB'siz kurulum için `electronics_mount` gerekir. Değiştirilen ve eklenen parçalar: [hardware/CAD/modified/](../hardware/CAD/modified/README.md) |
| F686ZZ rulman | 18 | Servo karşı tarafında eksen desteği. Basılı `servo_mod` kapaklarının içine oturur |
| Plastik kelepçe | birkaç adet | UBEC'leri `battery_mount` pencerelerine tutturmak için |
| Çift taraflı bant | 6 parça | Ayakların altında, kaymayı önlemek için |
| Elektrik bandı | — | 18 servonun hepsinde servo kartı ile rulman arasında yalıtım (aşağıya bakın) |
| M3 vida | ~92 | |
| M3 heat-set insert | ~92 | Baskı delikleri Ø4,5 mm olduğu için OD 5 mm, L 4 mm kullanılır |
| M2 vida + M2 heat-set insert | birkaç adet | Servo 2040'ı `electronics_mount`'a sabitlemek için (montaj delikleri 2,7 mm) |

### Rulman yataklaması

Upstream'deki gibi her servonun orijinal alt kapağı yerine basılı `servo_mod` parçası takıldı; F686ZZ rulman bu kapağın içine oturur. 18 servonun hepsinde `servo_mod` kullanılır.

- Önce orijinal alt kapaklara Ø13 mm delik açma yöntemi denendi (bkz. [decisions.md](decisions.md), 2026-12-21); son montajda bunun yerine `servo_mod` kullanıldı (2026-12-25).
- Rulman ile servo kartı arasında kısa devre olmaması için 18 servonun hepsinde kartın üzerine elektrik bandı yapıştırıldı. İhtiyaç, ilk alınan 3 MG996R'nin iç yapısının sonradan alınan 15 servodan farklı çıkmasıyla fark edildi. Upstream de rulman ile kart arasına kapton bant koyar.

## Tek bacak testi

| Bileşen | Adet |
| --- | --- |
| Raspberry Pi 5 (kendi adaptörüyle) | 1 |
| Servo 2040 | 1 |
| MG996R + F686ZZ | 3 |
| Laboratuvar güç kaynağı, 6,0 V, ≥3 A | 1 |

## TBD (Henüz Kesinleşmemiş)

| Bileşen | Durum |
| --- | --- |
| Kamera modeli | TBD (Faz 2A). Aday: Raspberry Pi Camera Module 3 |
| Mesafe sensörü | VL53L1X ToF modülü (I2C, ~4 m menzil), kameranın yanında; Pi'nin I2C hattına bağlanır ([wiring.md](wiring.md#mesafe-sensörü-vl53l1x-faz-2)). Alternatif: çok bölgeli VL53L5CX (8×8) |
| IMU modeli | TBD — Servo 2040'ın Qw/ST soketi UART için kullanıldığından IMU Pi'nin I2C hattına bağlanır |
| Akım ölçümü | Servo 2040'ın kart üstü toplam akım ölçümü kullanılacak. Faz 2C kontrollü temas için yetmezse harici sensör (INA226 / INA260) eklenecek; deneylerden sonra belirlenecek |
| Batarya kapasitesi | İlk yürüyüş akımı ölçüldükten sonra değerlendirilecek |

Bu parçalar deneylerden sonra belirlenecek ve [decisions.md](decisions.md) dosyasına kaydedilecektir.
