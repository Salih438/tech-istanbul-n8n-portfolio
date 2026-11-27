# Ödev 04 · Bölgesel Müşteri Keşfi ve RAG

```mermaid
flowchart TD
    A["Bölge ve işletme türü"] --> B["Apify ile aday keşfi"]
    B --> C["Tavily ile web araştırması"]
    C --> D["Gemini ile kanıt değerlendirmesi"]
    D --> E["Google Sheets müşteri havuzu"]
    D --> F["PostgreSQL + pgvector"]
    F --> G["Kaynaklı n8n sohbeti"]
```

Örnek senaryo **Levent, İstanbul** bölgesindeki bağımsız pizzacıları arar. Akış en fazla 10 aday toplar ve tekilleştirir. Yeterli kanıt bulduğu en fazla üç işletmeyi kaydeder. Karar raporunda zincir/franchise olarak elenen ve teyit bekleyen adaylar da görünür.

1. [Workflow JSON'unu](bolgesel-musteri-kesfi.json) n8n'e içe aktar. Boş bir Google Sheets dosyasında `Musteri Havuzu` sekmesini oluştur ve dosya kimliğini **Girdiler** düğümüne yaz.
2. n8n Credentials bölümünde Apify ve Tavily için ayrı **Header Auth** kayıtları oluştur. Her ikisinde başlık adı `Authorization`, değeri ilgili hizmetin `Bearer <token>` değeridir. Gemini HTTP düğümlerinde `x-goog-api-key` başlıklı Header Auth kullan. **Sheets Havuzunu Yaz** düğümüne Sheets OAuth2, Postgres düğümlerine pgvector veritabanı credential'ını bağla.
3. Araştırmayı elle başlat ve **Sonuç Özeti** çıktısını kontrol et. Sonra n8n sohbetinde “Levent’te müşteri havuzuna eklenen bağımsız pizzacılar hangileri? Her biri hakkında bir doğrulanmış bilgi ve kaynak bağlantısı ver.” diye sor.
4. Yanıttaki adları ve kaynakları Sheets ile karşılaştır. Akışı bu proje için ayırdığın bir Sheets sekmesi ve PostgreSQL veritabanıyla kullan. Her çalışma `A1:I4` aralığını ve `public.techistanbul_odev04_documents` tablosundaki müşteri havuzunu yeniler.

Web kaynakları değişebildiği için seçilen işletmeler ve sonuç sayısı çalıştırmaya göre değişebilir.
