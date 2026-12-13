# 1.3.0 · Minecraft 26.4 doğrulaması

| Bileşen | Sürüm |
| --- | --- |
| Minecraft Java | 26.4 |
| JDK | 25 |
| Fabric Loader | 0.20.1 |
| Fabric API | 0.169.3+26.4 |
| Gradle / Fabric Loom | 9.8.0 / 1.19.7 |

[GitHub Actions’ta tam derleme](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/actions/runs/49082006676) ve 578 otomatik kontrol başarılı. Güncellemenin kaynak kodu yerelde de JDK 25 ile Mojang’ın 26.4 istemcisine karşı derlendi ve aynı kontroller geçti.

- 19 tierin tüm ikili karşılaştırmaları, eşitlikler ve geçersiz değerler sınandı. ST6, LT6’dan sonra gelir. Kayıt olmaması ST6 sayılmaz.
- Yalnız UHC ST6 kaydı olan örnek profilin hem TAB biçiminde hem de normal isim etiketi yokken doğru simge ve tier ile gösterildiği kontrol edildi.
- Minecraft 26.4’te `PlayerTabOverlay.getNameForDisplay`, `EntityRenderer.extractNameTags`, `EntityRenderer.submitNameDisplay` ve `ClientLevel.players` metotları gerçek sınıf dosyalarında doğrulandı. Kit simgelerinin doku yolları da kontrol edildi.
- Sürüm gereksinimleri, ayarların taşınması, API yanıtları, TAB dışında kalan oyuncuların taranması ve ayrı satırın görünürlük kuralları kontrol edildi.

## Oyunda denemek için

1. 26.4 Fabric profilinde yalnızca yeni Tier Tagger JAR’ını ve gerekli bağımlılıkları kullan. `/utier debug` ile 1.3.0 yazdığını doğrula.
2. `/utier <oyuncu>` çıktısındaki en iyi tieri TAB ve isim etiketi ile karşılaştır.
3. UHC kaydı olan bir oyuncuda `/utier mode uhc` ile altın elma simgesini kontrol et. Ardından `/utier mode highest` ile geri dön.
4. Özel isim etiketi kullanan bir sunucuda TAB’da görünmeyen, yakındaki bir oyuncuda ayrı tier satırını kontrol et. Eğilme, duvar arkasına geçme, F1 ve `/utier fallback` ile bu satırın gizlendiğini doğrula.

Otomatik kontroller oyun penceresi açmaz. Minecraft 26.4 veya DonutSMP’de canlı görsel test yapılmadı.

[1.2.0 doğrulama notları](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/blob/v1.2.0/BUILD_NOTES.md) · [1.1.2 doğrulama notları](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/blob/v1.1.2/BUILD_NOTES.md)
