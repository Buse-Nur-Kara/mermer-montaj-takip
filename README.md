# Mermer Montaj Takip (Excel)

Mermer tezgâh, merdiven ve denizlik montajı yapan bir işletmenin işlerini, maliyetini ve kârını izlemesi için hazırlanan Excel takip sistemi.

📥 [Excel dosyasını indir](mermer-montaj-takip.xlsx)

## Sayfalar
| Sayfa | Görevi |
|---|---|
| **ÖZET** | Seçilen ayın iş türüne göre sonuçları, yıllık görünüm ve iki grafik |
| **TEZGAH MONTAJ** | Tezgâh işlerinin kaydı (500 satır) |
| **MERDİVEN MONTAJ** | Merdiven işlerinin kaydı (500 satır) |
| **DENİZLİK MONTAJ** | Denizlik işlerinin kaydı (500 satır) |

## Özellikler
- Ay seçilince güncellenen özet: iş sayısı, metrekare, ciro, maliyet, net kâr ve kâr marjı
- Taş türü için açılır liste
- Hatalı girişi engelleyen kontroller (negatif tutar, ondalıklı adet, geçersiz tarih)
- Hücrelerde ne yazılacağını gösteren ipuçları ve sütun açıklamaları
- Otomatik sıra numarası ve ay bilgisi

## Hesaplamalar
| | Tezgâh | Merdiven ve denizlik |
|---|---|---|
| Metrekare | En × Boy ÷ 10.000 × Adet | En × Boy ÷ 10.000 × Adet |
| Toplam maliyet | Alış (₺/m²) × Metrekare + (İşçilik + Gider) × Adet | (Alış + İşçilik + Malzeme) × Adet |
| Satış | Elle girilir (toplam tutar) | (Alış + İşçilik + Malzeme + Kâr) × Adet |
| Net kâr | Satış + Eklenecek fiyat − Toplam maliyet | Satış − Toplam maliyet |

Adet boş bırakılırsa 1 kabul edilir. Dosya boş şablondur, işletme veya müşteri verisi içermez.

## Yapay zekâ destekli geliştirme
- **İş problemi:** Üç farklı montaj türünün maliyetini ve kârlılığını tek dosyada izlemek.
- **Araç:** Tablo, yapay zekâ aracı **Claude** ile çalışılarak geliştirildi; son kontrol ve bu açıklama **Claude Code** ile yapıldı.
- **Doğrulama:** Her montaj türü için örnek kayıt girildi, sayfa ve özet sonuçları elle hesaplanan değerlerle karşılaştırıldı.
- **Bağlam:** Yönetim Bilişim Sistemleri eğitimi kapsamında hazırlanan portföy çalışması.
