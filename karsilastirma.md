# Kampüs Takas – Yapay Zekâ Çıktılarının Karşılaştırılması

## 1. Problem tanımı ve çözüm önerisi

ChatGPT ve Gemini üzerinde aynı başlangıç promptu ve aynı iyileştirilmiş prompt denenmiştir. Aşağıdaki karşılaştırma gönderilen iki sohbet PDF'sindeki gerçek çıktılara dayanmaktadır.

| Ölçüt | ChatGPT | Gemini |
| --- | --- | --- |
| İlk prompt: kapsam | İş fikri, hedef kitle, gelir modeli, SWOT analizi ve altı aylık yol haritası | Kampüs içi pazaryeri, takas kredisi, öğrenci doğrulaması, gelir kanalları ve uygulama adımları |
| İlk prompt: hedef kitle | Üniversite ve lise öğrencileri; öncelikli kitle üniversite öğrencileri | Üniversite öğrencileri |
| İyileştirilmiş prompt: problem | Eğitim masrafları ve kullanılmayan ürünler | Yüksek maliyet, kargo ve doğru kitap baskısını bulma |
| İyileştirilmiş prompt: çözüm | Ürün ilanı, satış, takas, arama, kampüste teslim ve kullanıcı puanlama | Ders kodu ve ürün durumuna göre filtreleme, satış, takas ve kampüste teslim |
| İyileştirilmiş prompt: faydalar | Tasarruf, kullanılmayan ürünlerden gelir elde etme, yeniden kullanımın çevreye katkısı | Tasarruf, hızlı ve kargosuz teslimat, derse uygun kaynak bulma |
| İyileştirilmiş prompt: sınırlılıklar | Yeterli kullanıcıya ulaşamama, güven ve ürün kalitesi | Dönemsel ve bölgesel ilan yoğunluğu farkı, güven ve ürün durumu belirsizliği |
| Varsayımlar | İhtiyacın yaygınlığının araştırılması gerektiğini belirtiyor | Sınırlı bütçe, doğru baskıyı bulma isteği, yüz yüze teslim tercihi ve her kitabın yeterli sayıda bulunmayabileceğini varsayım olarak belirtiyor |

### İlk ve iyileştirilmiş prompt arasındaki fark

İlk prompt genel bir iş fikri istediği için cevaplar daha geniş kapsamlı oldu. İyileştirilmiş promptta hedef kitle, istenen başlıklar, fayda ve sınırlılık sayısı ve anlatım seviyesi belirtildi. ChatGPT istenen başlıklara uygun, sade ve düzenli bir cevap verdi. Gemini de daha odaklı bir cevap verdi. Her iki araç da problem, çözüm, üç fayda ve iki sınırlılık başlıklarını sundu. ChatGPT yeniden kullanım ve öğrenciye gelir sağlama üzerinde dururken Gemini kargosuz teslimat, doğru kaynak seçimi ve dönemlere göre değişen ilan sayısına odaklandı. İki araç da güven ve ürün kalitesi sorununu belirtti. Gemini PDF’sinde iyileştirilmiş promptun son cümleleri açılır alan nedeniyle görünmüyor; karşılaştırma görünen cevap üzerinden yapılmıştır.

### Bilgilerin doğruluğunu kontrol etme

- ChatGPT'nin örnek gelir hesabı: 200 satış × 250 TL × %5 = 2.500 TL. Aritmetik doğru; rakamlar varsayımsaldır ve giderler düşülmediği için bu değer kâr değildir.
- Gemini'nin önerdiği %5–%8 komisyon oranı bir öneridir; piyasa verisi veya doğrulanmış uygun oran değildir.
- Öğrencilerin platformu kullanmak isteyeceği, maliyetlerin düşeceği ve kampüs içi teslimatı tercih edeceği henüz araştırmayla doğrulanmamıştır. Anket ve görüşme yapılması gerekir.
- Öğrenci doğrulaması dolandırıcılık riskini azaltmayı amaçlar; güvenliği garanti etmez.

### Kullanılan kaynaklar

- ChatGPT sohbet çıktısı: `ödev.pdf`, s. 1–10.
- Gemini sohbet çıktısı: `Kampüs Takas İş Fikri - Google Gemini.html-1.pdf`, s. 1–4 (güncellenmiş, cevap bölümü tam).

### Uygulama görüntüleri

