# Faz 2 – Algı ve İtilebilirlik Kararı

Faz 2'de robot önündeki nesneyi tanır, boyutunu ve ağırlığını tahmin eder ve nesneyi itip itmeyeceğine karar verir. Bu belge yöntemi tanımlar. Plan: [roadmap.md](roadmap.md), karar kaydı: [decisions.md](decisions.md) (2026-12-26).

## İşlem hattı

```text
Kamera görüntüsü ─► YOLO (COCO, hazır model) ─► nesne sınıfı + sınırlayıcı kutu + güven
                                                        │
VL53L1X mesafe sensörü ─► nesneye uzaklık (mm) ─────────┤
                                                        ▼
                                           Boyut tahmini (genişlik, yükseklik)
                                                        ▼
                                  Hacim tahmini (sınıfa göre şekil varsayımı)
                                                        ▼
                     Yoğunluk + doluluk (boş / dolu) ─► kütle aralığı [m_min, m_max]
                                                        ▼
                         Gereken itme kuvveti ↔ robotun itme kapasitesi
                                                        ▼
                                PUSH / AVOID / BELİRSİZ (fiziksel doğrulama)
```

Her adım Raspberry Pi 5'te çalışır. Hareket komutları controller istemcisi üzerinden Servo 2040'a gider; yürüyüş ve IK kartta kalır.

## 1. Nesne tespiti

- Model: YOLOv8n, hazır **COCO** ağırlıkları (80 sınıf). Şu aşamada özel veri seti eğitilmez; COCO yetersiz kalırsa sonra eğitilir.
- Pi 5'te hız için model NCNN veya ONNX biçimine çevrilir ve giriş boyutu 320–416 piksel tutulur.
- Çıktı: sınıf adı, sınırlayıcı kutu (piksel) ve algılama güveni. Algılama güveni itilebilirlik olarak kullanılmaz.
- Yalnızca robotun önünde ve zeminde duran nesneler değerlendirilir. COCO'da olmayan sabit yapılar (duvar, kapı) için mesafe sensörü ve sınıf olmaması birlikte "itilemez / bilinmeyen" kabul edilir.

## 2. Uzaklık ve boyut

Kamera tek başına uzaklığı ölçemez; görüntüdeki büyüklük hem boyuta hem uzaklığa bağlıdır. Uzaklık VL53L1X ToF sensöründen alınır.

- Sensör kameranın hemen yanına, aynı yöne bakacak şekilde sabitlenir. Ölçüm alanı dar bir konidir (~27°), bu yüzden robot nesneyi görüntünün ortasına alacak şekilde döndükten sonra ölçüm yapılır.
- Kamera bir kez satranç tahtası desenle kalibre edilir (OpenCV); odak uzaklığı `f` (piksel) ve lens bozulma katsayıları bulunur.
- Pinhole modeliyle:

```text
gerçek genişlik  ≈ kutu genişliği (piksel)  × uzaklık / f
gerçek yükseklik ≈ kutu yüksekliği (piksel) × uzaklık / f
```

- Derinlik (nesnenin kameraya doğru boyu) tek görüntüden ölçülemez. Sınıfa göre varsayılır: örneğin şişe ve top için derinlik = genişlik, kutu için genişliğin belirli bir oranı.
- Yedek yöntem: nesne zemindeyse ve kameranın yüksekliği ve eğimi biliniyorsa, kutunun alt kenarının görüntüdeki yerinden uzaklık geometrik olarak da hesaplanabilir. Bu, sensör ölçümünü doğrulamak için kullanılır.

## 3. Hacim

Her sınıfa basit bir geometrik şekil atanır:

| Şekil | Örnek COCO sınıfları | Hacim |
| --- | --- | --- |
| Silindir | `bottle`, `cup`, `vase` | π · (g/2)² · y |
| Dikdörtgen prizma | `book`, `laptop`, `suitcase`, `box` benzeri nesneler | g · y · d |
| Küre | `sports ball`, `orange`, `apple` | (π/6) · g³ |

