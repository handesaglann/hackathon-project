# ÖĞREN+

ÖĞREN+, öğrencilerin farklı öğrenme etkinliklerini deneyerek kendilerine nelerin yardımcı olduğunu keşfetmelerini amaçlayan bir **hackathon web uygulaması demosudur**. Öğrenciler için örnek etkinlikler; öğretmen, veli ve okul yönetimi için de örnek ekranlar sunar. Amaç, öğrenme deneyimini çeşitlendirmek, öğretmenin öğrencinin etkinliklerini takip etmesine yardımcı olmak ve öğrenci–öğretmen–veli–okul arasındaki iletişim fikrini göstermektir.

Uygulama gerçek bir okul sistemi değildir. Ekranlardaki Deniz örnek öğrencidir; gerçek çocuk verisi veya gerçek hesap kullanılması amaçlanmaz.

## Projenin amacı ve temel fikirleri

- **Öğrenmeyi kişiselleştirme:** Öğrenci tercihlerinden hareketle farklı yöntemler önerilir; öğrenci istediği yöntemi seçebilir ve diğerlerini de deneyebilir.
- **Öğretmeni destekleme:** Örnek sınıf görünümü, bu tarayıcıdaki demo etkinlik özeti ve öğretmenin hazırlayabileceği örnek öğrenme kartları gösterilir.
- **İletişimi örnekleme:** Ortak hedef, demo mesajı ve okul duyurusu ekranları öğrenci, öğretmen, veli ve okul arasındaki olası iş birliğini temsil eder. Bunlar gerçek kişiler arasında iletişim kurmaz.
- **Esnek keşif:** Tercih testi bilimsel tanı veya kalıcı bir öğrenme tipi belirleme aracı değildir. Sonuçlar yalnızca denenebilecek yöntemlerdir; eşit puanlı en yüksek yöntemler birlikte önerilir.

| Maskot | Öğrenme dünyası | Denenebilecek etkinlikler |
| --- | --- | --- |
| Yarasa | Dinleme Ormanı | Sesli anlatım ve dinleme |
| Papağan | Görsel Keşif Adası | Görseller, şemalar ve kartlar |
| Arı | Bilgi Bahçesi | Not alma, yazma ve araştırma |
| Su Samuru | Macera Adası | Oyunlar, deneyler ve uygulamalı görevler |

## Mevcut özellikler

### Öğrenci alanı

- Karşılama ekranından **“Öğrenme yolculuğuna başla”** ile 10 soruluk tercih testine geçilir. Her seferinde bir soru gösterilir; önceki sorulara dönülüp yanıtlar değiştirilebilir. Sonuç ekranında maskotlar ve tercih yanıtlarına dayalı öneriler gösterilir.
- **“Öğrenci alanı”** bağlantısı, test tamamlanmadan da örnek öğrenci Deniz'in alanını açar. Burada maskot kartları, öğrenme dünyaları ve etkinlik bağlantıları bulunur.
- **“Kesirleri dört farklı yolla dene”** bölümünde her maskotun **“Etkinliği aç”** düğmesi, o yönteme ait üç etkinliğin listesini açar. Mevcut kısa etkinliğe ek olarak her yöntemde iki çoktan seçmeli etkinlik vardır. Doğru ve yanlış yanıtlara kısa geri bildirim gösterilir; yeni etkinliklerde doğru yanıt tamamlanma durumunu kaydeder. İlk dinleme ve görsel etkinliklerinde ayrıca mevcut **“Etkinliği tamamla”** düğmesi bulunur.
- Yarasa etkinliklerindeki metinler ekranda görünür. Tarayıcı konuşma sentezini destekliyorsa **“Dinle”** düğmesi metni seslendirmeyi dener. Ses ve Türkçe sesin kullanılabilirliği tarayıcıya ve cihaza bağlıdır.
- Ayrı **“Matematik – Kesirler”** akışı 1/2 ile 2/4 örneğini ve üç çoktan seçmeli soruyu içerir. Her sorudan sonra geri bildirim, sonunda bu etkinliğe ait doğru sayısı gösterilir. Tekrar deneme seçeneği vardır.
- **Meslek keşfi**, beş tercih sorusunun ardından bilim/araştırma, teknoloji/kodlama, sanat/tasarım, sağlık/yardımlaşma ve doğa/çevre alanları arasından üç öneri gösterir. Önerilen alanlardan bir görevin yönergesi açılıp tamamlandı olarak işaretlenebilir. Örnek raporda önerilen alanlar ve işaretlenen görevler görüntülenir. Görevler çoğunlukla uygulama dışında yapılabilecek küçük fikirlerdir; sonuç meslek tahmini değildir.
- **Çalışma sayacı** öğrenci tarafından elle başlatılır ve durdurulur. Geçen süre dakika/saniye olarak görünür. Yeniden başlatma yeni bir oturum başlatır; sayfa yenilenirse sayaç son kaydedilen süreyle durmuş duruma geçer.
- **Öğrenme bahçesi** tırtıl, gelişim, koza ve kelebek aşamalarını sembolik olarak gösterir. Bazı etkinlik ve görevlerin tamamlanması görsel öğeleri açar. Bir görev sonrası sürpriz keşif kutusuyla örnek yıldız rozeti açılabilir. Bu, gerçek bir gelişim ölçümü değildir.
- Öğrenci alanındaki gelişim özeti, kaydedilen bazı demo etkinliklerinin sayısını, toplam doğru yanıtı, kesir sorularının son sonucunu ve son kayıtlı etkinliği gösterir. Öneri basit kurallarla üretilir.
- Öğretmenin eklediği örnek öğrenme kartları ve seçili ortak hedef öğrenci alanında gösterilir. Okul panelinden eklenen demo haberleri de burada görülebilir.

