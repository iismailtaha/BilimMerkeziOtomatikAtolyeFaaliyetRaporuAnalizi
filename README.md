# Bilim Merkezi – Atölye Faaliyet Raporu Analiz & Excel Paneli

Aylık Word (`.docx`) faaliyet raporlarını tamamen tarayıcı içinde (sunucuya yüklemeden) analiz eden, hataları tespit edip onaylı olarak düzelten ve **formüllü Excel (`.xlsx`)** ile **düzenlenmiş Word (`.docx`)** çıktısı üreten web aracı.

## Özellikler
- **Otomatik Özet & Dashboard:** İlkokul, ortaokul, okul öncesi, lise, eğitmen, etkinlik ve günlük dağılımlar.
- **Akıllı Ad Eşleştirme & Bahçelievler Okul Havuzu:** Okul, eğitmen ve etkinlik adlarındaki yazım farklarını (`Vali`/`Veli Recep`, `Prof.Dr.`/`Prof. Dr.`, `Orta Okulu`/`Ortaokulu` vb.) otomatik birleştirir; `okullar.json` havuzundan tek sefer geçen yazım hatalarını da yakalar.
- **Hibrit Tarih Kontrolü:** Raporun çoğunluk yıl/ayını ve takvim gününü çapraz kontrol ederek yanlış yıl/ay hatalarını yakalar.
- **Onaylı Düzeltme & Geri Al:** Tüm hata, yazım farkı ve otomatik düzeltmelerde fark vurgulu onay penceresi ve **Geri Al** desteği.
- **Çıktılar:** Formüllü Excel (`.xlsx`), panoya kopyalanabilir Word aylık özet metni ve fotoğrafları/stilleri koruyan **Düzenlenmiş Word (`.docx`)** (isteğe bağlı üst özet tablosu doldurmalı).

## GitHub Pages ile Yayınlama
1. Bu klasördeki tüm dosyaları (`index.html`, `okullar.json`, `okullar.js`, `.nojekyll`, `README.md`) GitHub deponuzun ana dizinine yükleyin.
2. Depoda **Settings → Pages** bölümüne gidin.
3. **Source:** `Deploy from a branch`, **Branch:** `main` / `/ (root)` seçip **Save** deyin.
4. Birkaç dakika içinde siteniz yayında olacaktır.

## Okul Listesini Güncelleme
- GitHub Pages üzerinde canlı okul havuzu `okullar.json` dosyasından okunur.
- Yeni bir okul eklemek veya adını güncellemek için `okullar.json` dosyasını doğrudan GitHub üzerinden düzenleyip kaydetmeniz yeterlidir.
- `okullar.js`, `index.html` dosyasının bilgisayarda çift tıklanarak (`file://`) çevrimdışı açılabilmesi için yedek kopyadır.
