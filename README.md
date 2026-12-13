# MCPvP Tier Tagger

Minecraft Java **26.4** için Fabric modu. Bir oyuncunun en iyi MCPvP tierini ve o tieri aldığı kitin simgesini **TAB listesinde ve kafa üstünde** gösterir. Yalnızca senin oyununa kurulur.

Örneğin bir oyuncunun Sword tieri HT3, Mace tieri LT2 ise isminin yanında topuz simgesi ve **MCPVP LT2** görürsün. Belirli bir kiti takip etmek istersen `/utier mode sword` yazabilirsin.

**[Minecraft 26.4 için v1.3.0 JAR’ını indir](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/releases/download/v1.3.0/uebasusta123mcpvptieartagger-1.3.0.jar)** · [Sürüm notları](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/releases/tag/v1.3.0) · [Sorun bildir](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/issues)

## Kurulum ve güncelleme

1. Minecraft Java **26.4** için [Fabric Loader](https://fabricmc.net/use/installer/) **0.20.1** veya üstünü kur. Oyun profilinde **Java 25** kullan.
2. [Fabric API 0.169.3+26.4](https://modrinth.com/mod/fabric-api/version/QTMtwM7B) veya 26.4 ile uyumlu daha yeni bir sürümünü indir.
3. Oyunu kapat. Kullandığın profilin `mods` klasöründen eski Tier Tagger JAR’ını çıkar. Fabric API ve `uebasusta123mcpvptieartagger-1.3.0.jar` dosyalarını bu klasöre koy. Varsayılan Windows yolu: `%appdata%\.minecraft\mods`.
4. Fabric 26.4 profilini başlat. Bir dünyaya girip `/utier debug` yaz. İlk satırda **Tier Tagger 1.3.0** görünmeli.

Aynı profilde güncelliyorsan ayarlarını silmene gerek yok. Mod Menu isteğe bağlıdır. Sunucuya eklenti kurman gerekmez.

| Minecraft Java | Mod | Fabric Loader | Fabric API |
| --- | --- | --- | --- |
| 26.4 | [1.3.0](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/releases/tag/v1.3.0) | 0.20.1+ | 0.169.3+26.4 |
| 26.3 | [1.2.0](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/releases/tag/v1.2.0) | 0.19.5+ | 0.165.2+26.3 |
| 26.2 | [1.1.2](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/releases/tag/v1.1.2) | 0.19.3+ | 0.153.0+26.2 |

## 1.3.0’da ne değişti?

- Minecraft Java **26.4** desteği geldi.
- Yalnızca **HT6, MT6, LT6 veya ST6** kaydı bulunan oyuncularda eksik kalan etiketler düzeltildi. Bu dereceler artık hem otomatik seçimde hem de oyuncu kartında gösteriliyor.
- **UHC** kiti altın elma simgesiyle eklendi. `/utier mode uhc` ile seçebilirsin.
- TAB’da listelenmeyen fakat dünyanda yüklü oyuncular için sorgulama ve özel isim etiketleri için ayrı tier satırı korunuyor.

## Komutlar

| Komut | Ne yapar? |
| --- | --- |
| `/utier <oyuncu>` | Oyuncunun tüm kitlerini ve en iyi tierini yerel sohbette gösterir. |
| `/utier mode highest` | Otomatik olarak en iyi tieri gösterir (varsayılan). |
| `/utier mode <kit>` | Sadece seçilen kiti gösterir. O kitte kaydı olmayan oyuncuya etiket eklemez. |
| `/utier tab` | TAB etiketlerini açar veya kapatır. |
| `/utier nametag` | Kafa üstü etiketlerini açar veya kapatır. |
| `/utier fallback` | Normal isim etiketi boş veya gizliyken ayrı tier satırını açar veya kapatır. |
| `/utier icons` | Kit simgesi ile yazılı kit adı arasında geçiş yapar. |
| `/utier refresh` | Önbelleği temizler. |
| `/utier debug` | Sürümü, ayarları ve yakındaki oyuncuların sorgu durumunu gösterir. |
| `/utier debug <oyuncu>` | Oyuncunun dünya ve TAB durumunu gösterir, MCPvP sorgusunu yeniler. |

Tam komut adı `/uebasusta123mcpvptieartagger`. Ayarlar, oyun profilinin `config/uebasusta123mcpvptieartagger.json` dosyasına kaydedilir. Eski `universal-tier-tagger.json` dosyası ilk geçişte okunur ve silinmez.

## Tier seçimi ve kitler

Varsayılan modda [MCPvP](https://www.mcpvp.com/tiers) verisindeki **en iyi kit tieri** seçilir. T1 en yüksek seviyedir. Aynı seviyede HT, MT’den; MT, LT’den üstündür. T6’nın sırası **HT6 > MT6 > LT6 > ST6** şeklindedir. Kayıt yoksa etiket eklenmez.

Eşitlikte öncelik sırası: `sword`, `shield`, `pot`, `early-game`, `end-game`, `mace`, `late-game`, `spear`, `diamond-smp`, `netherite-pot`, `creeper`, `cart`, `bow`, `smp`, `crystal`, `uhc`. Yeni kitler eşitlikte bunlardan sonra alfabetik sıralanır ve genel bir simgeyle gösterilir.

## Etiket görünmüyorsa

- Önce `/utier mode highest` ve `/utier debug <oyuncu>` komutlarını dene. Sorgu gerçek profil adıyla eşleşir. Bağlantı hatası ile kaydı bulunmayan oyuncu için farklı mesajlar gösterilir.
- Özel isim etiketi kullanan sunucularda `nametag=true` ve `fallback=true` olmalı. Bu ayrı satır, 64 bloktan yakındaki ve görüş hattındaki diğer oyuncularda görünür. Görünmez, eğilmiş veya izleyici modundaki oyuncularda ve F1 ile arayüz kapalıyken çizilmez.
- Kit simgesi görünmüyorsa `/utier icons` ile kit adını yazıya çevir. Simge dokuları kullandığın kaynak paketine göre değişebilir.

## Veri kullanımı

Oyuncular dünyadaki profil adlarıyla sorgulanır. TAB’ı açmana gerek yoktur. Mod, tier sorgusu için oyuncu adını [MCPvP arama hizmetine](https://www.mcpvp.com/tiers) HTTPS üzerinden iletir. Hizmet bağlantı IP adresini görebilir. Minecraft sunucusuna tier sorgusu için ek paket veya komut gönderilmez. Sonuçlar 30 dakika önbellekte tutulur; istersen `/utier refresh` ile temizleyebilirsin.

## Geliştirme

JDK 25 ile Linux/macOS’ta `./gradlew build`, Windows’ta `gradlew.bat build` çalıştır. Derleme, `verifyTierLogic` kontrollerini de çalıştırır. Kurulabilir JAR `build/libs/` içindedir; `-sources.jar` kaynak kodu içerir. [Derleme ve test notları](BUILD_NOTES.md) · [GitHub Actions](https://github.com/uebasusta123/uebasusta123mcpvptieartagger/actions)

Yeni yayın için `gradle.properties` sürümü ile `docs/releases/<sürüm>.md` eşleşmelidir. `release/<sürüm>` dalına gönderim yapıldığında GitHub Actions derleme ve kontroller başarıyla biterse JAR ve SHA-256 dosyasını yayımlar.

## Lisans

Modun kaynak kodu [MIT](LICENSE) lisanslıdır. Logo proje sahibine aittir. Kit simgeleri, Minecraft’ın kurulu dokularını kullanır. Bu proje MCPvP, Mojang veya Microsoft’un resmî bir ürünü değildir.
