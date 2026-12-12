# Mermer Montaj Takip (Excel)

Mermer tezgâh montajı yapan bir işletme için hazırlanan aylık **maliyet ve kâr takip tablosu**. Ölçü ve tutarlar girildiğinde metrekare, toplam maliyet ve net kâr otomatik hesaplanır.

📥 [Excel dosyasını indir](mermer-montaj-takip.xlsx)

## Özellikler
- Her montaj için müşteri, ürün türü, ölçü, işçilik, gider ve satış fiyatı girişi
- Ürün türü için açılır liste
- Hatalı girişi engelleyen kontroller (negatif tutar, ondalıklı adet, geçersiz tarih)
- Doldurmayı kolaylaştıran hücre notları
- Ay sonu toplam satırı

## Hesaplamalar
| Alan | Nasıl hesaplanıyor? |
|---|---|
| Metrekare | En × Boy ÷ 10.000 × Adet |
| Toplam maliyet | Alış fiyatı × Metrekare + (İşçilik + Gider) × Adet |
| Net kâr | Satış fiyatı + Eklenecek fiyat − Toplam maliyet |

Adet boş bırakılırsa 1 kabul edilir. Alış fiyatı m² başına, işçilik ve gider adet başınadır. Satış fiyatı, montajın **toplam** satış tutarı olarak girilmelidir.

> Dosyadaki müşteriler ve tutarlar kurgusaldır, gerçek işletme verisi içermez.

## Yapay zekâ destekli geliştirme
- **İş problemi:** Montaj işlerinin maliyetini ve kârını tek tabloda izlemek.
- **Araç:** Tablo, yapay zekâ aracı **Claude** ile çalışılarak düzenlendi; formül kontrolü, açılır listenin onarımı ve bu açıklama **Claude Code** ile yapıldı.
- **Doğrulama:** Örnek satırların sonuçları, Excel formüllerinden bağımsız olarak ayrıca hesaplandı.
- **Bağlam:** Yönetim Bilişim Sistemleri eğitimi kapsamında hazırlanan portföy çalışması.
