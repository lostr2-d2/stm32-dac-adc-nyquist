# STM32 DAC-ADC Nyquist Deneyi
Aliasing ölçülmek istenen sinyal frekansının örnekleme frekansının yarısından az olmaması durumunda ortaya çıkan ve ölçülmek istenen sinyalin olduğundan farklı bir frekansta görünmesi durumuna verilen isimdir.

Karşılaştığım sorunlar:
Program kurulmuş olmasına rağmen ek dosyaların olmaması. Proje dosyamda core, drivers dosyalarımı bulamadımı fark ettim. Firmware package name and version kısmından ai yardımı ile gerekli versiyonu indirdim.
Satırları yanlış işaret çiftinin arasına yazdım, kod üretilince silindi.

Kod bloğuna yazdığım:
HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin);
HAL_Delay(900);
Kodları ile yeşil led in yanma süresini kontrol ettim ayrıca HAL_Delay(900); kodunu yorum satırı olarak alınca ledin parlaklığının azaldığını gözlemledim.
f(led freknası) = 500/d(gecikme değeri ms cinsinden) 