`ekran-goruntuleri` klasöründe ChatGPT çıktısının 10 ve Gemini çıktısının 4 sayfasından oluşturulan PNG görüntüleri bulunur. Bunlar kullanıcının gönderdiği sohbet PDF’lerinin sayfa görüntüleridir; doğrudan tarayıcı ekran görüntüsü olarak sunulmamıştır. Gemini’nin iyileştirilmiş promptu PDF’de daraltılmış göründüğünden tam promptun ayrıca ekran görüntüsü alınması önerilir.

## 2. Hedef kitle

Her iki araçta aynı ilk ve iyileştirilmiş hedef kitle promptları denenmiştir. Sohbetlerde araya giren birinci promptun tekrar denemesi bu karşılaştırmaya dahil edilmemiştir.

| Ölçüt | ChatGPT | Gemini |
| --- | --- | --- |
| İlk prompt: hedef kitle | Üniversite öğrencileri (18–30); kulüpler, personel ve mezunlar ikincil kitle | Üniversite öğrencileri (18–25); lisansüstü öğrenciler, akademisyenler ve personel ikincil kitle |
| İlk prompt: kapsam | Eğitim ürünlerinin yanında elektronik, giyim ve ev eşyası | Eğitim ürünlerinin yanında mobilya, ev aletleri, giyim ve elektronik |
| İlk prompt: örnek profiller | Bir örnek kullanıcı | Üç örnek kullanıcı |
| İyileştirilmiş prompt: gruplar | Yeni öğrenciler, üst sınıflar, bütçesine dikkat edenler | Alt sınıflar, uygulamalı bölüm öğrencileri, üst sınıf ve mezuniyet aşamasındaki öğrenciler |
| İyileştirilmiş prompt: anket | Beş soru, çoğunlukla çoktan seçmeli | Beş soru, açık uçlu ve derecelendirmeli biçimler dahil |
| Kapsama uygunluk | İkinci el ders kitapları ve okul malzemelerine odaklı | İkinci el ders kitapları ve bölüm ekipmanlarına odaklı |

### İlk ve iyileştirilmiş prompt arasındaki fark

İlk prompt genel olduğu için iki araç da ürün ve kullanıcı kapsamını genişletti. İyileştirilmiş promptta üniversite öğrencileri, eğitim malzemeleri, üç kullanıcı grubu, tablo ve beş anket sorusu açıkça belirtildi. İki araç da bu koşulları karşıladı. ChatGPT daha sade ve cevapları sınıflandırmaya elverişli bir anket hazırlarken Gemini teknik malzemelere olan ihtiyacı ve dönemlik harcamaları daha ayrıntılı ele aldı.

### Doğruluk ve tarafsızlık kontrolü

- İlk cevaplarda verilen yaş aralıkları ve kullanıcı davranışları araştırma verileriyle desteklenmedi. Bunlar kesin bilgi olarak kullanılmamalıdır.
- İyileştirilmiş cevaplarda gerçek kullanıcı sayısı veya anket sonucu sunulmadı. ChatGPT grupların doğrulanmadığını açıkça belirtti; Gemini grupları olası olarak niteledi. Gerçek ihtiyaçlar hâlâ doğrulanmamıştır.
- Gemini'nin aynı gün teslimat ve yüksek ürün fiyatları gibi gerekçeleri garanti değil, test edilmesi gereken varsayımlardır.
- ChatGPT'nin üçüncü ve dördüncü sorularına “Kullanmadığım ürün yok” ve “İkinci el satın almadım” gibi seçenekler eklenebilir. Gemini'nin dördüncü sorusu zorluk yaşandığını varsayıyor; “Varsa hangi zorluklarla karşılaştınız?” biçiminde daha tarafsız olur. Harcama sorusunda dönem ve TL birimi netleştirilebilir.
- Kullanıcı grupları birbiriyle örtüşebilir. Örneğin uygulamalı bölümdeki birinci sınıf öğrencisi bütçesine de dikkat ediyor olabilir.

### Kullanılan kaynaklar ve uygulama görüntüleri

