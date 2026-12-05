# STM32 DAC-ADC Nyquist Deneyi

## Temel kavram: Aliasing

Aliasing, ölçülmek istenen sinyal frekansının örnekleme frekansının yarısından az olmaması durumunda ortaya çıkan ve ölçülmek istenen sinyalin olduğundan farklı bir frekansta görünmesi durumuna verilen isimdir.

## Aşama 1: LED yakıp söndürme

Kod bloğuna yazdığım:

```c
HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin);
HAL_Delay(900);
```

Bu kodlar ile yeşil LED'in yanma süresini kontrol ettim. Ayrıca `HAL_Delay(900);` satırını yorum satırı olarak alınca LED'in parlaklığının azaldığını gözlemledim.

LED frekansı formülü (d: gecikme değeri, ms cinsinden):

```
f = 500 / d
```

## Aşama 2: ADC ile ölçüm ve UART ile gönderme

Bilgisayarlar karakterleri ASCII kodları ile saklar. Örnek olarak A karakteri 65 sayısına denk gelir. Bu sebeple bu duruma uygun kütüphaneleri dahil ettim:

```c
#include <stdio.h>
#include <string.h>
```

`sprintf` komutu ile `adc_deger` değişkenindeki sayıyı yazıya çevirdim. Ayrıca `\r` ile imlecin satır başına dönmesini, `\n` ile bir alt satıra geçmesini sağladım.

Baud hızlarının eşit olmaması sebebiyle veriyi okuyamadım, ancak baud hızlarının eşitlenmesi sonrasında veriyi okuyabildim. Kullandığım STM32 kartının baud hızı 115200 iken kullandığım okuma programı 9600'e ayarlıydı.

### Ölçüm sonuçları

| Durum | Tahmin | Okunan | Volt karşılığı |
|---|---|---|---|
| Boşta | 0 | 45–53 | ≈ 0,04 V |
| GND | 0 | 1–5 | ≈ 0,004 V |
| 3V3 | 4095 | 4091–4093 | ≈ 3,297 V |

Hesaplama formülü:

```
V = okunan değer × 3,3 / 4095
```

Bir sayı yaklaşık olarak 0,8 mV'a denk geliyor.

Boştaki pinden değer okumamın sebeplerinden bazıları olarak çipin içindeki küçük kaçak akımları ve çevredeki elektriksel gürültüyü söyleyebilirim.

## Karşılaştığım sorunlar

- Program kurulmuş olmasına rağmen ek dosyaların olmaması: Proje dosyamda Core ve Drivers dosyalarını bulamadığımı fark ettim. Firmware Package Name and Version kısmından AI yardımı ile gerekli versiyonu indirdim.
- Satırları yanlış işaret çiftinin arasına yazdım, kod üretilince silindi.

## Aşama 3: MATLAB ile canlı grafik

Kartın UART ile gönderdiği sayıları MATLAB'de COM5 portundan okuyup grafiğe çizdim.

Kullandığım fonksiyonlar:

- `serialport("COM5", 115200)`: portu açar
- `configureTerminator(port, "CR/LF")`: her mesajın `\r\n` ile bittiğini söyler
- `readline(port)`: bir satır okur (sonuç yazıdır)
- `str2double(...)`: yazıyı sayıya çevirir
- `animatedline`, `addpoints`, `drawnow`: canlı grafik
- `flush(port)`: tampondaki eski veriyi siler
- `clear port`: portu kapatır

Gözlemler:

- Boştaki pinde değerler çoğunlukla 45–55 arasında oynuyor.
- Kablonun boştaki ucuna parmağımla dokununca değerler yükseldi.
- Kart bilgisayarın şarj kablosuna yakınken uç değerler arttı, uzaklaştırınca azaldı.
- MATLAB grafiğin eksenini verilere göre otomatik yakınlaştırıyor. 0–4095 ölçeğinde bakınca bu gürültü çok küçük kalıyor.

Karşılaştığım sorunlar:

- Betik hata verip durunca port açık kaldı, bir sonraki çalıştırmada "port kullanımda" hatası aldım. Çözüm: betiğin başına ve sonuna `clear port`.
- `clear serialport` yazdım, işe yaramadı. `clear` değişkenin adını istiyor, benim değişkenimin adı `port`.
- `readline` ve `str2double` sonuçlarını bir değişkene atamayı unuttum.
- `addpoints`'e yatay eksen olarak yazı (`data`) verdim. Yatay eksen ölçüm numarası (`c`), dikey eksen sayıya çevrilmiş değer (`yazi`) olmalı.
- `animatedline`'ı döngünün içinde oluşturdum, her turda yeni bir çizgi oluştu. Döngüden önce bir kez oluşturulmalı.
- `degerler(yazi)` yazdım, bu diziye bakıyor ama yazmıyor. Doğrusu: `degerler(c) = yazi;`
- `flush(port) tic` komutlarını aynı satıra yazdım. Her komut ayrı satırda olmalı.

## Aşama 4: Örnekleme hızını artırmak

Formüller:

```
frekans = 1 / periyot
örnekleme frekansı = ölçüm sayısı / geçen süre
```

`HAL_Delay(900)` ile örnekleme frekansı yaklaşık 1,11 Hz idi. Bu hızla aliasing olmadan en fazla yaklaşık 0,56 Hz'lik sinyaller görülebilir.

### Beklemeyi kaldırınca: UART sınırı

- 115200 baud / karakter başına 10 bit = saniyede 11520 karakter
- 4 karakterlik mesaj (`"48\r\n"`): saniyede en fazla 2880 mesaj
- 6 karakterlik mesaj (`"4092\r\n"`): saniyede en fazla 1920 mesaj

Ölçülen: yaklaşık 1985 Hz (bu ölçüm tampon yüzünden olduğundan yüksek çıkmış olabilir).

Sorun: Bu hızı ben seçmedim. Kodun süresine ve sayının kaç basamaklı olduğuna göre değişiyor. Örnekler eşit aralıklarla alınmıyor.

### Zamanlayıcı (TIM6) ile sabit örnekleme

- Timer saati (APB1 Timer clocks): 84 MHz

```
f = 84.000.000 / ((PSC + 1) × (ARR + 1))
PSC = 83, ARR = 999  →  1000 Hz
```

- Zamanlayıcı her 1 ms'de bir kesme (interrupt) oluşturuyor.
- Kesme fonksiyonu (`HAL_TIM_PeriodElapsedCallback`) sadece bir bayrak kaldırıyor. Kesme fonksiyonu kısa tutulmalı.
- Ana döngü bayrağı görünce bayrağı indiriyor, ölçüp gönderiyor.
- Kesmeyle paylaşılan değişken `volatile` olmalı.

### Sonuçlar

| Ayar | Hesaplanan | Ölçülen |
|---|---|---|
| PSC 83, ARR 65535 (hatalı ayar) | 15,26 Hz | çok yavaş, LED gözle görülür yanıp sönüyor |
| PSC 83, ARR 999, `flush` yok | 1000 Hz | 1342 Hz |
| PSC 83, ARR 999, `flush` var | 1000 Hz | 1041 Hz |
| PSC 83, ARR 999, LED satırı yok | 1000 Hz | 1025 Hz |
| PSC 83, ARR 1999 | 500 Hz | 510 Hz |

Bütün ölçümler hesaplanandan biraz yüksek çıktı, hep aynı yönde. Bu, ölçme yönteminden gelen sistematik bir hata olabilir (muhtemelen tampondaki veri).

Karşılaştığım sorunlar:

- Kodu sadece Build ettim, karta yüklemedim. Build derler, Run derleyip karta yükler.
- Counter Period varsayılan değer olan 65535'te kaldı, örnekleme 15 Hz'de kaldı. Değer `main.c`'de değil `.ioc`'de değiştirilmeli.
- `if(0)` yazdım, bu hiç çalışmaz. Doğrusu: `if (ornek_zamani == 1)`. `==` karşılaştırma, `=` atama.
- Bayrağı `if`'in içinde tekrar 0'a indirmek gerekiyor, yoksa döngü zamanlayıcıyı beklemez.
- `HAL_TIM_Base_Start_IT(&htim6);` satırı `USER CODE BEGIN 2` alanına yazılmalı (ayarlardan sonra, döngüden önce).
- 1000 Hz'den hızlı ölçüm sonucu imkânsızdı. Sebep MATLAB'in tampondaki eski veriyi bir anda okumasıydı. `tic`'ten önce `flush(port);` ekleyince düzeldi.
