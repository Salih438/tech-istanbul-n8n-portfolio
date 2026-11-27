# Ödev 02 · Telegram AI Stok Asistanı

Telegram mesajlarından ürün ve işlem türünü çıkaran küçük bir stok asistanı. Gemini, mesajı ve ürün kataloğunu kullanarak niyeti, SKU'yu ve adedi yorumlar. n8n mevcut stok miktarını Sheets'ten okur, sonucu hesaplar ve geçerli değişiklikleri hareket kaydına yazar.

[n8n workflow JSON](telegram-ai-stok.json)

## Kurulum

1. Ayrı bir Google Sheets test dosyası oluştur. `products` sekmesinin ilk satırında `sku`, `product_name`, `stock` başlıkları olsun. `movements` sekmesinin başlıkları sırasıyla `operation`, `sku`, `quantity`, `before`, `after`, `status`, `source_text`.
2. Akışı n8n'e aktar. **Ayarlar** düğümünde `spreadsheet_id` alanına dosya kimliğini, `allowed_chat_id` alanına yetkilendirdiğin Telegram sohbetinin kimliğini gir. Sohbet kimliği Telegram Trigger çıktısındaki `message.chat.id` alanında görünür.
3. Trigger ve Telegram yanıt düğümlerine bu proje için oluşturduğun Telegram bot credential'ını bağla. Sheets düğümlerinde Google Sheets OAuth2, **Gemini Yorumla** düğümünde Google Gemini (PaLM) API credential'ını seç.
4. Yerel n8n kullanıyorsan Telegram için erişilebilir bir HTTPS webhook adresi yapılandır. Akışı çalıştırıp yetkili sohbetten bir test mesajı gönder. Satış, iade ve mal girişi mesajları tabloya yazar. Testleri örnek tabloda sırayla çalıştır.

## Örnek ürünler

| sku | product_name | stock |
| --- | --- | ---: |
| P001 | Klavye | 12 |
| P002 | Mouse | 8 |
| P003 | Monitör | 5 |

## Test akışı

| Soru veya komut | Beklenen sonuç |
| --- | --- |
| Mouse stoğu ne kadar? | 8 adet döner. |
| 2 Mouse sattım. | Stok 6 olur. `movements` sekmesinde satış kaydı görünür. |
| 1 Mouse iade geldi. | Stok 7 olur ve iade kaydı eklenir. |
| 20 Mouse sattım. | Yetersiz stok yanıtı gelir. Stok 7 kalır. |
| Hoparlör stoğu ne kadar? | Ürünün bulunamadığı bildirilir. |

Model adı **Ayarlar → gemini_model** alanında yapılandırılır. Portföy kopyası `gemini-3.5-flash-lite` ile başlar. Son konuşulan ürünü hatırlama özelliği yayımlanmış workflow'da n8n'in statik verisini kullanır. Stok güncelleme ve hareket kaydı iki ayrı Sheets işlemi olarak yürür.
