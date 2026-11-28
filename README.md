# Light Borns

Light Borns masaüstü FRP karakter kağıdı ve ortak masa (GitHub Pages sürümü).

Adres: https://sinangorunmez.github.io/Light-Borns/

- `index.html`: karakter kağıdı. Oyuncular yalnız bu adresi açar.
- `kitaplar/`: kural kitapları (PDF) ve PDF gösterici. Kağıttaki "Tam Metin" bağlantıları buradan, ilk açılışta indirilip tarayıcıda saklanarak açılır.
  `kitaplar/manifest.json` her dosyanın SHA256 özetini tutar; dosyalar tek HTML sürümündeki gömülü kopyalarla bayt bayt aynıdır.

## Dosyadan açılan kağıttan bu adrese geçiş (her oyuncu bir kez)

1. Eski kağıtta: Arşiv → **Tüm arşivi indir**.
2. Bu adreste: Arşiv → **Arşiv yedeği aç** → indirilen dosyayı seç.
3. Ortak Oturum → **Giriş yap**. Karakter başka cihazda görünüyorsa **Bu cihazdan devam et**.

## Sürüm

Kağıt V7.07 (SQL V6.88): AoE savunma akışı; Hellfire Orb, Seismic Pulse ve Wind Cone alanı herkes için otomatik çözülür. Tek dosyalık (çevrimdışı) sürüm proje klasöründe ayrıca tutulur.