### Öğretmen paneli

Üst menüdeki **“Öğretmen paneli”** ile erişilir. Sabit örnek sınıf sayıları ve öğrenci listesi gösterilir; bunlar gerçek sınıf verisi değildir. Ayrı bölümde aynı tarayıcıdaki Deniz'in tercih testi durumu, kesir sonucu ve bazı etkinlik kayıtları görünür.

Öğretmen, üç hazır örnek öğrenme kartını görebilir; başlık, konu ve açıklama girerek yeni bir demo kartı ekleyebilir. Eklenen kart öğrenci alanında da görünür. Demo görev oluşturma formu ve öğretmen panelinde görev listesi bulunur. Ortak hedef değiştirilebilir; okul panelindeki demo haberleri de gösterilir.

### Veli paneli

Üst menüdeki **“Veli paneli”**, sabit örnek haftalık etkinlikleri, yapıcı konu açıklamalarını, öğretmen duyurusunu ve ortak hedefi gösterir. Ayrıca aynı tarayıcıdaki demo gelişim özeti ve okul haberleri bulunur. Ortak hedef değiştirilebilir. Mesaj formu gerçek mesaj göndermez; işlem sonrası bunun demo olduğunu bildiren bir açıklama gösterir.

### Okul yönetimi paneli

Üst menüdeki **“Okul paneli”** örnek duyuru, takvim ve katılım özetini gösterir. Duyuru veya etkinlik ekleme formuyla girilen demo öğeleri aynı tarayıcıdaki öğrenci, öğretmen ve veli alanlarında da listelenir. Gerçek okul bağlantısı veya katılım takibi yoktur.

## Kullanıcı akışları

1. **Tercih ve maskotlar:** Karşılama → “Öğrenme yolculuğuna başla” → 10 soruyu yanıtla → “Sonuçları gör” → “Öğrenme dünyama git”.
2. **Yöntem etkinlikleri:** Öğrenci alanı → “Kesirleri dört farklı yolla dene” → bir maskotun “Etkinliği aç” düğmesi → listedeki etkinlik → yanıt veya tamamla. “Etkinlik listesine dön” ile aynı maskotun diğer örnekleri açılabilir.
3. **Kesir soruları:** Öğrenci alanı → “Matematik – Kesirler” kartındaki “Etkinliğe başla” → konu örneği → üç soru → sonuç → öğrenci alanı.
4. **Meslek keşfi:** Öğrenci alanı → “Keşfe başla” → beş soru → önerilen alanlar → “Görevi başlat” → “Görevi tamamla” → örnek rapor.
5. **Paneller ve ortak içerik:** Üst menüden öğretmen, veli veya okul panelini açın. Öğretmen panelindeki örnek öğrenme kartı ve okul panelindeki duyuru aynı tarayıcıda ilgili alanlarda görüntülenebilir.
6. **Çalışma sayacı:** Öğrenci alanında “Çalışma sayacını başlat” düğmesine basın; bitirdiğinizde “Sayacı durdur” ile süreyi görüntüleyin. Etkinliklere girmek için sayacı başlatmak gerekmez.

