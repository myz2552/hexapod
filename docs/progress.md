# İlerleme Durumu

Son güncelleme: 21 Aralık 2026. Yapılacakların ayrıntısı: [roadmap.md](roadmap.md), adımlar: [setup.md](setup.md), bağlantılar: [wiring.md](wiring.md).

## Tamamlananlar

### Mekanik
- Tüm parçaların baskısı tamamlandı (`hardware/CAD/stl/parts/`, PCB'siz kurulum için `electronics_mount` dahil).
- M3 heat-set insert'ler takıldı. Baskıdaki insert delikleri Ø4,5 mm çıktığı için OD 5 mm, L 4 mm insert kullanıldı.
- Rulman yataklaması: `servo_mod` basmak yerine MG996R'lerin orijinal alt kapaklarına F686ZZ için Ø13 mm delik açıldı (bkz. [decisions.md](decisions.md), 2026-12-21).
- Bracket'ler servolara takıldı. Bracket_A–bracket_B bağlantısında M3 × 8 vida kullanıldı.
- `battery_mount`, Hobbywing UBEC'lere göre ekip tarafından düzenleniyor (Fusion). Düzenlenen dosya `hardware/CAD/modified/` altına eklenecek.

### Elektronik
- Servo 2040, iki Hobbywing UBEC (10A V2-Car, 5A V2-Air) ve 2S LiPo temin edildi.
- Servo 2040 firmware'i `firmware/` klasöründen derlendi ve karta yüklendi (aşağıdaki "Firmware derlemesi").
- Servo 2040'ın arkasındaki "Separate USB and Ext. Power" izi kesildi; 5V pini ile EXT + arasında süreklilik olmadığı ölçüldü.

### Bilgisayar
- VS Code, Remote - SSH eklentisi ve GitHub bağlantısı kuruldu.

## Sıradakiler

1. SD karta Raspberry Pi OS (64-bit) yazmak, Pi'yi açıp VS Code Remote - SSH ile bağlanmak ([setup.md](setup.md#0-raspberry-pi-osun-kurulumu)).
2. Pi'de UART ayarları, repo ve Python paketleri ([setup.md](setup.md#2-raspberry-pi-5-ayarları)).
3. Servo 2040'ın alt kenarına pin başlığı (5V, −, 3V3, SDA, SCL) lehimlemek.
4. UBEC'lerin girişlerine XT60 erkek soket lehimlemek; iki UBEC'i XT60 Y-kablosuyla bataryaya bağlamak ([wiring.md](wiring.md#tam-robot-bataryayla)).
5. UBEC çıkışlarını ayarlayıp ölçmek: UBEC S 6,0 V, UBEC P 5,0 V.
6. Pi ↔ Servo 2040 bağlantısı ve `python -m software.bringup telemetry` testi.
7. 18 servonun kalibrasyonu (bracket'ler takılıyken, [setup.md](setup.md#6-servo-kalibrasyonu)).
8. Tam montaj, ilk ayağa kalkma (robot destek üzerinde), yön/trim düzeltmesi.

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
