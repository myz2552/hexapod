# İlerleme Durumu

Son güncelleme: 25 Aralık 2026. Yapılacakların ayrıntısı: [roadmap.md](roadmap.md), adımlar: [setup.md](setup.md), bağlantılar: [wiring.md](wiring.md).

## Tamamlananlar

### Mekanik
- Tüm parçaların baskısı tamamlandı: upstream parçalar, 18 `servo_mod`, Hobbywing UBEC'lere göre değiştirilen `battery_mount` ve 6 ayak kapağı (toplam 77 parça; değiştirilen ve eklenen parçalar: [hardware/CAD/modified/](../hardware/CAD/modified/README.md)).
- M3 heat-set insert'ler takıldı. Baskıdaki insert delikleri Ø4,5 mm çıktığı için OD 5 mm, L 4 mm insert kullanıldı.
- Rulman yataklaması: F686ZZ rulmanlar basılı `servo_mod` kapaklarına takıldı. Rulmanla kısa devre olmaması için 18 servonun hepsinde servo kartına elektrik bandı yapıştırıldı (bkz. [decisions.md](decisions.md), 2026-12-25).
- Bracket'ler takıldı. Bracket_A–bracket_B bağlantısında M3 × 8 vida kullanıldı.
- UBEC'ler `battery_mount` pencerelerinden geçirilen plastik kelepçelerle tutturuldu.
- Ayak kapakları tibia uçlarına takıldı; altlarına kaydırmaz çift taraflı bant yapıştırıldı.
- Tam mekanik montaj tamamlandı.

### Elektronik
- Servo 2040, iki Hobbywing UBEC (10A V2-Car, 5A V2-Air) ve 2S LiPo temin edildi.
- Servo 2040 firmware'i `firmware/` klasöründen derlendi ve karta yüklendi (aşağıdaki "Firmware derlemesi").
- Servo 2040'ın arkasındaki "Separate USB and Ext. Power" izi kesildi; 5V pini ile EXT + arasında süreklilik olmadığı ölçüldü.
- Servo 2040'a pin başlığı lehimlendi, iki UBEC'in giriş kabloları tek bir XT60 erkek sokete birlikte lehimlendi.
- UBEC çıkışları 6,0 V (servo) ve 5,0 V (Pi) olarak ayarlanıp ölçüldü.
- Tüm elektrik bağlantıları tamamlandı.

### Raspberry Pi ve yazılım
- Raspberry Pi OS (64-bit) kuruldu; SSH ve VS Code Remote - SSH ile bağlantı çalışıyor. Pi eduroam'a ve telefon hotspot'una bağlanmadı; ev modemi ağı kullanılıyor (bkz. [setup.md](setup.md)).
- Pi ↔ Servo 2040 UART bağlantısı ve `software.bringup telemetry` testi çalışıyor.
- 18 servo kalibre edildi; her servo ayrı ayrı kontrol edilebiliyor.
- Robot ayağa kalkabiliyor.

## Sıradakiler

1. Kalibrasyon değerlerinin (`controller/hexapod/config/config.yml`) ve gerekiyorsa `hardware.direction` / `hardware.trim` düzeltmelerinin commit edilmesi.
2. Ayağa kalkmadaki en yüksek akımın ve voltaj düşümünün kaydedilmesi (`software.bringup stand --log`).
3. Tripod ve wave yürüyüşü: ileri yürüme, dönme, durma ([setup.md](setup.md#8-yürüyüş)).
4. Aynı mesafe için hız, yanal sapma, ortalama/tepe akım ve enerji ölçümü; karşılaştırma `experiments/walking/` altında.
5. Ayak kapaklarının tibia boyuna etkisinin ölçülmesi ve gerekirse `kinematics.legs.tibia` değerinin güncellenmesi.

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
