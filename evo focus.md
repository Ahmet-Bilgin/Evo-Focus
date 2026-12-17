# Odak Bahçesi: Fonksiyon Listesi, Kararlar ve Başlangıç Planı

## Context
Çalışmaya başlamayı ve odakta kalmayı kolaylaştıran bir **verimlilik uygulaması** yapıyoruz. Asıl amaç insanların çalışmasına yardım etmek. Bahçe ve bitkiler bu amaca hizmet eden **motivasyon katmanı**: çalıştıkça bahçe büyüyor, her bitki bir derse, projeye ya da sınava bağlı, çaprazlama sayesinde herkesin bahçesi kendine özgü oluyor.

Proje klasörü (`C:\Users\ahmet\Desktop\Focus`) şu an boş.

- **Teknoloji kararları:** platform, dil ve araçlar aşama aşama verilecek. Bu planda teknoloji seçimi yok.
- **Etiketler:**
  - `[Fikir 1/2/3]` ekibin kendi fikirleri
  - `[Karar]` ekibin verdiği kararlar
  - `[Öneri]` ekibin kabul veya reddine bırakılmış teklifler
- **Plan durumu:** kararlar (§2), MVP listesi (§5) ve iş bölümü (§7) kesinleşti. Açık konu yok.

---

## 1. Ürün tanımı (taslak)
- **Çözülen problemler:**
  1. Çalışmaya başlayamamak
  2. Odakta kalamamak
  3. Emeğin ve ilerlemenin görünmemesi
  4. Uzun vadede motivasyonun düşmesi
- **Yaklaşım:**
  - Zorunlu planlama ve yerleşme aşaması başlamayı kolaylaştırır.
  - Odak ekranı oturumu sürdürür.
  - Bahçe ve istatistikler emeği görünür kılar.
  - Bitki koleksiyonu ve çaprazlama uzun vadeli motivasyonu taşır.
- **Temel ilke `[Öneri]`:** bahçedeki her ilerleme **yalnızca odak süresinden** gelir. Bahçeyle uğraşmak kısa kalmalı ve mola süresine sığmalı.

---

## 2. Alınan kararlar

| # | Konu | Karar |
|---|---|---|
| K1 | Büyüme modeli | Bitki **birden fazla oturum boyunca birikimli** büyür. Aynı ders, proje ya da sınava defalarca çalışılacağı için bitki o çalışma alanıyla birlikte büyür. |
| K2 | Çalışma alanı türleri | Oturumlar yalnızca derse değil, **Ders / Proje / Sınav** gibi türlere de bağlanabilir. Her türün bitki tarzı farklıdır. |
| K3 | Yarım bırakılan oturum | Geri sayım ve Pomodoro'da oturum yarım bırakılırsa çiçek **solar**. Toparlanması için kullanıcının yarım kalan oturumun **kalan süresini** tekrar çalışması gerekir. **Kronometrede ceza yoktur.** |
| K4 | Uygulamadan çıkış | **Zorla durdurma yok.** Kullanıcı oturum sırasında telefonunu kullanabilir, uygulamadan çıkmak oturumu bozmaz. Oturum yalnızca kullanıcı kendisi bitirir ya da iptal ederse yarım sayılır. |
| K5 | Çalışma alanı-bitki eşleşmesi | **Kullanıcı seçer.** |
| K6 | Oturum öncesi aşama | **Zorunlu.** Kullanıcı ayrıntılı planlama yapmasa bile her oturumdan önce bir **yerleşme süreci** vardır. Yerleşme süreci: **ortam kontrol listesi** ve **tek cümlelik niyet**. |
| K7 | MVP kapsamı | MVP **temel fonksiyonlarla** başlar. |
| K8 | Zamanlayıcı modları | MVP'de **geri sayım, Pomodoro ve kronometre** olur. |
| K9 | Ödül kuralı | **Her modda ödül, çalışılan süreye göre** verilir. Yarım kalan oturumda da çalışılan dakikalar bitkiyi büyütür. |
| K10 | Çalışma alanı türleri | İlk etapta **Ders / Proje / Sınav**. Yeni türler sonraki aşamada eklenir. |
| K11 | Pomodoro'da yerleşme | **İlk blokta zorunlu**, sonraki bloklarda isteğe bağlı. |
| K12 | Süre dolmadan "Bitir" | Sürenin **%80'i** dolduysa ceza yoktur (erken bitirme), altındaysa yarım sayılır ve çiçek solar. |
| K13 | MVP'ye giren ek fonksiyonlar | C1 (yansıtma), D5 (çaprazlama), D6 (koleksiyon), E2 (seri) |
| K14 | İş bölümü yöntemi | **Alan sahipliği ve adım bazlı dağılım birlikte:** her alanın bir sahibi olur, başlangıç planının her adımının sorumlusu ve çıktısı belirlenir. |
| K15 | Tempo | **Tarihsiz, adım adım:** bir adımın çıktısı tamamlanınca bir sonrakine geçilir. |
| K16 | Araştırma | Her alan kendi araştırmasını yapar, kullanıcı görüşmeleri ortak yapılır. |
| K17 | Prototip testi | Hep birlikte. |
| K18 | Teknoloji kararı | Hep birlikte, öncesinde her alan kendi en zor parçasını kısa bir denemeyle sınar. |
| K19 | B5 kilit ekranında kalan süre | **MVP'ye girer.** |
| K20 | Erken bitirme oranı ve MVP listesi | Kesinleşti: oran **%80** (K12), MVP listesi §5'te. |
| K21 | MVP'de çalışma alanı türü | MVP'de **yalnızca Ders** türü olur. Proje ve Sınav MVP sonrasında eklenir. |

