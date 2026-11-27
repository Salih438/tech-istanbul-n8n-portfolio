# Tech İstanbul · n8n portföyü

Tech İstanbul Chatbot ve Konuşma AI Bootcamp'te geliştirdiğim dört uygulama. Ödevler, Telegram üzerinden stok yönetiminden kaynaklı RAG yanıtlarına ve role göre araç erişimi olan iki Telegram botuna uzanıyor.

| Proje | Ne yapıyor? | n8n akışları |
| --- | --- | --- |
| [Ödev 02 · Telegram AI Stok Asistanı](odev-02/README.md) | Doğal dilde stok sorularını ve satış, iade veya mal girişi mesajlarını işler. Stok güncellemelerini Google Sheets'e kaydeder. | [Stok botu](odev-02/telegram-ai-stok.json) |
| [Ödev 03 · Kaynaklı RAG Asistanı](odev-03/README.md) | Pegasus'un yayımladığı bagaj ve check-in sayfalarını indeksler ve kaynak bağlantılarıyla yanıt verir. | [İndeksleme](odev-03/rag-indeksleme.json) · [Sohbet](odev-03/rag-sohbet.json) |
| [Ödev 04 · Bölgesel Müşteri Keşfi ve RAG](odev-04/README.md) | Bölge ve işletme türüne göre aday bulur, web kanıtlarını değerlendirir ve seçilen işletmeleri kaydeder. | [Araştırma ve sohbet](odev-04/bolgesel-musteri-kesfi.json) |
| [Bitirme Projesi · İki Botlu Şirket Asistanı](bitirme-projesi/README.md) | Aynı ürün kataloğunu ve kılavuzu iki Telegram botuna açar. Cari bakiye aracını personel botuna bağlar. | [Personel botu](bitirme-projesi/personel-botu.json) · [Müşteri botu](bitirme-projesi/musteri-botu.json) |

Her proje klasöründe içe aktarma, credential seçimi ve örnek testler yer alıyor. Akışlar n8n'de kendi Telegram, Gemini, Google Sheets ve PostgreSQL bağlantılarıyla yapılandırılır. Bölgesel keşif ayrıca Apify ve Tavily kullanır.
