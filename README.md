# ExeTheGreat

**Türkçe** · [English](#english)

ExeTheGreat, tek bir başlatıcıdan kurulup açılan Windows araçlarından oluşan bir koleksiyondur:
ekran kaydı, YouTube ve Instagram indirme, video sıkıştırma, ses araçları, sistem ve disk sağlığı,
ağ tarayıcı, klasör kilidi, pano geçmişi, hızlı not ve daha fazlası.

Bu depo araçların **güncelleme sunucusudur**:

* `surumler.json`: her aracın en son sürümü, indirme adresi ve SHA-256 özeti.
* **Releases**: araçların kurulum dosyaları.

ExeTheGreat ve araçlar açılışta bu listeye bakar. Yeni sürüm varsa "Güncelleme var" der;
dosyayı indirip özetini doğruladıktan sonra kurar. Python ya da ffmpeg kurmaya gerek yoktur,
her şey paketin içindedir. Windows 10 / 11 (64 bit) gerekir.

---

<a id="english"></a>
## English

ExeTheGreat is a collection of Windows tools installed and launched from a single hub:
screen recording, YouTube and Instagram downloads, video compression, audio tools, system and disk
health, a network scanner, folder lock, clipboard history, quick notes and more.

This repository is the tools' **update server**:

* `surumler.json`: the latest version, download URL and SHA-256 hash of every tool.
* **Releases**: the tools' installers.

ExeTheGreat and its tools check this list at startup. When a newer version exists they show
"Update available", download the file, verify its hash, then install it. No Python or ffmpeg
needed: everything is bundled. Requires Windows 10 / 11 (64-bit).

© ExeTheGreat 2016
