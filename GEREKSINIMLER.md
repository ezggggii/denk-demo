# Nizam: Gereksinimler ve Kararlar

Bu dosya, demoda ve rehberde verilen her kararın ve eklenen her özelliğin kaydıdır. Asıl hedef çalışan, satılabilir bir programdır; demo yalnızca ekranları gösterir. "Programa çevir" dendiğinde inşa bu dosyadan başlar. Her demo değişikliğinde bu dosya da güncellenir.

İlgili belgeler:
- Muhasebe Altyapı Rehberi (mevzuat, rakip karşılaştırması, altyapı, yol haritası, araştırma kuyruğu): https://claude.ai/artifact/KcSY1ErR68HxGMHW7JiHuC
- Ürün tanımı: https://claude.ai/artifact/LGxEPcBftmUT4vLCshfXS7
- Rakip araştırması panosu: https://claude.ai/artifact/H8rWdw6jFCH3TCStipWjpL
- Canlı demo: https://darling-unicorn-dc9e45.netlify.app

## 1. Kararlar (tarih sırasıyla)

| Tarih | Karar |
| --- | --- |
| 2026-11-28 | Ana ürün bilgisayara kurulan masaüstü programı. WhatsApp ve mobil yalnızca ek belge kanalı. |
| 2026-11-28 | Arayüz Logo, Paraşüt, Luca gibi alışılmış programlardan çok sapmayacak. Menü isimleri tanıdık kalacak (Faturalar, Cari Hesaplar, Kasa ve Banka, Stok, Raporlar). |
| 2026-11-28 | Program kolay olacak ama basit olmayacak: her şeyi sunacak, karışık olmayacak. Ayrıntılar ekran içi sekmelerde durur. |
| 2026-11-28 | Arayüz varsayılan açık (beyaz). Koyu mod yalnızca kullanıcı düğmeye basınca, seçim hatırlanır. |
| 2026-11-28 | Vergi ve yasal doğruluk en yüksek öncelik. Hiçbir oran, sınır veya kod koda gömülmez; yürürlük tarihli kural tablolarında durur. |
| 2026-11-28 | Önce yapay zekâsız, mevzuata uygun defter çekirdeği; AI bunun üstünde öneri katmanı. AI hiçbir kaydı onaysız kesinleştirmez (mali müşavirin verdiği limit içindeki otomatik onay hariç). |
| 2026-11-28 | Mihsap'ın listelediği 70 özelliğin ve 3 hesaplayıcının tamamı programda olacak (bkz. bölüm 4). |
| 2026-11-28 | Fiyatlandırma en sona bırakıldı. |
| 2026-11-28 | Asıl hedef çalışan program; demo bir ara adım. |
| 2026-11-29 | Programın kodu ayrı repoda: ezggggii/nizam. Demo bu repoda kalır. |
| 2026-11-29 | Teknoloji: her katmanda TypeScript; masaüstü Tauri; bilgisayarda SQLite, bulutta PostgreSQL. |
| 2026-11-29 | Ürün adı şimdilik **Nizam** (eski çalışma adı Mizan). Ad sonra değişebilir; kodda tek bir sabitten okunur. Aday listesi: Denkay, Sayman, Çetele, Hazinedar, Defteray. Elenenler: Defterdar (aynı adlı şirket aracı), Katip (Katip 2005 ön muhasebe programı), Kese (eKese). Kesinleşmeden TÜRKPATENT sorgusu yapılacak. |
| 2026-11-29 | Mali müşavir kontrolü: kapsamlı resmî inceleme bir kez, altyapı ve arayüz bitince yapılır. Süreç içinde kullanıcının tanıdığı muhasebecilere takılınan noktalar sorulur. Kurallar resmî kaynaktan (Resmî Gazete, GİB) alınır ve kaynağı yazılır; Resmî Gazete ve GİB duyuruları otomatik takip edilir; e-Fatura GİB doğrulama dosyalarıyla otomatik kontrol edilir. Sistem şüpheli kuralları işaretler, insan onaylar. |
| 2026-11-29 | Öncelik: program kendi amacını ve her hizmetini bilmeli. Kodda bilgi katmanı (src/bilgi): amaç, normal programın işleri, farklarımız, hedefler, ilkeler, her hizmet için amaç / kim ne için kullanır / otomasyon / yapay zekâ rolü / kurallar / mevzuat / strateji. Asistan cevaplarını buradan üretir. Yeni özellik önce kataloğa yazılır. Okunur hali: ezggggii/nizam docs/HIZMETLER.md |
| 2026-11-29 | Rehberdeki yasal çerçeve, kaynaklar, referans veriler, araştırma kuyruğu ve rakip karşılaştırması programın bilgi katmanına bağlandı (ezggggii/nizam src/bilgi). Rakiplerde olup eksik kalan temel modüller eklendi: çek ve senet, teklif-sipariş-irsaliye, kredi kartı ve POS, demirbaş ve amortisman, enflasyon düzeltmesi, stopaj ve muhtasar, vergi takvimi, beyanname hazırlığı, Excel aktarımı, klavye kısayolları. İlke: rakiplerin yaptığı her iş ve fazlası; hiçbir yasal eksik yok. |
| 2026-11-29 | Mihsap sitesinin tamamı tarandı (Tüm Özellikler 70 + 3 hesaplayıcı, fiyat tablosu 20, ana sayfa, entegrasyonlar, DBS rehberi, API, SSS 48 soru). Sitedeki "100+" iddiası entegrasyon sayısı içindir. Her madde nizam src/bilgi/rakipler.ts içinde bir hizmete bağlı. Eklenenler: geliştirici API (belge → JSON, OCR, banka ekstresi PDF okuma), ücretsiz deneme ve web demosu, destek merkezi, beyanname kapsamı (KDV, MUHSGK, geçici, yıllık gelir/kurumlar, damga, ÖTV IV, GEKAP), DBS defter türleri ve toplu aktarım, AI Onay istisnaları (demirbaş, yatırım, özel kalem), güvenlik standartları (TLS 1.3, AES-256, OWASP ASVS L2), dağıtım (Windows, Mac, iOS, Android, AppGallery), 23 e-belge sağlayıcısı ve 7 banka entegrasyon hedefi. Fark: Mihsap 2-5 yıl arşivliyor, biz yasal 10 yıl. İş fikri: banka pazar yeri ortaklığı (Mihsap QNB Dijital Köprü'de). |
| 2026-11-29 | Altyapıya defter çekirdeğiyle başlandı (Faz 1): para, hesap planı, kural tablosu, yevmiye, ters kayıt, dönem kilidi, denetim izi, mizan. |
| 2026-11-30 | Faz 1 tamamlandı. Yerel veritabanı SQLite (Node'un yerleşik modülü, ek bağımlılık yok); defter kuralları veritabanında da korunur (fiş silinmez/değişmez, dengesiz fiş yarım kalmaz, numara atlamaz). Firma kartı: VKN/TCKN kontrolü, hukuki yapıya göre yasal defter türü (şirketler bilanço, serbest meslek kazanç defteri, çiftçi işletme), e-Defter şartları, bilanço sınırı uyarısı. Cari: 120/320 altında otomatik alt hesap, aynı vergi numarasıyla ikinci cari yok, bakiye ve ekstre defterden, silme yok pasife alma var. Kasa/banka: IBAN zorunlu, döviz hesabı (her satırda döviz tutarı ve kur, TL tutarı kurla tutmalı), hesap ve yıl bazında atlamayan tahsil/tediye serileri, kasa eksiye düşmez. Eklenen hizmet: işletme defteri ve serbest meslek kazanç defteri (Faz 2). Eklenen araştırma: VUK 177 hizmet ve karma sınırları (madde 14); doğrulanana kadar program hizmet işletmelerinde sınır tahmini yapmaz. |
| 2026-12-01 | Döviz kurları canlı alınır (kullanıcı isteği): TCMB günlük bülteni internetten çekilir, her bülten saklanır, internet yokken saklı kurla çalışılır. İşlem kuru işlem gününden önceki son bültenden, varsayılan döviz alış; bülten numarası fişe yazılır. Doğru kur henüz yayımlanmadıysa eski kura düşülmez. Hangi gün ve hangi kurun kullanılacağı araştırma 15 ile kesinleşecek. |
| 2026-12-01 | Gece çalışmasıyla Faz 2-5 tamamlandı (ezggggii/nizam): fatura ve e-belge (UBL-TR, entegratör arayüzü, tevkifat, e-SMM), banka (hareket, virman, çek-senet, kredi kartı, döviz değerlemesi), stok ve teklif-sipariş-irsaliye, vergi (KDV, muhtasar, Ba-Bs, takvim, gecikme zammı, geçici vergi, yıllık beyan taslağı, asgari kurumlar vergisi), sabit kıymet ve amortisman, enflasyon düzeltmesi (2025-2027 uygulanmıyor), mali tablolar ve dijital denetim, belge arşivi (en uzun yasal saklama süresi), asistan ve uyarılar, mali müşavir paneli ve talepler, Luca/Zirve/Logo/Mikro/ETA aktarımı, e-Defter (XBRL GL taslağı, ön kontrol, berat takvimi), bordro (brütten nete, işveren maliyeti, muhasebe kaydı), yerel geliştirici API'si, deneme verisi ve abonelik iskeleti. Kuşkulu her nokta "muhasebeciye sorulacaklar" listesinde (nizam docs/SORULACAKLAR.md). |
| 2026-12-03 | Kullanıcı onayıyla: gece kodu ana kopyaya eklendi; asistan resmî Anthropic SDK'sıyla Claude'a bağlandı (anahtar koda yazılmaz, işletme sahibinin onayı ve kişisel veri maskeleme kilit olarak kalır); masaüstü programın (Tauri) ilk ekranları başladı: Ana Sayfa, Cari Hesaplar, Belgeler, Kasa ve Banka, Mizan, Asistan paneli. Ekranlar iş kurallarını yeniden yazmaz, yerel motordan (yalnız 127.0.0.1, oturum belirteci) okur. |
| 2026-12-03 | KVKK düzeltmesi: 2024 KVKK 9. madde değişikliğinden sonra yurt dışındaki yapay zekâya sürekli veri aktarımında açık rıza tek başına yetmiyor; standart sözleşme ve Kurum'a bildirim gerekiyor. Satışa çıkmadan KVKK avukatıyla aydınlatma metni, standart sözleşme ve kullanıcı veri işleme sözleşmesi hazırlanacak; o zamana kadar veri gönderimi kapalı. Bulut sunucusu Türkiye'de olacak. |
| 2026-12-03 | Önerilen sıralar (kullanıcıya sunuldu): belge kanallarında önce e-posta, sonra WhatsApp; yazar kasada önce Z raporu fotoğrafı; bordroda SGK bildirgesi ve teşvikler muhasebeci incelemesinden sonra; API internete kapalı; veritabanı şifrelemesi (SQLCipher) masaüstüyle birlikte; ürün adı ve alan adı TÜRKPATENT sorgusundan sonra. |
| 2026-12-03 | Stok çıkış günü: program şu an fatura gününde düşüyor; doğrusunun teslim (irsaliye) günü olduğu düşünülüyor, muhasebeci onayıyla değişecek. Asgari kurumlar vergisinde kanunun izin verdiği indirimler ve geçici vergi mahsubunun ayrı işaretle tutulması da düzeltilecek. |

## 2. Mimari ilkeler (programa çevirirken uyulacak)

1. Tek, çift taraflı yevmiye defteri. Her belge bir fiş üretir, borç = alacak değilse kayıt reddedilir.
2. Kesinleşmiş kayıt silinmez; ters kayıtla düzeltilir. Çöp kutusu yalnızca taslaklar içindir.
3. Dönem kilidi: ay, beyanname ve e-Defter beratı sonrası kilit; açmak yalnızca mali müşavir rolüyle ve gerekçeyle.
4. Para tutarı kuruş cinsinden tam sayı veya decimal; kayan nokta yok. Yuvarlama kuralı UBL-TR'ye göre sabit.
5. Dövizli kayıtta işlem günü TCMB kuru ve TL karşılığı saklanır; dönem sonu değerleme ayrı fiş.
6. Kural motoru: KDV, tevkifat, stopaj, had ve tutarlar, gider kısıtlamaları yürürlük tarihli tablolardan okunur.
7. Denetim izi: kim, ne zaman, neyi; AI önerisi mi elle mi; güven skoru. Kayıtlar zincirleme hash ile bağlı.
8. Roller: işletme sahibi, çalışan (kasiyer vb.), mali müşavir, salt okunur. Kullanıcı sayısı sınırsız.
9. KVKK: kişisel veriler şifreli, sunucular Türkiye'de, AI'a giden veride gereksiz kişisel bilgi maskelenir.
10. Yedek: saatlik yerel, gecelik bulut, 10 yıl saklama, aylık geri yükleme testi.
11. Masaüstü çevrimdışı çalışır (yerel veritabanı), bulutla eşitlenir. Belge numarası ve yevmiye sırası bulutta kesinleşir.
12. e-Belge gönderimi tek bir entegratör adaptöründen geçer; tekrar denenebilir, çift gönderim olmaz. Birden fazla entegratörden fatura çekilebilir.
13. Program ve kural tabloları ayrı güncellenir.
14. İlk yayından önce mali müşavir kapsamlı inceleme yapar; sonraki her sürüm, onun hazırladığı örnek işlem setinden kuruşu kuruşuna geçmeden yayına çıkmaz.

## 3. Ekranlar ve özellikler (demodaki karşılığıyla)

### Ana Sayfa
- Aylık satış, gider, tahsil edilecek, tahmini KDV kartları
- Asistanın soruları (emin olamadığı kayıtlar)
- Geciken tahsilat ve hatırlatma taslağı
- Son işlemler, 30 günlük nakit tahmini

### Faturalar
- Satış ve alış faturaları tek listede, e-Fatura / e-Arşiv
- Yeni fatura formu (F2), asistanın doldurduğu alanlar mor
- Fatura detaylarını düzenleme

### Giderler ve Fişler
- Belge yükle: fiş, fatura, Z raporu, dekont, ekstre; JPG, PNG, PDF, XML, HTML, Excel; belge türünü otomatik tanıma
- Belge gönderme yolları: QR kodla telefondan, özel belge e-postası, WhatsApp, izlenen klasör, gece e-Fatura çekimi
- Onay bekleyen: fişler dahil toplu onay, mükerrer belge uyarısı (aynı VKN + belge no), kullandıkça öğrenen öneriler
- İşlem durumu: okunan, okunamayan, kanal bazında sayılar
- Diğer belgeler: sözleşme, bildirge, levha; asistan özeti; müşavirle paylaşım
- Şablonlar: akaryakıt (binek araç gider kısıtlaması), mutfak malzemesi, kira (stopaj), faturalar
- Çöp kutusu: yalnız taslaklar, geri alma

### Cari Hesaplar
- Müşteri / tedarikçi, bakiye, ekstre, Excel'den içe aktarma

### Kasa ve Banka
- Hareketler: ekstre veya açık bankacılık, otomatik eşleştirme, toplu muhasebeleştirme, kayıt gerektirmeyenleri yok sayma
- Banka masrafı / komisyonu ana tutardan ayrı satır
- Virmanlar: iki ucu eşleştirme, dövizli virmanda TCMB kuru ve kur farkı
- Kurallar: banka açıklamasına göre hesap eşleştirme
- Hesaplar: fiş serisi ve numara yönetimi, döviz hesapları

### Kasa ve Banka (ek, rakiplerden)
- Çek ve senet: portföy, ciro, tahsil, karşılıksız; vade hatırlatma
- Kredi kartı ve POS: ekstre, komisyon ayrımı

### Faturalar (ek, rakiplerden)
- Teklif, sipariş, irsaliye ve fatura döngüsü tek tıkla; e-İrsaliye; faturası kesilmemiş irsaliyeye 5. gün uyarısı

### Muhasebe (ek, rakiplerden)
- Demirbaş ve amortisman, enflasyon düzeltmesi
- Stopaj ve muhtasar listesi, vergi takvimi, beyanname hazırlığı
- Excel içe ve dışa aktarım her listede, klavye kısayolları (F2), VKN ile otomatik cari

### Stok
- Ürün, birim, mevcut, kritik seviye; satış faturasıyla stok düşümü; gelen e-faturadan stok girişi

### Personel ve Bordro
- Brütten nete ve netten brüte, asgari ücret gelir ve damga vergisi istisnası, yılbaşından bu yana matrah (dilim geçişi), eksik gün, nakit yemek bedeli
- İşveren maliyeti, Hazine indirimi (şartlı), muhasebe kaydı (770 / 335 / 360 / 361), muhtasara otomatik aktarım
- Sonraki aşama: SGK aylık bildirgesi (e-Bildirge) ve işveren teşvikleri

### Raporlar
- Gelir-gider grafiği, KDV özeti
- Dijital denetim: sıra no atlaması, alış-satış ve KDV oranı kontrolü, tevkifat kontrolü, 7 gün fatura süresi, mükerrer belge
- Dönem kontrol: dönem kilit durumu
- Muhasebe: gelir tablosu, bilanço, mizan, yevmiye ve kebir
- Vergi: KDV indirim listesi, tevkifatlı satışlar, Ba-Bs özeti, fatura bilgileri listesi
- Cari, stok, nakit: yaşlandırma, ürün bazında satış, nakit akış
- Kontrol: AI onay raporu, belge ve banka istatistikleri, denetim kayıtları
- Hesaplayıcılar: gelir vergisi, finansman gider kısıtlaması, binek otomobil gider kısıtlaması

### Vergi ve Beyanname
- KDV, muhtasar ve prim hizmet, Ba-Bs, geçici vergi, yıllık gelir/kurumlar beyan taslakları; son günler resmî tatile göre kayar
- Asgari kurumlar vergisi karşılaştırması, kanunen kabul edilmeyen giderler, gecikme zammı ve pişmanlık hesabı, enflasyon düzeltmesi şartı
- e-Defter: dönem kilidi ve dengeli mizan ön kontrolü, berat son günleri; gönderim mali mühürle

### e-Belgeler
- Gönderilen / gelen, kontör
- Gelen faturaları toplu kabul, satırları stok kartlarıyla eşleştirip stoğa işleme, yeni stok kartı önerisi
- Otomatik çekim: her gece, son 10 gün, GİB portalı e-Arşiv dahil
- Entegratör bağlantıları: e-Fatura, e-Arşiv, e-İrsaliye, e-SMM, e-Müstahsil; birden fazla entegratör

### Mali Müşavirim (işletme tarafı)
- Müşavirin istedikleri, aktarım durumu, mesaj

### Müşavir Paneli (mali müşavir tarafı)
- Mükellefler: sınırsız mükellef, Excel'den toplu ekleme, muhasebe programından senkronizasyon, TÜRMOB KPS ile güncelleme, toplu rapor
- Dönem kontrol: mükellef × ay durum tablosu
- Aktarım: Luca, Zirve, Logo, Mikro, ETA, Defter Beyan Sistemi; aynı günün faturalarını tek fiş; hesap planı çakışma kontrolü; yeniden aktarım
- AI onay ayarları: mükellef bazında alış / satış limiti, anormallik kontrolü
- Ofis: çalışanlar ve mükellef ataması, şube, belge kanalı istatistikleri

### Ayarlar
- Firma: VKN ile otomatik doldurma (GİB / TÜRMOB KPS), NACE kodu, defter türü, e-belge durumu
- Şubeler, Kullanıcılar ve roller, Varsayılan hesaplar (Tekdüzen Hesap Planı)
- Asistan yetkileri: otomatik kayıt eşiği, limitli otomatik onay, süre ve mevzuat uyarıları
- Güvenlik: şifreleme, Türkiye'de sunucu, yedek, geri yükleme testi, güvenlik testi, KVKK, iki adımlı giriş, denetim kayıtları
- Bağlantılar: entegratör, banka, muhasebe programı, DBS, API anahtarı, MCP, Excel
- Uygulamalar: Nizam Cep (iOS, Android), web, masaüstü; bağlı cihazlar
- Abonelik: plan, kontör, yenileme (fiyat sonra)

### Genel
- Geliştirici API'si: belge yükle → muhasebe verisi JSON, fiş/fatura OCR, banka ekstresi PDF okuma
- Ücretsiz deneme ve web sitesinde belge okutma demosu
- Destek ve yardım merkezi (asistan önce cevaplar, çözemezse destek kaydı)
- Başlıkta bildirim zili ve Bildirimler ekranı (aktarım, e-fatura, belge, süre, mevzuat, ürün)
- Asistan paneli: veriyle sohbet, rapor, fatura kesme, hatırlatma, mevzuat, ürün yardımı ("nasıl" soruları)

## 4. Mihsap özellik eşlemesi

Mihsap'ın 70 özelliği ve 3 hesaplayıcısının her birinin demodaki yeri ve programa giriş fazı rehberin "Mihsap karşılaştırması" sekmesinde: https://claude.ai/artifact/KcSY1ErR68HxGMHW7JiHuC#b0797923-0656

## 5. Mevzuattan gelen zorunluluklar (özet, ayrıntı rehberde)

- Fatura teslimden itibaren 7 gün içinde; irsaliyesi olup faturası olmayan teslim için uyarı
- 2026 fatura düzenleme sınırı 12.000 TL; doğrudan gider sınırı 12.000 TL; şüpheli alacak 25.000 TL
- Bilanço esası sınırları (2026): alış 2.500.000 TL, satış 3.500.000 TL
- Saklama: VUK 5 yıl, TTK ve SGK 10 yıl
- e-Fatura / e-Arşiv: kâğıt fatura modülü yok; 01.01.2027 e-belge genişlemesi teyit edilecek
- e-İrsaliye, NACE'ye göre KDV oranı kontrolü ve 555 kodu, UBL-TR 1.2.1 güncellemeleri
- e-Defter berat takvimi ve süre uzatmaları, Defter Beyan Sistemi geçişleri
- KDV tevkifat tablosu (güncel metinle teyit edilecek)

Tüm rakamlar ikincil kaynaktan; programa girmeden önce resmî metinle ve bir SMMM ile doğrulanacak (rehberdeki araştırma kuyruğu).

## 6. Açık konular

- Fiyat modeli (en sona bırakıldı)
- Mali müşavir tarafının ilk sürümdeki kapsamı
- Bordronun SGK bildirgesi ve teşvik kapsamı (öneri: muhasebeci incelemesinden sonra)
- Seçilecek özel entegratör (öneri: 3 entegratör fiyat ve teknik karşılaştırması)
- KVKK yurt dışı aktarım dayanağı (avukat), bulut sağlayıcısı (Türkiye'de)
- Mali mühür ve e-Defter yazılımı için GİB şartları (araştırma 29)
- Muhasebeciye sorulacak 17 madde: nizam docs/SORULACAKLAR.md
- Kalıcı ürün adı ("Nizam" şimdilik; TÜRKPATENT ve alan adı kontrolü bekliyor)
- Final inceleme için SMMM ve örnek işlem seti (altyapı ve arayüz bitince); erken danışma kullanıcının tanıdığı muhasebecilerle