## Teknik yapı

Proje, harici kütüphane veya framework kullanmayan **HTML, CSS ve JavaScript** dosyalarından oluşur. Tarayıcıda çalışır; proje kodunda sunucu, API, veritabanı, gerçek hesap sistemi veya yapay zekâ entegrasyonu yoktur.

```text
index.html    Sayfa kabuğu; stil ve uygulama betiğini yükler
styles.css    Renkler, kartlar, formlar ve duyarlı yerleşim
app.js        Ekranlar, örnek içerik, olaylar ve tarayıcı içi durum
assets/       Maskot ve bölüm görselleri
README.md     Proje açıklaması ve kullanım notları
```

`app.js`, ekran içeriğini `#app` alanında oluşturur. Maskot bilgileri ve etkinlik içerikleri JavaScript içindeki veri yapılarında yer alır. `assets/` dört PNG maskotu ve karşılama, öğrenme dünyaları, kesirler, meslek keşfi, gelişim ve sürpriz kutusu için JPEG görselleri içerir.

Tercih yanıtları, tamamlanma durumları, bazı etkinlik kayıtları, demo kart/görev/duyurular, ortak hedef ve sayaç durumu tarayıcının **localStorage** alanında `ogren-plus-demo-v1` anahtarı altında tutulur. Veriler diğer cihazlara veya kullanıcılara aktarılmaz. Depolama tarayıcı tarafından engellenirse ya da temizlenirse kalıcılık sağlanamayabilir.

## Kurulum ve çalıştırma

1. Proje klasörünü bilgisayarınızda açın ve `index.html`, `styles.css`, `app.js` ile `assets/` klasörünün birlikte bulunduğunu kontrol edin.
2. `index.html` dosyasını güncel bir web tarayıcısında doğrudan açın. Bağımlılık yükleme veya derleme adımı yoktur.
3. İsterseniz proje klasörünü VS Code ile açıp aynı HTML dosyasını tarayıcıda görüntüleyebilirsiniz. Projede ayrıca tanımlanmış bir yerel sunucu komutu bulunmaz.

Doğrudan dosya üzerinden açma ve yerel sunucuyla açma gibi farklı adresler tarayıcı tarafından ayrı depolama alanları olarak ele alınabilir. Demo boyunca aynı adresi ve tarayıcıyı kullanın.

## Kullanım

- Üst menüden öğrenci, öğretmen, veli ve okul ekranlarına geçin; ekranlardaki geri veya ana sayfa bağlantılarını kullanın.
- Tercih testini tamamlayarak maskot önerilerini görün veya doğrudan öğrenci alanına geçin.
- Öğretmen kartı, görev veya okul duyurusu eklemek için ilgili paneldeki form başlığını açın, alanları doldurun ve kaydedin. “İptal” formu kapatır.
- Demo verilerini temizlemek ve başlangıca dönmek için sayfa altındaki **“Demoyu sıfırla”** düğmesini kullanın. Bu işlem bu uygulamanın yerel demo durumunu sıfırlar; gerçek sunucu verisi yoktur.
- Maskot görselleri ve bölüm görselleri yerel `assets/` klasöründen yüklenir. Görseller bulunamazsa ekranlarda yedek/gizleme davranışı vardır.

## Bilinen sınırlamalar

