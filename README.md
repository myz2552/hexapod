# TouchSight Hexapod

TouchSight Hexapod, Raspberry Pi 5 ile kontrol edilen, 3B baskılı, 18 serbestlik dereceli (18-DOF) bir hexapod robot projesidir. Proje iki mekatronik mühendisliği öğrencisi tarafından geliştirilmektedir.

Robotun 6 bacağı vardır. Her bacakta 3 adet MG996R 180° positional servo bulunur: Coxa, Femur ve Tibia. Mekanik, elektronik ve hareket kontrolü açık kaynaklı [H-0996](https://github.com/ggldnl/H-0996) hexapod projesiyle aynıdır: 18 servo bir Pimoroni Servo 2040 kartından sürülür; kart upstream firmware ile durum makinesini, yürüyüşü (tripod, wave, ripple) ve inverse kinematics'i (IK) çalıştırır. Raspberry Pi 5 karta UART üzerinden yüksek seviyeli komutlar gönderir; Faz 2'de kamera, YOLO ve karar yazılımını çalıştırır.

Proje iki ana fazdan oluşacaktır.

## Faz 1 – Platform ve Yürüyüş

```text
Raspberry Pi 5  ──UART──►  Servo 2040 (H-0996-Firmware)  ──►  18 × MG996R
controller + config         durum makinesi, yürüyüş, IK
```

- Servo 2040'a firmware yükleme ve Pi ↔ kart bağlantısı
- 18 servonun darbe kalibrasyonu, yön ve trim ayarı
- Ayakta durma
- İleri yürüme, dönme, durma
- Tripod ve wave yürüyüşlerinin karşılaştırılması (hız, sapma, akım, enerji)

## Faz 2 – Kamera, YOLO ve Engel Kararı

Robot yürürken kameradan aldığı görüntü hazır COCO ağırlıklı YOLO ile analiz edilecek; kameranın yanındaki mesafe sensörü (VL53L1X) nesneye uzaklığı ölçecektir. Bu ikisinden nesnenin boyutu, hacmi ve tahmini ağırlığı hesaplanıp itilebilirlik kararı verilecektir (ayrıntı: [docs/perception.md](docs/perception.md)).

Temel akış:

```text
Kamera ──► YOLO (COCO) ──► nesne sınıfı + kutu
VL53L1X ──► uzaklık
  ↓
Boyut → hacim (sınıfa göre şekil)
  ↓
Kütle aralığı (sınıf başına boş / dolu yoğunluk)
  ↓
Gereken itme kuvveti ↔ robotun itme kapasitesi
  ↓
PUSH / AVOID / BELİRSİZ
```

- Robot nesneyi itilebilir olarak değerlendirirse ön gövdesi/tamponuyla nesneyi iterek yoluna devam edecektir (PUSH).
- Robot nesneyi itilemez olarak değerlendirirse nesnenin etrafından dolaşacaktır (AVOID).
- Görsel tahmin belirsizse robot düşük hızlı kontrollü gövde teması uygulayacak ve servo güç hattı akımı + IMU + robotun ilerleme bilgisi kullanılarak karar doğrulanacaktır.
- Güvenli hareket mümkün değilse robot duracak veya geri çekilecektir (STOP/BACK).

Robot kolu kullanılmayacaktır. Faz 2'de standart bir tek bacakla itme testi yoktur.

PUSH/AVOID eşikleri, akım ve IMU ölçüm düzeni deneylerden sonra belirlenecektir.

## Güç

Robot 2S LiPo ile çalışır. İki UBEC'in giriş kabloları tek bir XT60 erkek sokete birlikte lehimlenmiştir ve bataryaya bu soketle bağlanır: Hobbywing 10A V2-Car (6,0 V) Servo 2040 üzerinden servoları, Hobbywing 5A V2-Air (5,0 V) Raspberry Pi 5'i besler; Servo 2040'ın lojik beslemesi Pi'den gelir. Servolar Raspberry Pi üzerinden beslenmez; GND referansı ortaktır. Tek bacak testlerinde servo hattı için laboratuvar güç kaynağı kullanılır. Ayrıntılar: [bağlantılar](docs/wiring.md).

## Hızlı Başlangıç

```bash
git clone https://github.com/myz2552/hexapod.git
cd hexapod
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python -m software.bringup telemetry        # servoları enerjilemeden bağlantı testi
python controller/calibrate.py
python -m software.bringup stand            # ayağa kalk, bekle, otur
python -m software.bringup walk --gait tripod --vx 60 --log runs/tripod.csv
```

Raspberry Pi ayarları, firmware derleme/yükleme ve kalibrasyon: [kurulum](docs/setup.md).

## Repo Yapısı

- [Proje tanımı](docs/project-brief.md): kapsam ve başarı ölçütleri
- [Sistem mimarisi](docs/architecture.md): modüller ve davranış akışı
- [Yol haritası](docs/roadmap.md): Faz 1A–2E geliştirme planı
- [Faz 2 algı](docs/perception.md): kamera + mesafe sensörüyle boyut, ağırlık ve itilebilirlik tahmini
- [Donanım](docs/hardware.md): kesinleşmiş ve TBD donanım listesi
- [İlerleme durumu](docs/progress.md): tamamlananlar ve sıradakiler
- [Kurulum](docs/setup.md): Pi ayarları, firmware, kalibrasyon, ilk ayağa kalkma
- [Bağlantılar](docs/wiring.md): UART, güç zinciri, kanal ataması, ilk açılış sırası
- [CAD referansı](docs/cad-reference.md): mekanik parçalar, değiştirilen parçalar ve lisans notları
- [Teknik kararlar](docs/decisions.md): karar geçmişi

```text
firmware/      Servo 2040 firmware'i (C++, upstream H-0996-Firmware'den, GPL-3.0)
controller/    Pi istemcisi + robot config'i (Python, upstream H-0996-Controller'dan, GPL-3.0)
hardware/      STL/STEP parçalar, URDF, montaj rehberi (upstream H-0996-Hardware'den, CERN-OHL-W)
docs/          Proje belgeleri
experiments/   Deney kayıtları
software/      Pi tarafı kendi yazılımımız: bringup, Faz 2'de vision ve decision
```

`firmware/`, `controller/` ve `hardware/` klasörleri [ggldnl/H-0996](https://github.com/ggldnl/H-0996) projesinden alınmıştır. Kod satırları aynıdır; yorumlar ve README'ler Türkçeye çevrilmiştir. Her klasörün README'sinde kaynak commit ve lisans yazar. Robota özel ayarlar (ölçüler, kanal ataması, kalibrasyon, güvenlik sınırları) `controller/hexapod/config/config.yml` içindedir.

## Durum

**Faz 1 tamamlandı (28 Aralık 2026).** Robot monte edildi, 18 servo kalibre edildi; robot ayağa kalkıyor, tripod ve wave yürüyüşleriyle yürüyor ve oturuyor. Faz 1'in final raporu (Türkçe ve Almanca) ve sunumu [docs/teslimler/](docs/teslimler/) altında. Sırada Faz 2: kamera, YOLO, mesafe sensörü ve itilebilirlik kararı ([docs/perception.md](docs/perception.md)). Açık konular ve ayrıntılar: [ilerleme durumu](docs/progress.md).
