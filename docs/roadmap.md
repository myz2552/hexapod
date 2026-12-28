# Yol Haritası

```text
Faz 1A  Elektronik devreye alma ve tek bacak
  ↓
Faz 1B  Tam platform ve ayakta durma
  ↓
Faz 1C  Yürüyüş ve tripod / wave karşılaştırması
  ↓
Faz 2A  Kamera + YOLO (COCO) + mesafe sensörü
  ↓
Faz 2B  Boyut, hacim ve ağırlık tahmini
  ↓
Faz 2C  İtilebilirlik kararı: PUSH / AVOID
  ↓
Faz 2D  Belirsiz durumda fiziksel doğrulama
  ↓
Faz 2E  Deneysel karşılaştırma
```

Faz 1'de firmware, yürüyüş ve IK upstream'den hazır gelir (bkz. [architecture.md](architecture.md)). Faz 1'in işi doğru kurulum, kalibrasyon, ölçüm ve karşılaştırmadır.

**Faz 1 (1A–1C) 28 Aralık 2026’da tamamlandı.** Sıradaki: Faz 2A. Güncel durum: [progress.md](progress.md).

## Faz 1A – Elektronik Devreye Alma ve Tek Bacak

Donanım: Raspberry Pi 5, Servo 2040, 3 × MG996R, 3 × F686ZZ, 6 V laboratuvar güç kaynağı. Adımlar: [setup.md](setup.md), bağlantılar: [wiring.md](wiring.md).

- Servo 2040'ın "Separate USB and Ext. Power" izini kes.
- Firmware'i derle ve Servo 2040'a yükle.
- Pi'de UART'ı aç, Pi ↔ Servo 2040 UART kablolamasını yap.
- `python -m software.bringup telemetry` ile bağlantıyı doğrula.
- 18 servoyu bacaklara takmadan `controller/calibrate.py` ile kalibre et; `controller/hexapod/config/config.yml` dosyasını commit et.
- front_right bacağını monte et (kanal 0–2), F686ZZ yataklamasını test et.
- Bacağın hareket yönlerini ve trim değerlerini laboratuvar güç kaynağıyla kontrol et.

Geçiş ölçütü: Kart telemetri veriyor, 18 servonun darbe kalibrasyonu `controller/hexapod/config/config.yml` içinde kayıtlı, test bacağı doğru yönlerde hareket ediyor.

## Faz 1B – Tam Platform ve Ayakta Durma

- 6 bacağı ve 18 servoyu monte et; kanal atamasını [wiring.md](wiring.md#servo-kanal-ataması) tablosuna göre yap.
- `battery_mount` yuvalarını Hobbywing UBEC'lere göre uyarla (`hardware/CAD/modified/`).
- Güç sistemini kur: 2S LiPo, XT60 soket, UBEC S (6,0 V), UBEC P (5,0 V).
- Robot destek üzerindeyken ayağa kalkmayı dene, `hardware.direction` ve `hardware.trim` değerlerini düzelt.
- Yerde ayağa kalk, en yüksek akımı ve voltaj düşümünü kaydet (`software.bringup stand --log`).
- Kamera yuvasını ve ön itme tamponunu tasarla.

Geçiş ölçütü: Robot bataryayla ayağa kalkıp kararlı şekilde ayakta durabiliyor ve oturabiliyor; akım ve voltaj kaydı var.

## Faz 1C – Yürüyüş ve Karşılaştırma

- Tripod ve wave yürüyüşünü düz zeminde dene.
- İleri yürüme, dönüş ve durma.
- Aynı mesafe için hız, yanal sapma, ortalama/tepe akım ve enerji tüketimi ölçümü (`software.bringup walk --log`).
- Tripod ve wave karşılaştırma raporu (`experiments/walking/`).
- Ripple yürüyüşü firmware'de hazırdır; ek karşılaştırma olarak eklenebilir.

Geçiş ölçütü: Robot iki yürüyüş tipiyle tekrarlanabilir şekilde yürüyor, dönüyor ve duruyor; karşılaştırma verisi kayıtlı.

## Faz 2A – Kamera + YOLO + Mesafe Sensörü

Yöntem: [perception.md](perception.md).

- Kamerayı ve VL53L1X mesafe sensörünü kamera yuvasına yan yana, aynı yöne bakacak şekilde yerleştir. Sensör bağlantısı: [wiring.md](wiring.md#mesafe-sensörü-vl53l1x-faz-2).
- Pi'de I2C'yi aç, sensörü `i2cdetect -y 1` ile doğrula (adres `0x29`).
- Kamerayı satranç tahtası desenle kalibre et (OpenCV): odak uzaklığı ve bozulma katsayıları.
- Hazır COCO ağırlıklı YOLOv8n'i Pi 5'te çalıştır (NCNN/ONNX, 320–416 px). Şu aşamada özel veri seti eğitilmez.
- YOLO'nun Pi 5 üzerinde yürüyüşle birlikte çalışırken hızını ölç. Yürüyüş Servo 2040'ta çalıştığı için YOLO yükü yürüyüşün zamanlamasını etkilemez; yalnızca heartbeat'lerin 500 ms içinde gitmesi gerekir.

Geçiş ölçütü: Robot önündeki nesnenin COCO sınıfını ve uzaklığını aynı anda veriyor.

## Faz 2B – Boyut, Hacim ve Ağırlık Tahmini

- Sınırlayıcı kutu + uzaklık → genişlik ve yükseklik (pinhole modeli).
- Sınıfa göre şekil varsayımı (silindir, prizma, küre) → hacim.
- Sınıf başına boş ve dolu etkin yoğunluk tablosu → kütle aralığı `[m_min, m_max]`.
- Test nesneleriyle doğrulama: nesneleri tart, ölçülen boyut ve kütleyi tahminle karşılaştır.

Geçiş ölçütü: Test nesnelerinde boyut hatası ve gerçek kütlenin tahmini aralığa düşme oranı ölçülmüş.

## Faz 2C – İtilebilirlik Kararı: PUSH / AVOID

Kütle aralığından gereken itme kuvveti (`μ_nesne · m · g`) hesaplanır ve robotun itme kapasitesiyle (`μ_ayak · m_robot · g · k`) karşılaştırılır; kural [perception.md](perception.md#5-i̇tilebilirlik-kararı) içinde. Ayak–zemin ve nesne–zemin sürtünme katsayıları ölçülür.


Robot şu davranışları gerçekleştirmelidir:

| Durum | Davranış | Controller komutu |
| --- | --- | --- |
| Engel yok | FORWARD | `set_velocity(vx, 0, 0)` |
| İtilebilir | PUSH (ön gövde/tamponla iterek ilerleme) | düşük `vx` |
| İtilemez | AVOID (etrafından dolaşma) | dönüş ve yanal hız |
| Güvenli hareket mümkün değil | STOP/BACK | `stop()` veya negatif `vx` |

## Faz 2D – Belirsiz Durumda Fiziksel Doğrulama

```text
Düşük hızlı gövde teması
  ↓
Servo 2040 akımı + IMU + odometri
  ↓
PUSH / AVOID
```

Servo 2040 akım ölçümünün yeterliliği (gerekirse harici INA226 / INA260), IMU modeli ve PUSH/AVOID eşikleri deneylerden sonra belirlenecektir.

## Faz 2E – Deneysel Karşılaştırma

Şunlar raporlanacaktır:

- Detection accuracy
- Boyut ve kütle tahmin hatası (tahmini aralık ↔ tartılan kütle)
- Decision accuracy
- Push success
- Avoidance success
- Traversal time
- False push decision
