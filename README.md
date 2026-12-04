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