g: genişlik, y: yükseklik, d: derinlik. Sınıf–şekil eşlemesi bir tabloda tutulur ve deneylerle genişletilir.

## 4. Yoğunluk, doluluk ve kütle

```text
kütle ≈ hacim × etkin yoğunluk
etkin yoğunluk = malzeme yoğunluğu × doluluk oranı
```

- Görüntü nesnenin içini göstermez: boş bir kutu ile dolu bir kutu aynı görünür. Bu yüzden her sınıf için tek bir değer yerine **boş** ve **dolu** durumları için iki etkin yoğunluk tutulur ve sonuç bir kütle **aralığı** olarak verilir: `[m_min, m_max]`.
- Örnek: plastik şişe boşken birkaç on gram, su doluyken hacmi kadar gram (1 g/cm³) gelir.
- Bir nesnenin boş mu dolu mu olduğuna dair görsel ipucu varsa (örneğin şeffaf şişede sıvı seviyesi) aralık daraltılır; yoksa aralık geniş bırakılır ve karar buna göre temkinli verilir.
- Sınıf → (şekil, boş yoğunluk, dolu yoğunluk) tablosu `software/vision/` altında yapılandırma dosyası olarak tutulacaktır. Değerler literatürden ve gerçek nesneleri tartarak belirlenir.

## 5. İtilebilirlik kararı

Nesneyi kaydırmak için gereken kuvvet ile robotun uygulayabileceği kuvvet karşılaştırılır:

```text
gereken kuvvet      F_nesne ≈ μ_nesne · m · g
robotun kapasitesi  F_robot ≈ μ_ayak · m_robot · g · k
```

- `μ_nesne`: nesne–zemin sürtünme katsayısı (zemin ve nesne malzemesine göre tablo).
- `μ_ayak`: ayak kapağı–zemin sürtünme katsayısı; ölçülerek belirlenir.
- `k`: güvenlik katsayısı (< 1); yürürken yalnızca yerdeki bacakların çekiş sağlaması ve servo torku sınırı için.
- Örnek: robot yaklaşık 2 kg ve `μ_ayak` ≈ 0,5 ise `F_robot` yaklaşık 10 N'dir; tipik zeminde 1–2 kg'a kadar nesneler itilebilir.
- Uzun ve dar nesnelerde devrilme de kontrol edilir: tampon nesnenin ağırlık merkezinin üstüne denk geliyorsa nesne kaymak yerine devrilebilir.

Karar kuralı:

| Koşul | Karar |
| --- | --- |
| `F_nesne(m_max) < F_robot` | **PUSH** |
| `F_nesne(m_min) > F_robot` | **AVOID** |
| Aralık sınırı kapsıyor, sınıf bilinmiyor veya algılama güveni düşük | **BELİRSİZ** → fiziksel doğrulama |

## 6. Fiziksel doğrulama

Belirsiz durumda robot ön tamponla nesneye düşük hızla temas eder ve itmeyi dener. Servo 2040'ın ölçtüğü toplam servo akımı ve robotun ilerleyip ilerlemediği (odometri, gerekirse IMU) izlenir. Akım yükseldiği halde robot ilerlemiyorsa nesne itilemez kabul edilir ve AVOID uygulanır. Ayrıntı: [roadmap.md](roadmap.md#faz-2d--belirsiz-durumda-fiziksel-doğrulama).

## Kaydedilecek veriler

Her deneme için: görüntü, YOLO çıktısı, ölçülen uzaklık, tahmini boyut, hacim, kütle aralığı, karar, fiziksel doğrulama verileri ve gerçek sonuç (nesne tartılarak gerçek kütle). Tahmin hatası (tahmini – gerçek kütle) ve karar doğruluğu Faz 2'nin ana sonuçlarıdır.
