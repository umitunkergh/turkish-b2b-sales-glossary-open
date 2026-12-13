# Değer Odaklı Satış® ve MAGNET Modeli® — Türkçe-İngilizce B2B Satış Sözlüğü Açık Dizini

Bu depo, **Ümit ÜNKER** (Satış Eğitmeni | Değer Odaklı Satış® ve MAGNET Modeli® Geliştiricisi) tarafından hazırlanan **Türkçe-İngilizce B2B Satış Sözlüğü**'nün herkese açık üst veri ve özet dizinini içerir.

Sözlüğün tam etkileşimli sürümüne, diyalog örneklerine, GGB (Görünen – Gizlenen – Boşluk) çözümlemelerine ve yönetici özetlerine doğrudan **[umitunker.com/satis-sozlugu](https://www.umitunker.com/satis-sozlugu/)** adresinden erişilebilir.

---

## Terim Kategorileri Özeti (Toplam 103 Terim)

Sözlük, kurumsal B2B satış pratiklerini ve davranışsal ölçüm yaklaşımlarını 6 ana kategoride toplar:

| Kategori Kodu | Türkçe Kategori Adı | İngilizce Kategori Adı | Terim Sayısı |
| :--- | :--- | :--- | :---: |
| `metodoloji` | Metodoloji ve Çerçeveler | Methodology & Frameworks | 17 |
| `b2b-strateji` | B2B Strateji ve Fırsat Yönetimi | B2B Strategy & Opportunity Management | 18 |
| `psikoloji-ikna` | Satış Psikolojisi ve İkna | Sales Psychology & Persuasion | 17 |
| `muzakere-kapanis` | Müzakere ve Kapanış | Negotiation & Closing | 17 |
| `metrikler-performans` | Metrikler ve Performans | Metrics & Performance | 17 |
| `saha-kanal-perakende` | Saha, Kanal ve Perakende Satış | Field, Channel & Retail Sales | 17 |
| **Toplam** | | | **103** |

---

## Veri Dosyası Yapısı (`data/glossary-index.json`)

`data/glossary-index.json` dosyası geçerli UTF-8 JSON formatındadır ve her terim için şu alanları içerir:

- `id`: Benzersiz terim kimliği
- `slug`: Türkçe kanonik URL kısa adı
- `enSlug`: İngilizce kanonik URL kısa adı
- `titleTr`: Türkçe terim başlığı
- `titleEn`: İngilizce terim başlığı
- `category`: Kategori kodu
- `epistemicLabel`: Epistemik sınıflandırma (`Çerçeve`, `Kuram` vb.)
- `isProprietary`: Tescilli/özgün çerçeve bilgisi (varsa)
- `shortSummaryTr`: Türkçe kısa tanım özeti
- `shortSummaryEn`: İngilizce kısa tanım özeti
- `canonicalUrl`: Türkçe kanonik sayfa bağlantısı (`https://www.umitunker.com/satis-sozlugu/<slug>/`)
- `canonicalUrlEn`: İngilizce kanonik sayfa bağlantısı (`https://www.umitunker.com/en/sales-glossary/<enSlug>/`)

---

## Resmi Bağlantılar ve Akademik Kayıtlar

- **B2B Satış Sözlüğü:** https://www.umitunker.com/satis-sozlugu/
- **Resmi Web Sitesi:** https://www.umitunker.com
- **İknaLens (EN):** https://iknalens.umitunker.com/?lang=en
- **Atölye Platformu:** https://atolye.umitunker.com
- **Kitaplar:** https://books.umitunker.com
- **ORCID:** https://orcid.org/0000-0001-5544-0474
- **Zenodo DOI (TR):** https://doi.org/10.5281/zenodo.24726429
- **Zenodo DOI (EN):** https://doi.org/10.5281/zenodo.24726328

---

## Atıf ve Lisans

Bu açık dizini akademik çalışmalarda, veri projelerinde veya yapay zekâ değerlendirmelerinde kullanırken [`CITATION.cff`](./CITATION.cff) dosyasındaki atıf bilgisini kullanabilirsiniz.

Bu depo [MIT Lisansı](./LICENSE) altında sunulmaktadır. `Değer Odaklı Satış®` ve `MAGNET Modeli®` Ümit ÜNKER'e ait tescilli markalardır.
