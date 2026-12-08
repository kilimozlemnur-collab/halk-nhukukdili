# Halkın Hukuk Dili – Son Değişenler (otomatik güncelleme)

Dosyalar
- index.html                 : Yayınlanacak site (medya gömülü, tek dosya)
- index.kaynak.html          : Aynı site, medya yerine {{VIDEO}} / {{FACE}} yer tutucuları (okunabilir kod)
- medya_gom.py               : kaynak + intro.mp4 + face.jpg -> index.html
- fetch_resmi_gazete.py      : Resmî Gazete'yi okuyup son-degisenler.json üretir (yalnızca Python 3.9+)
- .github/workflows/son-degisenler.yml : Her sabah 07:00 (TSİ) çalıştırır
- son-degisenler.ornek.json  : Çıktı biçimi örneği (8 Aralık 2026, elle hazırlandı)

Kurulum
1. GitHub'da depo açın; bu klasördeki dosyaları (gizli .github klasörü dahil) depoya yükleyin.
2. Settings > Actions > General > Workflow permissions > "Read and write permissions".
3. Actions > "Son Değişenler" > Run workflow (ilk JSON oluşur).
4. Settings > Pages > Deploy from a branch > main / (root).
Elle deneme: python fetch_resmi_gazete.py --dry-run