---

## 3. Fonksiyon listesi
(Kararlara göre güncellendi. Değişen maddeler **[güncellendi]** ile işaretli.)

### A. Planlama ve başlama
- A1. **[güncellendi]** Çalışma alanı oluşturma: tür (Ders / Proje / Sınav), ad, renk ve **kullanıcının seçtiği bitki**. MVP'de yalnızca Ders türü. `[Fikir 2]` `[Karar K2, K5, K21]`
- A2. **[güncellendi]** Oturum öncesi aşama (zorunlu) `[Fikir 1]` `[Karar K6]`
  - **Planlama ritüeli:** çalışma alanı → bu oturumda neyi bitireceğim → ilk küçük adım → süre → dikkat dağıtıcı kontrol listesi
  - **Yerleşme süreci:** planlama yapılmasa bile her oturumdan önce uygulanır. İçeriği: ortam kontrol listesi (telefon sessiz, masa hazır, su yanında vb.) ve tek cümlelik niyet ("bu oturumda şunu yapacağım"). `[Karar K6]`
  - Sonunda tohum kazanılır ya da mevcut bitki sulanır.
- A3. **[güncellendi]** Hızlı başlat: ayrıntılı planlamayı atlar, **yerleşme sürecini atlamaz** `[Öneri]`
- A4. "Başlayamıyorum" modu: 5 dakikalık mini oturum, ardından devam etme teklifi `[Öneri]`
- A5. Günlük/haftalık hedef (dakika veya oturum sayısı) `[Öneri]`
- A6. Görev listesi ve görevi oturuma bağlama `[Öneri]`
- A7. İleri tarihe oturum planlama ve hatırlatma `[Öneri]`

### B. Odak oturumu
- B1. **[güncellendi]** Zamanlayıcı modları: geri sayım, Pomodoro, kronometre `[Fikir 3]` `[Karar K8]`
- B2. Hazır süreler ve özel süre
- B3. **Odak ekranı:** tam ekran, şık tasarım, ekran açık kalır, masada yanında durabilecek yatay/minimal/karanlık mod `[Fikir 3]`
- B4. Bitkinin oturum boyunca canlı büyümesi (animasyonlu) `[Fikir 2-3]`
- B5. Kilit ekranında ve bildirimde kalan süre `[Öneri]`
- B6. **[güncellendi]** Oturum arka planda devam eder: kullanıcı telefonunu kullanabilir, uygulamadan çıkmak oturumu bozmaz ya da durdurmaz `[Karar K4]`
- B7. Aklına takılanı not et (dikkat dağıtıcı düşünceyi bir kenara yazıp devam etmek) `[Öneri]`
- B8. Ortam sesleri: yağmur, orman, beyaz gürültü `[Öneri]`
- B9. Duraklatma, erken bitirme, iptal kuralları
- B10. Mola ekranı ve mola önerileri (esneme, su içme) `[Öneri]`

### C. Oturum sonu
- C1. Kısa yansıtma: hedefe ulaştım mı (evet / kısmen / hayır), odak puanı, not `[Öneri]`
- C2. **[güncellendi]** Ödül: çalışılan süreye göre büyüme puanı ve bitkinin aşama atlaması. Her modda, yarım kalan oturumda da geçerlidir. `[Karar K9]`
- C3. Sonraki adım: mola başlat, yeni oturum planla ya da bitir

