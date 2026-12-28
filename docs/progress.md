# İlerleme Durumu

Son güncelleme: 28 Aralık 2026. **Faz 1 tamamlandı.** Yapılacakların ayrıntısı: [roadmap.md](roadmap.md), adımlar: [setup.md](setup.md), bağlantılar: [wiring.md](wiring.md).

Faz 1 teslimleri ([teslimler/](teslimler/)):
- [Faz1_Final_Raporu_TR.docx](teslimler/Faz1_Final_Raporu_TR.docx): proje final raporu (Türkçe)
- [Faz1_Abschlussbericht_DE.docx](teslimler/Faz1_Abschlussbericht_DE.docx): aynı raporun Almancası
- [Faz1_Abschlusspraesentation_DE.pptx](teslimler/Faz1_Abschlusspraesentation_DE.pptx): final sunumu (Almanca, konuşma metni konuşmacı notlarında)

## Tamamlananlar

### Mekanik
- Tüm parçaların baskısı tamamlandı: upstream parçalar, 18 `servo_mod`, Hobbywing UBEC'lere göre değiştirilen `battery_mount`, 6 ayak kapağı ve 18 plastik burç (toplam 95 parça; değiştirilen ve eklenen parçalar: [hardware/CAD/modified/](../hardware/CAD/modified/README.md)). Taban, femur, tibia ve ayaklar PETG, bracket'ler PLA; Ultimaker 2 Extended+ ve Bambu Lab A1 ile basıldı.
- M3 heat-set insert'ler takıldı. Baskıdaki insert delikleri Ø4,5 mm çıktığı için OD 5 mm, L 4 mm insert kullanıldı.
- Eklem yataklaması: Önce F686ZZ metal rulmanlar kullanıldı. Servo kartına yapıştırılan elektrik bandına rağmen rulman karta temas edip kısa devre yaptı; yerine elektriği iletmeyen plastik burç tasarlanıp basıldı (`servo_burc.stl`, bkz. [decisions.md](decisions.md), 2026-12-28).
- Bracket'ler takıldı. Bracket_A–bracket_B bağlantısında M3 × 8 vida kullanıldı.
- Üç bacakta (sağ ön, sağ orta, sol orta) ters takılan femur parçaları doğru yönde yeniden takıldı.
- UBEC'ler `battery_mount` pencerelerinden geçirilen plastik kelepçelerle tutturuldu.
- Ayak kapakları tibia uçlarına takıldı; altlarına kaydırmaz çift taraflı bant yapıştırıldı.
- Robotun bataryayla toplam kütlesi 1938 g; ayakta karşılıklı ayak uçları arası yaklaşık 400 mm.

### Elektronik
- Servo 2040, iki Hobbywing UBEC (10A V2-Car, 5A V2-Air) ve 2S LiPo temin edildi.
- Servo 2040 firmware'i `firmware/` klasöründen derlendi ve karta yüklendi (aşağıdaki "Firmware derlemesi").
- Servo 2040'ın arkasındaki "Separate USB and Ext. Power" izi kesildi; 5V pini ile EXT + arasında süreklilik olmadığı ölçüldü.
- Servo 2040'a pin başlığı lehimlendi, iki UBEC'in giriş kabloları tek bir XT60 erkek sokete birlikte lehimlendi.
- UBEC yüksüz çıkışları ölçüldü: servo UBEC 5,90 V, lojik UBEC 5,23 V.
- Tüm elektrik bağlantıları tamamlandı.

### Raspberry Pi ve yazılım
- Raspberry Pi OS (64-bit) microSD kartta çalışıyor (önce USB bellekteydi, `rpi-clone` ile karta kopyalandı). SSH ve VS Code Remote - SSH ile bağlantı çalışıyor.
- Pi ↔ Servo 2040 UART bağlantısı ve `software.bringup telemetry` testi çalışıyor.
- 18 servo kalibre edildi. ±90°'ye ulaşamayan servolar için `calibrate.py --angle 45` seçeneği eklendi.
- Robot ayağa kalkıyor, tripod ve wave yürüyüşleriyle yürüyor ve oturuyor.

## Açık konular

- **Sağ ön tibia servosu (soket 3):** Rulman kısa devresinde konum geri beslemesi bozuldu. Yeni servo sipariş edildi; değişene kadar fişi çıkarılı. Takıldıktan sonra yalnızca o servo kalibre edilecek: `python controller/calibrate.py --channels 2`.
- **Kalibrasyon değerleri** şu an yalnızca Pi'deki `controller/hexapod/config/config.yml` dosyasında; repoya gönderilmedi.
- **Yürüyüş ölçümleri:** Raporun 5.4 bölümündeki tablo, yapılandırmadan tahmin edilen beklenen değerleri içeriyor. 1 m parkurda, 60 mm/s komut hızında her yürüyüş 5 kez koşturulup ölçülen değerler eklenecek (`experiments/walking/`).
- Ayak kapaklarının tibia boyuna etkisinin ölçülmesi ve gerekirse `kinematics.legs.tibia` değerinin güncellenmesi.

## Sıradakiler: Faz 2

Yöntem: [perception.md](perception.md). İlk adım Faz 2A:
1. Kamera (aday: Raspberry Pi Camera Module 3) ve VL53L1X mesafe sensörünün temini.
2. Kamera ve sensör yuvasının tasarlanıp basılması.
3. Pi'de I2C'nin açılması, sensörün bağlanması ([wiring.md](wiring.md#mesafe-sensörü-vl53l1x-faz-2)) ve kameranın satranç tahtasıyla kalibrasyonu.
4. COCO ağırlıklı YOLOv8n'in Pi 5'te çalıştırılması ve hız ölçümü.

## Firmware derlemesi

Karta yüklenen `hexapod_firmware.uf2` (21 Aralık 2026):

| | |
| --- | --- |
| Kaynak | Bu repo, `firmware/` (upstream H-0996-Firmware `163eb03`) |
| Pico SDK | `079c6f3` |
| pimoroni-pico | `536ba40` |
| Hedef | RP2040, `PICO_BOARD=pico` (varsayılan) |
| SHA-256 | `c48a8e1f4ac4e4f153d681f22d1bc82bb0733e07ea1c747d92f6fff70d80eb20` |

`.uf2` dosyası repoya eklenmez (`.gitignore`); yeniden üretmek için [setup.md](setup.md#4-firmwarei-derleme-ve-yükleme).