- `ChatGPT 2.pdf`: s. 1–2 ilk cevap, s. 4–5 iyileştirilmiş cevap. Sağ kenarda kesilme ve soluk yazı olduğundan öğrencinin gönderdiği tam sohbet metniyle birlikte incelendi.
- `2i - Google Gemini.pdf`: s. 1–2 ilk cevap, s. 4–6 iyileştirilmiş cevap. Promptun bir bölümü daraltılmış görünse de tam metin öğrenci tarafından ayrıca iletildi.
- `ekran-goruntuleri` klasöründe iki PDF'nin 11 sayfa görüntüsü yer alır. Bunlar doğrudan ekran görüntüsü değil, sohbet PDF'lerinden oluşturulmuş sayfa görüntüleridir.

## 3. Platform özellikleri

| Ölçüt | ChatGPT | Gemini |
| --- | --- | --- |
| İlk prompt | 13 önerilen özellik; ders kitapları ve okul malzemeleri kapsamında | Beş genel özellik grubu; benzer platformları örnek alıyor, ürün kapsamını genişletiyor |
| İyileştirilmiş prompt: 1 | İlan oluşturma | Öğrenci doğrulaması ve gizlilik |
| 2 | Güvenli kayıt ve kişisel veri gizliliği | Hızlı ilan ve takas tercihi |
| 3 | Ürün arama ve filtreleme | Kampüs ve kategori filtresi |
| 4 | Takas ve iletişim | Takas teklifi ve onaylama |
| 5 | Şikâyet ve kullanıcı engelleme | Güvenli mesajlaşma ve buluşma notu |
| İlk prototip | Web uygulaması; Flask, SQLite gibi araçlar öneriliyor | Mobil uyumlu web uygulaması veya ortak kod tabanlı mobil istemci |

### İlk ve iyileştirilmiş prompt arasındaki fark

İlk cevaplar genel özellikler sunuyor. ChatGPT önerilen özelliklerin mevcut veya test edilmiş bir sisteme ait olmadığını belirtiyor. Gemini ilk cevapta iş fikrini mevcut benzer platformlarla ilişkilendiriyor. İyileştirilmiş promptla iki araç da beş özelliği önem sırasına koydu, her birinin amacını ve kullanıcıya faydasını belirtti, ilk prototipin kapsamını açıkladı. ChatGPT ilan oluşturmayı birinci sıraya koyarken Gemini güvenli kaydı öne aldı. İki araç da ödeme, kargo ve yapay zekâ önerileri gibi gelişmiş özellikleri sonraya bırakmayı önerdi.

### Doğruluk kontrolü

- Flask BSD-3-Clause lisanslıdır; SQLite kamu malı olarak sunulur. Bu, yazılımın lisans ücreti olmadan kullanılabilmesini destekler, ancak barındırma, bakım ve e-posta hizmetlerinin ücretsiz olacağını göstermez.
- KampüsX ve KampüsRaf'ın kendi sitelerinde öğrenci odaklı takas/paylaşım hizmetleri tanıtılmaktadır. Bu kaynaklar benzer fikirlerin mevcut olduğunu gösterir; kullanıcı sayısı veya güvenlik başarısı bağımsız olarak doğrulanmamıştır. Gemini'nin diğer platform iddiaları doğrulanmış kabul edilmemiştir.
- Üniversite e-postası doğrulaması tek başına aktif öğrenci statüsünü veya güvenli işlemi garanti etmez. Şikâyet, engelleme ve minimum veri toplama önerileri birlikte düşünülmelidir.
- Gemini elektronik ve yurt eşyalarını da eklemiştir. Nihai iş fikrinde yalnızca ders kitapları ve okul malzemeleri kullanılacaktır.
- Önerilen özellikler, sıralama ve düşük maliyet varsayımı gerçek kullanıcı testi veya maliyet hesabıyla doğrulanmış değildir. Henüz çalışan prototip geliştirilmemiştir.

### Kullanılan kaynaklar ve uygulama kayıtları