### D. Bahçe (motivasyon katmanı)
- D1. Bahçeyi yukarıdan görme, bitkileri yerleştirme ve taşıma
- D2. **[güncellendi]** Tür bazlı bitki tarzları: Ders, Proje ve Sınav bitkileri farklı görünür. Her bitki elementel ya da konuya özel tasarımlı ve animasyonludur. `[Fikir 2]` `[Karar K2]`
- D3. **[güncellendi]** Birikimli büyüme aşamaları: tohum → filiz → genç → olgun → çiçekli. O çalışma alanındaki toplam odak süresiyle ilerler. `[Karar K1]`
- D4. Bitkiye dokununca o çalışma alanının özeti, yani bahçe = çalışma geçmişinin görsel hâli `[Öneri]`
- D5. Çaprazlama: iki bitkiden yeni ve benzersiz bitki. Süresi gerçek saatle değil **odak süresiyle** ilerler. `[Öneri]`
- D6. Koleksiyon/ansiklopedi: keşfedilen ve henüz keşfedilmemiş türler
- D7. **[güncellendi]** Solma: geri sayım veya Pomodoro oturumu yarım bırakılırsa çiçek solar. Kalan süre kadar tekrar çalışılınca toparlanır. Bitkinin üzerinde "toparlanmak için X dk" göstergesi bulunur. Kronometrede solma olmaz. `[Karar K3]`

### E. İlerleme ve istatistik
- E1. Günlük/haftalık/aylık çalışma süresi, çalışma alanı bazında dağılım
- E2. Seri (streak) ve seri dondurma hakkı `[Öneri]`
- E3. Hedef ilerlemesi
- E4. Oturum tamamlama oranı, en verimli saatler `[Öneri]`
- E5. Haftalık özet ve haftalık yansıtma `[Öneri]`
- E6. Oturum geçmişi, unutulan oturumu elle ekleme `[Öneri]`

### F. Hatırlatma ve alışkanlık
- F1. Planlanan oturum hatırlatıcıları
- F2. Alışılan çalışma saatinde nazik hatırlatma `[Öneri]`
- F3. "Serin tehlikede" ve "bitkin solgun, toparlamak için X dk" bildirimleri `[Öneri]`
- F4. Ana ekran widget'ı (bahçe veya bugünkü ilerleme) `[Öneri]`

### G. Hesap ve ayarlar
- G1. Onboarding: amaç sorusu, ilk çalışma alanları, ilk tohum, bildirim izni
- G2. Profil, dil, tema, ses ve bildirim tercihleri
- G3. Yedekleme ve cihazlar arası senkronizasyon
- G4. Veri dışa aktarma `[Öneri]`

### H. Sosyal (ileri aşama) `[Öneri]`
- H1. Arkadaş ekleme ve arkadaşın bahçesini ziyaret etme
- H2. Birlikte çalışma odası (aynı anda odak)
- H3. Ortak hedef, ortak bitki

---

## 4. Oturum kuralları özeti (modlara göre)

