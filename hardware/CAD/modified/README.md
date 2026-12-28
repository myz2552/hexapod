# Projeye Göre Değiştirilen ve Eklenen Parçalar

Bu klasördeki parçalar [ggldnl/H-0996-Hardware](https://github.com/ggldnl/H-0996-Hardware) tasarımına göre değiştirilmiş ya da projeye eklenmiştir. Mekanik tasarımın lisansı **CERN-OHL-W-2.0**'dır ([../../LICENSE.md](../../LICENSE.md)); değiştirilen parçalar aynı lisansla paylaşılır.

| Dosya | Türetildiği parça | Adet | Değişiklik |
| --- | --- | --- | --- |
| `battery_mount_delikli.stl` | `CAD/stl/parts/battery_mount.stl` | 1 | Taban plakasına iki adet 35 × 15 mm pencere açıldı |
| `ayak.stl` | Yeni parça | 6 | Tibia ucuna geçen ayak kapağı |
| `servo_burc.stl` | Yeni parça | 18 | `servo_mod` kapağındaki F686ZZ rulmanın yerine geçen plastik burç |

## battery_mount_delikli

Upstream `battery_mount`, iki kanallı 8 A UBEC'in köşe vida deliklerine göre tasarlanmıştır. Kullandığımız Hobbywing UBEC 10A V2-Car (45 × 20 × 16,2 mm) ve 5A V2-Air (50 × 17 × 10 mm) daha küçük olduğu için bu deliklerle tutturulamaz.

- Taban plakasına (2 mm) iki adet 35 × 15 mm dikdörtgen pencere açıldı. Pencerelerin merkezleri parçanın ortasından boyuna yönde ±32,5 mm uzaktadır.
- UBEC'ler bu pencerelerden geçirilen plastik kelepçelerle tutturulur. Bu yöntem kolay takılıp çıkarılır ve sağlam bir bağlantı verir.
- Duvarlar, dış ölçüler (81,3 × 132 × 12 mm) ve gövdeye bağlantı delikleri upstream parçayla aynıdır.

Upstream STEP dosyası değiştirilmeden `CAD/step/parts/battery_mount.step` içinde durur.

## ayak

Upstream tasarımda tibia ucu doğrudan zemine basar. Ayak kapağı tibia ucuna geçirilir ve ucu yuvarlatılmıştır.

- Dış ölçü 13,8 × 13,5 × 15 mm. İç yuvanın ağzı yaklaşık 10,5 × 10,3 mm'dir ve içe doğru daralır.
- Malzeme: PETG.
- Kaymaması için her ayağın altına çift taraflı bant yapıştırıldı.

## servo_burc

Metal F686ZZ rulman, servo kartına temas edip kısa devre yaptığı için yerine bu plastik burç kullanılır (bkz. [docs/decisions.md](../../../docs/decisions.md), 2026-12-28).

- Flanşlı halka: gövde Ø13 mm × 2 mm (kapaktaki rulman yuvasına oturur), flanş Ø17 × 1,2 mm (kapağın dış yüzüne yaslanır).
- İç delik Ø6,3 mm: eklem pimi (6 mm) içinde döner, her tarafta yaklaşık 0,15 mm boşluk.
- Gövde boyu kapak et kalınlığıyla sınırlıdır; burç servo kartına uzanmaz.
- Delik ağzında 0,3 mm, gövde ucunda 0,4 mm pah.
- Baskı: flanş tablaya gelecek şekilde, destek gerekmez; PETG, %100 doluluk önerilir.

