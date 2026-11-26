# Tech İstanbul · n8n portföyü

Tech İstanbul Chatbot ve Konuşma AI Bootcamp'te geliştirdiğim iki proje. İlk akış yerel işletmeleri keşfedip kaynaklarıyla kaydediyor. İkinci proje, aynı ürün kataloğunu ve kullanım kılavuzunu paylaşan iki Telegram asistanından oluşuyor.

| Proje | n8n akışları | Ne yapıyor? |
| --- | --- | --- |
| Ödev 04 · Bölgesel Müşteri Keşfi ve RAG | [Araştırma ve kaynaklı sohbet](workflows/bolgesel-musteri-kesfi.json) | Bölge ve işletme türüne göre aday toplar, web kanıtlarını değerlendirir ve seçilen işletmeleri Sheets ile pgvector'a kaydeder. |
| Bitirme Projesi · İki Botlu Şirket Asistanı | [Personel botu](workflows/personel-botu.json) · [Müşteri botu](workflows/musteri-botu.json) | Telegram'dan ürün, stok ve kılavuz sorularını yanıtlar. Personel botu ayrıca cari bakiye, hesaplama, kur ve tarih/saat sorgularını destekler. |

## Ödev 04 · Bölgesel Müşteri Keşfi ve RAG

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

1. [Workflow JSON'unu](workflows/bolgesel-musteri-kesfi.json) n8n'e içe aktar. Boş bir Google Sheets dosyasında `Musteri Havuzu` sekmesini oluştur ve dosya kimliğini **Girdiler** düğümüne yaz.
2. n8n Credentials bölümünde Apify ve Tavily için ayrı **Header Auth** kayıtları oluştur. Her ikisinde başlık adı `Authorization`, değeri ilgili hizmetin `Bearer <token>` değeridir. Gemini HTTP düğümlerinde `x-goog-api-key` başlıklı Header Auth kullan. **Sheets Havuzunu Yaz** düğümüne Sheets OAuth2, Postgres düğümlerine pgvector veritabanı credential'ını bağla.
3. Araştırmayı elle başlat ve **Sonuç Özeti** çıktısını kontrol et. Sonra n8n sohbetinde “Levent’te müşteri havuzuna eklenen bağımsız pizzacılar hangileri? Her biri hakkında bir doğrulanmış bilgi ve kaynak bağlantısı ver.” diye sor.
4. Yanıttaki adları ve kaynakları Sheets ile karşılaştır. Akışı bu proje için ayırdığın bir Sheets sekmesi ve PostgreSQL veritabanıyla kullan. Her çalışma `A1:I4` aralığını ve `public.techistanbul_odev04_documents` tablosundaki müşteri havuzunu yeniler.

Web kaynakları değişebildiği için seçilen işletmeler ve sonuç sayısı çalıştırmaya göre değişebilir.

## Bitirme Projesi · İki Botlu Şirket Asistanı

| İşlev | Personel botu | Müşteri botu |
| --- | --- | --- |
| Ürün, fiyat ve stok | `urunler` | `urunler` |
| Firma bakiyesi | `cariler` | Erişim yok |
| Model kılavuzu | pgvector | pgvector |
| Ek araçlar | Calculator, Euro Kuru, Türkiye Tarih/Saat | Calculator |

### Kurulum

1. İki bot JSON'unu n8n'e aktar. Her bot için ayrı bir Telegram credential oluştur ve ilgili workflow'un **Telegram Trigger** ile **Send a text message** düğümlerinde aynı botun credential'ını seç. Test için her Trigger'daki **Restrict to Chat IDs** alanına kendi Telegram sohbet kimliğini yaz. Personel botunda bu listeyi yetkili sohbetlerle sınırlandır. Yerel n8n kullanıyorsan Telegram için erişilebilir bir HTTPS webhook adresi yapılandır.
2. Google Sheets'te `urunler` ve `cariler` sekmelerini aşağıdaki örneklerle oluştur. Sheets araçlarının **Document** alanına kendi dosya kimliğini gir ve Google Sheets OAuth2 credential'ını seç. Müşteri akışına yalnızca `urunler` aracını bağla.
3. pgvector bulunan bir PostgreSQL veritabanı hazırla. Ayrı bir kurulum akışında **Manual Trigger → PGVector Vector Store (Insert Documents)** oluştur. Tablo adı olarak `bitirme_urun_kilavuzlari` kullan. **Document** bağlantısına **Default Data Loader** bağla, **JSON → Load Specific Data** seç ve [örnek KM-101 kılavuzunun](ornek-km101-kilavuzu.md) metnini gir. **Embedding** bağlantısına **Embeddings Google Gemini** ekle ve yükleme akışını bir kez çalıştır.
4. İki botta da **Ürün Kılavuzu Ara** aracına Postgres credential'ını seç. **Embeddings Google Gemini** düğümlerinde yüklemede kullanılan embedding modelini, **Google Gemini Chat Model** düğümlerinde ise Gemini API credential'ını seç. Geliştirme testlerinde `gemini-3.5-flash-lite` kullanıldı.
5. Her workflow'u editörden ayrı ayrı çalıştır ve ilgili bota test mesajı gönder. Örnekleri aşağıda bulabilirsin. Euro Kuru aracı Frankfurter'ın tarihli EUR/TRY referans kurunu döndürür. Tarih/saat aracı `Europe/Istanbul` saat dilimini kullanır.

### Örnek Sheets verileri

**urunler**

| urun_kodu | urun_adi | fiyat_tl | stok_adedi |
| --- | --- | ---: | ---: |
| KM-101 | Kahve Makinesi | 3499 | 8 |
| BL-201 | Blender | 1499 | 12 |
| SP-301 | Elektrikli Süpürge | 5999 | 5 |

**cariler**

| firma_adi | telefon | bakiye_tl |
| --- | --- | ---: |
| ABC Ltd. | 000-000-0001 | 2750 |
| Örnek Ofis Ltd. | 000-000-0002 | 0 |
| Deneme Ticaret Ltd. | 000-000-0003 | 1480 |

### Test soruları

| Telegram sorusu | Beklenen sonuç |
| --- | --- |
| Blender stoğu kaç adet? | Her iki bot `12 adet` yanıtını verir. |
| ABC Ltd.’nin bakiyesi ne kadar? | Personel botu `2.750 TL` yanıtını verir. Müşteri botu erişimi olmadığını belirtir. |
| KM-101 kahve makinem su akıtıyor, ne yapmalıyım? | Bot, KM-101 kılavuzuna başvurur ve kılavuzdaki uyarıları korur. |
| 37 × 24 kaç eder? | Calculator çağrısı ve `888` yanıtı. |
| 1 euro kaç TL? Kurun tarihini de yaz. | Personel botu referans kuru ve tarihini verir. |
| Türkiye’de şu an saat kaç? | Personel botu Türkiye saatini verir. |

Bu depodaki JSON'lar kurulum şablonlarıdır. Kimlik bilgileri, kişisel sohbet kimlikleri ve özel Google Sheets kimlikleri n8n'e aktardıktan sonra yapılandırılır.