- ChatGPT: `3..pdf`, s. 1–3. Önceki boş `ChatGPT 3.pdf` yerine bu tam kayıt kullanılmıştır.
- Gemini: `3- Google Gemini.pdf`, s. 1–5. İyileştirilmiş prompt PDF'de daraltılmış görünmektedir; iki araca gönderilecek tam prompt `promptlar.md` dosyasındadır.
- [Flask lisansı](https://flask.palletsprojects.com/en/stable/license/)
- [SQLite telif ve lisans bilgisi](https://www.sqlite.org/copyright.html)
- [KampüsX](https://kampusx.app/)
- [KampüsRaf hakkında](https://www.kampusraf.com/hakkimizda)
- İki PDF'den 8 sayfa görüntüsü oluşturuldu; doğrudan ekran görüntüsü değildir.

## 4. Gelir modeli

| Ölçüt | ChatGPT | Gemini |
| --- | --- | --- |
| İlk prompt | Altı gelir kalemi; komisyon, öne çıkarma, reklam, premium, iş birliği ve sponsorlu içerik | Dört ana gelir grubu; işlem/ödeme, freemium, işletme ve marka iş birlikleri, hizmet komisyonu |
| İyileştirilmiş: model 1 | Satış komisyonu | Ücretsiz temel hizmet + yerel işletme sponsorluğu ve kupon |
| İyileştirilmiş: model 2 | Freemium | Ücretsiz temel hizmet + isteğe bağlı görünürlük/üyelik |
| İyileştirilmiş: model 3 | Reklam ve sponsorluk | Nakitli işlem/ek modül komisyonu |
| Başlangıç tercihi | Freemium: temel hizmet ücretsiz, ücretli öne çıkarma isteğe bağlı | Yerel sponsor ve kupon: öğrenciden zorunlu ücret alınmaz |
| En önemli gelir riski | Ücretli özelliklere talep olmayabilir | Yerel işletmeler reklam vermeyebilir |

### İlk ve iyileştirilmiş prompt farkı

İlk cevaplarda ücret ve komisyon örnekleri ve geniş kapsamlı gelir seçenekleri yer aldı. Gemini dijital not, ev eşyası ve freelance hizmetlerini de önerdi; bunlar iş fikrinin sınırlarını aşıyor. İyileştirilmiş promptta üç modelin avantajı, dezavantajı ve bütçeye etkisi açıkça istendi. Her iki araç da bu yapıyı sağladı ve bir başlangıç modeli seçti. ChatGPT'nin tercihi öğrencilerden isteğe bağlı ücret almayı, Gemini'nin tercihi ise işletmelerden gelir sağlamayı öne çıkarıyor.

### Doğruluk kontrolü

- ChatGPT'nin ilk örneğinde 200 TL × %3 = 6 TL; hesap doğru, ancak 200 TL, %3 ve 10 TL ilan ücreti gerçek piyasa verisi değildir. Gemini'nin %3–5 oranı da doğrulanmış değildir.
- İyileştirilmiş cevaplarda doğrulanmış gelir veya fiyat iddiası bulunmamaktadır. Modelin kârlı olup olmadığı gelir-gider takibi olmadan bilinemez.
- Ücretsiz temel hizmet, öğrenciden platform kullanım ücreti alınmaması anlamına gelir; satın alınan ürünün fiyatının sıfır olması anlamına gelmez.
- Sponsor talebi ve öğrencilerin ek özellikler için ödeme isteği araştırılmalıdır. Ödeme aracılığı ayrıca teknik ve hukuki inceleme gerektirebilir; ilk sürüme dahil edilmemiştir.
- Nihai planda sponsorluk/kupon modeli tercih edildi. İsteğe bağlı ilan öne çıkarma sonraki aşamada araştırılabilir.

### Uygulama kayıtları

ChatGPT: `4.pdf`, s. 1–3. Gemini: `4 - Google Gemini.pdf`, s. 1–5; son kısım PDF'de kesilmiş, öğrencinin gönderdiği tam sohbet metniyle tamamlanmıştır. [Eksik bölümün metin kaydı](ekran-goruntuleri/prompt-04-gemini-metin.md).

## 5. İş planı ve risk analizi

| Ölçüt | ChatGPT | Gemini |
| --- | --- | --- |
| İlk prompt | Dört haftalık plan, örnek 3.500 TL bütçe, üç risk, SWOT ve örnek başarı hedefleri | On iki aylık yol haritası, geniş ürün/hizmet kapsamı, üç risk, örnek büyüme hedefleri |
| İyileştirilmiş: kapsam | Eğitim ürünleri ve tek üniversitede pilot | Eğitim ürünleri, kampüs içi teslim ve ders bazlı arama |
| Üç aylık plan | 1. ay araştırma/tasarım, 2. ay geliştirme/test, 3. ay yayın/tanıtım | 1. ay doğrulama/geliştirme, 2. ay pilot, 3. ay büyüme/iyileştirme |
| Gelir modeli | Öncelik yerel işletme sponsorluğu ve reklam; temel hizmet ücretsiz | İlk kayıtta ücretsiz kullanım ve üç gelir kanalı; tekrar denemede satış komisyonu, öne çıkarma, sponsorluk |
| Risk 1 | Yetersiz öğrenci ilgisi | İlk kayıt: yetersiz ilan; tekrar: aynı |
| Risk 2 | Sahte ilan ve dolandırıcılık | Sahte hesap ve güven sorunu |
| Risk 3 | Gelirin giderleri karşılamaması | İlk kayıt: dönemsel durgunluk; tekrar: platform dışında anlaşma |
| Risk 4 | Teknik sorunlar | İlk kayıt: korsan materyal; tekrar: kitap güncelliği |
| Risk 5 | Kişisel veri güvenliği | İlk kayıt: gelir elde edilememesi; tekrar: dönemsel durgunluk |
| Sayısal bilgiler | Örnek 100 öğrenci, 50 ilan, 20 işlem, %80 memnuniyet | İlk kayıtta tahmini fiyatlar, öğrenci sayıları ve hedefler; tekrar kaydında 30–50 öğrenciyle görüşme önerisi |

### İlk ve iyileştirilmiş prompt farkı

ChatGPT ilk cevapta dört haftalık, Gemini on iki aylık plan önerdi. İyileştirilmiş prompt üç aylık takvim ve beş risk istediği için iki araç da aynı zaman çerçevesinde daha karşılaştırılabilir planlar sundu. ChatGPT teknik sorunlar ve kişisel verileri özellikle vurguladı. Gemini, dönemsel kullanım ve güncel ders kaynağı bulma gibi pazar risklerine daha fazla odaklandı. Gemini tekrar denendiğinde risk sıralaması ve gelir yaklaşımı değişti. Bu durum aynı promptun her denemede aynı cevabı üretmeyebileceğini gösterir; tekrar denemeler ilk karşılaştırmanın yerine geçirilmemiştir.

### Doğruluk kontrolü

- ChatGPT'nin ilk plandaki bütçesi 750 + 1.000 + 0 + 750 + 500 + 500 = 3.500 TL olarak doğru toplanmıştır. Fiyat araştırması yapılmadığından gerçek bütçe değildir.
- 100 öğrenci, 50 ilan, 20 işlem ve %80 memnuniyet gibi hedefler gerçekleşmiş sonuçlar değildir. Gemini'nin ilk iyileştirilmiş cevabındaki dönemlik 1.500–3.000 TL harcama, 15.000 öğrenci, 15–25 TL ilan ücreti, 1.000–2.500 TL reklam bedeli ve diğer rakamlar varsayımsaldır; nihai plan bunları kesin veri olarak kullanmaz.
- Üç aylık süre bir planlama tercihidir. Teknik kapasite ve öğrenci geri bildirimiyle yeniden değerlendirilmelidir.
- Üniversite e-postası, şikâyet sistemi ve ortak alanda buluşma riski azaltmayı amaçlar fakat güvenliği garanti etmez. Kitap baskısı ve ders uyumu ilan üzerinden kontrol edilmelidir.
- Nihai iş planı gerçek anket, kullanıcı testi veya sponsorluk yapılmış gibi sunulmamıştır.

### Uygulama kayıtları

ChatGPT: `düzenlenmiş 5.pdf`, s. 1–6 ilk cevap, s. 6–11 iyileştirilmiş cevap. Gemini: `5- Google Gemini.pdf`, s. 1–4 ilk cevap, s. 4–7 iyileştirilmiş cevap. Ek Gemini denemesi `Kampüs Takas İş Planı - Google Gemini.pdf`, s. 1–5. Son gönderilen ayrı ChatGPT PDF'si tanıtım bölümünde kesildiği için tam olan 11 sayfalık kayıt esas alındı. Görüntülerde kişisel sohbet bağlantıları gizlendi.

## Genel doğrulama sonucu

Prompt koşullarına uygunluk ve aritmetik hesaplar kontrol edildi. Yazılım lisansları için resmi kaynaklar kullanıldı (bkz. 3. bölüm). Talep, kullanıcı davranışı, bütçe, güvenlik başarısı, sponsorluk ve gelir gibi gerçek saha verileri mevcut değildir. Bu nedenle bunlar doğrulanmış gerçekler değil, test edilmesi gereken varsayımlardır. Nihai plan iki aracın önerilerinden seçilen, düzenlenen ve kapsamı daraltılan bir taslaktır.