| | Geri sayım | Pomodoro | Kronometre |
|---|---|---|---|
| Yerleşme süreci (kontrol listesi + niyet) | Zorunlu | İlk blokta zorunlu, sonrakilerde isteğe bağlı | Zorunlu |
| Hedef süre | Var | Blok başına var | Yok |
| Ödül | Çalışılan süreye göre | Çalışılan süreye göre | Çalışılan süreye göre |
| Süre dolmadan bitirince (sürenin %80'i ve üstü) | Ceza yok | Ceza yok | — |
| Süre dolmadan bitirince (sürenin %80'inin altı) | Çiçek solar, kalan süre çalışılınca toparlanır | Çiçek solar, bloğun kalan süresi çalışılınca toparlanır | Ceza yok |
| Uygulamadan çıkmak | Oturumu bozmaz | Oturumu bozmaz | Oturumu bozmaz |

---

## 5. MVP fonksiyon listesi (kesinleşti)
44 fonksiyonun 36'sı MVP'de, 8'i MVP sonrasında.

| Grup | MVP'de | MVP sonrası |
|---|---|---|
| A. Planlama ve başlama | A1 (yalnızca Ders), A2, A3, A4, A5, A6, A7 | — |
| B. Odak oturumu | B1, B2, B3, B4, B5, B6, B9, B10 | B7 aklına takılanı not et, B8 ortam sesleri |
| C. Oturum sonu | C1, C2, C3 | — |
| D. Bahçe | D1, D2, D3, D4, D5, D6, D7 | — |
| E. İlerleme ve istatistik | E1, E2, E3, E4, E5, E6 | — |
| F. Hatırlatma ve alışkanlık | F1, F3, F4 | F2 nazik hatırlatma |
| G. Hesap ve ayarlar | G1, G2 | G3 yedekleme/senkron, G4 veri dışa aktarma |
| H. Sosyal | — | H1, H2, H3 |

MVP sonrasına kalan bir başka şey de Proje ve Sınav çalışma alanı türleri (K21).

---

## 6. Nereden başlamalıyız (sırayla)
1. **Ürün tanımını netleştirmek:** tek cümlelik vizyon, hedef kullanıcı, çözülen problemler (§1).
2. **Fonksiyon listesini ekipçe elemek:** MVP / Sonra / Hayır işaretlemek ve erken bitirme oranını belirlemek (tamamlandı, §5 ve K12).
3. **Rakip ve kullanıcı araştırması:**
   - Forest, Focus Plant, Flora ve benzerlerinin incelenmesi
   - Hedef kullanıcılardan 5-10 kişiyle görüşme
4. **Kullanıcı yolculuğunu yazmak:** ilk açılış → ilk oturum → ilk gün → ilk hafta.
5. **Ekranları çizmek:** önce kâğıtta wireframe, sonra tıklanabilir prototip.
6. **Prototipi test etmek:** 5 kişiye ana akışı denetmek.
7. **Görsel dili belirlemek:** arayüz stili, odak ekranı ve her türden (Ders / Proje / Sınav) birer örnek bitkinin büyüme aşamaları.
8. **Teknoloji kararı:** netleşen ihtiyaçlara göre.
9. **MVP geliştirme.**

## 7. İş bölümü
Yöntem: alan sahipliği ve adım bazlı dağılım birlikte (K14). Alanın sahibi o alandaki son kararı verir, diğerleri katkı sunar.

### Alan sahipleri
| Alan | Kapsam | Sahibi |
|---|---|---|
| Ürün ve akış | Fonksiyonlar, kullanıcı yolculuğu, oturum kuralları, psikolojik ilkeler | **Ahmet** |
| Arayüz ve geçiş tasarımı | Wireframe, tasarım sistemi, odak ekranının görünümü, geçiş animasyonları | **Berke** |
| Bitki tasarımı ve animasyon | Ders / Proje / Sınav bitki tarzları, büyüme aşamaları, solma, çaprazlama kuralları, koleksiyon | **Necdet** |
| Proje yönetimi | Görev panosu, toplantılar, adımların takibi, kararların kaydı | **Ahmet** |
| Araştırma | Rakip inceleme, kullanıcı görüşmeleri | Her alan kendi araştırmasını yapar, görüşmeler ortak |

### Adım bazlı dağılım
Tarih yok (K15): her adım, çıktısı tamamlanınca biter. Sorumlular alan sahipliğinden türetildi.

| # | Adım | Sorumlu | Katkı | Çıktı (bitti sayılma ölçütü) |
|---|---|---|---|---|
| 1 | Ürün tanımı | Ahmet | Necdet, Berke | Tek cümlelik vizyon, hedef kullanıcı, çözülen problemler |
| 2 | Fonksiyon listesini kesinleştirme | Ahmet | Necdet, Berke | Onaylı MVP listesi ve erken bitirme oranı (tamamlandı) |
| 3 | Araştırma | Her alan kendi | Görüşmeler ortak | Üç kısa rapor ve görüşme notları:<br>• Ahmet: akış ve fonksiyonlar<br>• Berke: arayüz, geçişler, odak ekranları<br>• Necdet: bitkiler, büyüme, koleksiyon, çaprazlama |
| 4 | Kullanıcı yolculuğu | Ahmet | Necdet, Berke | İlk açılış → ilk oturum → ilk gün → ilk hafta dokümanı |
| 5 | Ekranları çizmek | Berke | Ahmet (akış), Necdet (bitki yer tutucuları) | Tüm ekranların wireframe'i ve tıklanabilir prototip |
| 6 | Prototip testi | Hep birlikte | — | 5 kişilik test ve bulgular listesi |
| 7 | Görsel dil | Berke (arayüz, odak ekranı) ve Necdet (bitkiler) | Ahmet | Arayüz stil rehberi. Ders / Proje / Sınav için birer örnek bitki: 5 büyüme aşaması ve solgun hâli. |
| 8 | Teknoloji kararı | Hep birlikte | — | Ortak karar. Öncesinde her alanın kısa denemesi:<br>• Ahmet: arka planda çalışan zamanlayıcı ve veri kaydı<br>• Berke: arayüz geçişleri ve animasyonları<br>• Necdet: bitki animasyonu ve bahçe görünümü |
| 9 | MVP geliştirme | Alan sahiplerine göre | — | Ayrıntılı geliştirme dağılımı 8. adımdan sonra planlanır |

---

## Onaydan sonra
Hiçbir dosya oluşturulmayacak, kod yazılmayacak. Her adım ayrıca sorulacak.

## Doğrulama
- Adım 2 sonunda her fonksiyonun bir öncelik etiketi olmalı (tamamlandı, §5).
- Adım 6 sonunda en az 5 kişi ana akışı yardımsız tamamlayabilmeli.
