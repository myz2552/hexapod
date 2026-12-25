# Projeye Göre Değiştirilen ve Eklenen Parçalar

Bu klasördeki parçalar [ggldnl/H-0996-Hardware](https://github.com/ggldnl/H-0996-Hardware) tasarımına göre değiştirilmiş ya da projeye eklenmiştir. Mekanik tasarımın lisansı **CERN-OHL-W-2.0**'dır ([../../LICENSE.md](../../LICENSE.md)); değiştirilen parçalar aynı lisansla paylaşılır.

| Dosya | Türetildiği parça | Adet | Değişiklik |
| --- | --- | --- | --- |
| `battery_mount_delikli.stl` | `CAD/stl/parts/battery_mount.stl` | 1 | Taban plakasına iki adet 35 × 15 mm pencere açıldı |
| `ayak.stl` | Yeni parça | 6 | Tibia ucuna geçen ayak kapağı |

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
