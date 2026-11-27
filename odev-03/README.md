# Ödev 03 · Kaynaklı RAG Asistanı

Pegasus'un kamuya açık bagaj ve check-in sayfalarını kullanarak kaynaklı Türkçe yanıtlar üreten bir eğitim projesi. İndeksleme akışı sayfaları alır, HTML'yi temizler, metni parçalara ayırır ve Gemini embedding'lerini PostgreSQL'e yazar. Sohbet akışı sorunun vektörüne en yakın dört parçayı bulur ve kullanılan kaynak bağlantılarını yanıtın sonuna ekler.

[İndeksleme workflow JSON](rag-indeksleme.json) · [Sohbet workflow JSON](rag-sohbet.json)

## Kurulum

1. PostgreSQL'de bu proje için bir test veritabanı kullan. [setup.sql](setup.sql) içindeki komutları bu veritabanında çalıştır.
2. İki workflow'u n8n'e aktar. Postgres düğümlerine aynı test veritabanının credential'ını, Gemini HTTP düğümlerine Google Gemini (PaLM) API credential'ını bağla.
3. İndeksleme akışını elle çalıştır ve PostgreSQL'e satır eklendiğini doğrula. **Eski Kayitlari Sil** düğümü, yeniden indeksleme öncesi proje tablosundaki eski satırları temizler.
4. Sohbet akışında n8n'in sohbet panelini aç. **“Kabin bagajı kurallarını özetler misin?”** veya **“Online check-in nasıl yapılır?”** diye sor. Yanıtın kaynak bağlantılarını ve bağlantılardaki bilgileri karşılaştır. Kapsam dışı bir soruyla da kaynak yetersizliği yanıtını dene.

İki akış da `gemini-embedding-001` kullanır. Tablo, varsayılan 3072 boyutlu vektörlerle oluşturulur. Web sayfaları değişirse indeksleme akışını yeniden çalıştırabilirsin.