- Uygulama bir hackathon demosudur: gerçek kullanıcı hesabı, yetkilendirme, sunucu, veritabanı, gerçek zamanlı çok kullanıcılı sistem, okul entegrasyonu, gerçek mesaj gönderimi veya yapay zekâ analizi yoktur.
- Sınıf özeti, veli panelindeki haftalık örnekler ve okul katılım sayıları sabit demo verileridir. Aynı cihazdaki öğrenci kayıtları bunlardan ayrı gösterilir.
- Öğretmenin oluşturduğu demo görev öğretmen panelinde listelenir; öğrenciye görev atama akışı mevcut değildir. Öğretmenin eklediği **öğrenme kartları** ise öğrenci alanında görünür.
- Sekiz yeni yöntem etkinliğinin tamamlanma durumu kendi listelerinde tutulur; bu yeni kayıtlar eski gelişim özetine, puanlara veya etkinlik geçmişine eklenmez. Üstteki görev/puan kartları tüm etkinlikleri saymaz. Öğrenme dünyası göstergeleri de tüm yöntem tamamlanmalarını yansıtmaz.
- Meslek keşfi tekrar başlatıldığında mevcut tercih yanıtları temizlenir; tamamlanmış önceki rapor ayrı bir geçmiş kaydı olarak korunmaz.
- Yaklaşık etkinlik süreleri başlangıç ve bitiş zamanları arasındaki geçen süredir; etkinlik açık bırakıldığında geçen zamanı da içerebilir. Manuel çalışma sayacı ayrı bir oturum göstergesidir ve gelişim raporuna eklenmez.
- Tercih testi ve gelişim bahçesi tanı, ölçme veya genel yetenek değerlendirmesi değildir. Meslek keşfi önerileri kesin meslek tahmini değildir.
- Görseller yerel dosyalardır ve toplam boyutları yüksektir. Seslendirme tarayıcı ve cihaz desteğine bağlıdır. Fiziksel cihazlar ve tüm tarayıcılar bu dokümantasyon hazırlanırken yeniden test edilmemiştir.

## Gelecek geliştirme önerileri

Aşağıdakiler mevcut özellik iddiası değil, sonraki çalışma önerileridir:

- Tüm yöntem etkinliklerini ve görevleri tutarlı bir ilerleme/puan görünümünde birleştirmek.
- Meslek keşfi denemelerini ayrı raporlar olarak saklamak ve yeniden başlatma akışını netleştirmek.
- Öğretmen görevlerini öğrencinin görebileceği örnek bir görev listesine bağlamak.
- Erişilebilirlik, klavye kullanımı, fiziksel mobil cihazlar ve farklı tarayıcılar için kapsamlı test yapmak.
- Görselleri uygun kaliteyi koruyarak optimize etmek ve öğrenci alanındaki uzun sayfa akışını sadeleştirmek.
- Gerçek kullanıma geçilecekse veri koruma, güvenlik, hesap ve yetkilendirme gereksinimlerini ayrıca tasarlamak.

## Geliştirici ve demo notları

- Yeni özellik eklerken öğrenciyi tek bir öğrenme tipine sabitleyen veya demo sonuçlarını tanı gibi sunan ifadelerden kaçının. Gerçek çocuk bilgisi eklemeyin.
- Ekranlar ve olay işleyicileri `app.js` içinde, yerel durum tek bir localStorage nesnesinde tutulur. Değişikliklerden sonra mevcut yanıtların, ekran geçişlerinin, yenilemenin ve sıfırlamanın hâlâ çalıştığını kontrol edin.
- Görsel yolları `app.js` içinde `assets/` altında tanımlıdır. Dosya adlarındaki boşluklara ve Türkçe karakterlere dikkat edin; ad değişirse ilgili yolu da güncelleyin. Mevcut maskot PNG dosyaları ile bölüm JPEG dosyaları farklı amaçlar taşır.
- Sunum için önerilen akış: tercih testi ve maskot önerileri → bir veya iki kesir yöntemi → üç soruluk kesir etkinliği → meslek keşfi → öğretmen kartı ekleme ve öğrenci alanında gösterme → veli/okul demo panelleri.
- Geçmiş kontrollerde öğrenci akışları ve yeni yöntem etkinlikleri Chrome'da otomatik olarak denenmiştir. Bu README hazırlanırken uygulama yeniden uçtan uca çalıştırılmamıştır; ses çıkışı, tüm tarayıcılar ve fiziksel telefon görünümü ayrıca doğrulanmalıdır.
