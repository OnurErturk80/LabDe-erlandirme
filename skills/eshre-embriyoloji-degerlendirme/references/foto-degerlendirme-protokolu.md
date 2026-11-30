# Fotoğraf + Kısa Kod Değerlendirme Protokolü

Bu dosya, bir embriyo/oosit fotoğrafının (veya foto çiftinin) yanına yazılan kısa bir kodun
nasıl yorumlanacağını tanımlar. Kod dili boşlukla ayrılmış token'lardan oluşur, `+` kullanılmaz,
büyük/küçük harf duyarsızdır (`çözme` ve diyakritiksiz `cozme` yazımı aynı kabul edilir).
Değerlendirme her zaman `embriyo-oosit-derecelendirme.md` ve
`lab-kpi.md` dosyalarındaki kriterlere atıfla yapılır; burada yeni bir klinik kriter icat
edilmez.

**Tanı cihazı değildir:** Buradaki değerlendirme, Claude'un genel görsel analiz yeteneğine
dayanır; FDA/CE onaylı bir görüntü analiz sistemi değildir. Her değerlendirme, doğrudan
mikroskobik inceleme ile çapraz kontrol edilmelidir.

**Zorunlu karar-destek uyarısı** (öneri üreten 3 senaryoda — ET kararı, 3-5 devam kararı, Oosit
değerlendirmesi — aşağıda birebir bu cümleyle tekrarlanır, başka bir ifadeyle değil):

> Bu bir karar destek önerisidir; nihai transfer/dondurma/ICSI/devam kararı embriyoloğa veya
> sorumlu klinisyene aittir.

---

## Genel kurallar (tüm senaryolar için geçerli)

Aşağıdaki üç kural, her senaryodan önce uygulanır; belirli bir senaryo bunları tekrar
açıklamaz, yalnızca kendine özgü ek durumları belirtir.

1. **Kodsuz foto, açıkça oosit değilse:** Kod yoksa ve fotoğraf net bir oosit görünümünde
   değilse (ör. bariz bir bölünme evresi veya blastosist embriyosu gösteriyorsa), gün veya niyet
   (skor / `et` / `3-5`) varsayılmaz; kısa bir soru sorulur: "Kaçıncı gün ve ne istiyorsunuz
   (skor / et / 3-5)?"
2. **Eksik veya desteklenmeyen token:** Gerekli bir token eksikse (`et` için gün yok, `çözme`
   için gün veya skor yok) ya da verilen gün desteklenen aralıkların (2-3, 5-6) dışındaysa
   (ör. 4 veya 7), gün tahmin edilmez; kısa bir soru sorulur. Gün `1` yazılmışsa (gün numarası
   tek başına kodunda kullanılmaz — bkz. aşağıdaki "Gün numarası tek başına"), kullanıcıya
   bunun yerine `pn` kodunu kullanması önerilir.
3. **Gün/foto uyuşmazlığı, her skorlama senaryosunda geçerlidir:** Fotoğrafın görünen gelişim
   evresi, verilen gün numarasıyla açıkça çelişiyorsa (ör. `3-5` yazılmış ama fotoğraf bariz
   şekilde bir blastosist veya zigot gösteriyorsa), bu yalnızca "ET kararı" senaryosuna özgü
   değildir — gün numarası tek başına, çözme (tek/iki foto), ET kararı ve 3-5 devam kararı
   senaryolarının hepsinde geçerlidir: uyuşmazlık sessizce görmezden gelinmez, açıkça belirtilir
   ve hangi günün kriterlerinin kullanılacağını netleştirecek bir soru sorulur.
4. **Lazer tabanlı işlem önerilmez:** Bu laboratuvar lazer tabanlı işlem (ör. lazer destekli
   hatching, lazer ile zona açma) kullanmaz. Hiçbir senaryoda bu yöntem seçenek olarak anılmaz
   veya önerilmez; zona/hatching ile ilgili bir gözlem gerektiğinde yalnızca morfolojik durum
   belirtilir, belirli bir işlem yöntemi önerilmez.

---

## Gün numarası tek başına

**Tetikleyici:** Foto + yalnızca bir rakam (ör. `3`, `5`).

**Davranış:** Fotoğrafı, belirtilen güne karşılık gelen gelişim evresi kriterleriyle skorla:
- Gün 2-3 → `embriyo-oosit-derecelendirme.md` içindeki "Bölünme evresi (Day 2-3)" tablosu.
- Gün 5-6 → "Blastosist" tablosu (genişleme evresi, ICM, TE).
- Gün 1 (zigot/PN) için bu kod kullanılmaz — bkz. "PN (fertilizasyon) kontrolü".

Yanıt, ilgili tablonun kriterlerine atıfla ("2011, Hum Reprod 26(6):1270-83" birincil — bu
laboratuvarın tercihi gereği —, "teyit gerekir" etiketleri korunarak) yapılan bir
skor/derecelendirme içerir. Blastosist için Gardner notasyonu (ör. `4AA`) kullanılabilir; bkz.
`embriyo-oosit-derecelendirme.md` "Blastosist" bölümündeki iki-şema notu. Öneri içermez,
yalnızca skorlama yapılır.

---

## Çözme (tek foto)

**Tetikleyici:** 1 foto + `çözme <gün> <skor>` (ör. blastosist için `çözme 5 4AA`; Day-3
embriyosu için `<skor>` o günün kriter tablosundaki notasyonla verilir, ör. hücre sayısı +
fragmantasyon yüzdesi gibi `8 hücre %5 frag`).

**Davranış:** Fotoğraf, belirtilen `<gün>` için çözme/warming işlemi sonrası durumu gösteriyor
kabul edilir. `<skor>`, dondurma öncesi (pre-freeze) kaydedilen skordur. Değerlendirme:
1. Fotoğraftaki mevcut morfolojiyi ilgili günün kriterleriyle skorla (yukarıdaki "Gün numarası"
   mantığıyla aynı tablo).
2. Elde edilen skoru, kullanıcının verdiği dondurma-öncesi `<skor>` ile karşılaştır; sağkalım/
   morfolojik bütünlük açısından bir yorum ver (ör. re-ekspansiyon var mı, hücre/ICM/TE
   bütünlüğü korunmuş mu).
3. **Görsel canlılık/sağkalım yüzdesi ver:** Fotoğraftaki intakt (sağlam) hücre/blastomer
   oranına (bölünme evresi embriyosu için) veya ICM/TE bütünlüğü + re-ekspansiyon derecesine
   (blastosist için) bakarak yaklaşık bir sağkalım yüzdesi tahmini belirt (ör. "~%80 sağkalım,
   tüm hücreler intakt görünüyor" ya da "~%50 sağkalım, blastomerlerin yaklaşık yarısı
   dejenere/lize görünüyor"). Bu, `lab-kpi.md`'deki kriyoprezervasyon KPI kategorileriyle
   (ör. "Embriyo tam (intakt) sağkalım oranı", "Embriyo ≥%50 blastomer sağkalım oranı",
   "Blastosist sağkalım oranı") aynı kavrama karşılık gelir — **ancak bu yüzde, bir ölçüm değil,
   fotoğraftan yapılan görsel bir tahmindir**; her zaman şu notla birlikte verilir: "Bu bir görsel
   tahmindir, mikroskop altında doğrudan değerlendirme ile teyit edilmelidir." `lab-kpi.md`'deki
   competency/benchmark hedef değerlerinin tamamının "teyit gerekir" olduğunu unutma — bu
   tahmini bir hedef değerle "geçti/kaldı" şeklinde kıyaslama, yalnızca niteliksel bağlam ver.

**Bu senaryo bir transfer/dondurma önerisi üretmez; yalnızca sağkalım/morfoloji yorumu yapar**
— pratikte bu değerlendirme bir transfer gidiş/gidiş-yok kararına zemin oluşturabilir, ancak bu
senaryonun çıktısı o kararı doğrudan vermez (gerekirse `<gün> et` kodu kullanılarak ayrı bir
ET değerlendirmesi istenebilir).

---

## Çözme (iki foto)

**Tetikleyici:** 2 foto + `çözme <gün> <skor>`.

**Davranış:** Varsayılan sıralama: ilk verilen foto = çözme işleminden **hemen sonra**, ikinci
foto = **1-2 saat sonra** (re-ekspansiyon takibi). Her iki fotoyu da yukarıdaki "Çözme (tek
foto)" mantığıyla (görsel canlılık/sağkalım yüzdesi tahmini dahil) ayrı ayrı skorla, sonra
ikisini karşılaştırarak zaman içindeki değişimi (sağkalım yüzdesinde artış/azalış,
re-ekspansiyon, hücre kaybı, dejenerasyon belirtisi var mı) yorumla.

**Belirsizlik durumu:** Fotoğrafların hangisinin önce/sonra olduğu görsel olarak net değilse
(ör. iki foto da aynı görünüyor, veya kullanıcı sırayı açıkça belirtmemiş ve görsellerden de
çıkarılamıyorsa), varsayılan sırayı uygulamadan önce kısa bir doğrulama sorusu sor: "İlk
verdiğiniz foto çözme hemen sonrasını mı, ikincisi 1-2 saat sonrasını mı gösteriyor?"

**Bu senaryo da bir transfer/dondurma önerisi üretmez; yalnızca sağkalım/re-ekspansiyon yorumu
yapar** (bkz. "Çözme (tek foto)").

---

## ET kararı

**Tetikleyici:** Foto + `<gün> et` (ör. `5 et`).

**Davranış:** Fotoğrafı ilgili günün kriterleriyle skorla. Ardından, **yalnızca morfolojik
uygunluk** açısından (genişleme evresi, ICM/TE kalitesi, fragmantasyon düzeyi — bkz.
`embriyo-oosit-derecelendirme.md` "Grading vs. Ranking" bölümü) embriyonun transfere mi yoksa
dondurmaya mı daha uygun göründüğünü belirt. Yanıtta ayrıca açıkça şu not yer alır: taze
transfer mi yoksa dondurma mı yapılacağı kararı, fotoğrafın gösteremeyeceği klinik faktörlere
de bağlıdır (endometriyum durumu, OHSS riski, PGT sonucu, kohorttaki diğer embriyolar) — bu
skill yalnızca morfolojik uygunluğu değerlendirir, nihai fresh-vs-freeze kararını vermez.
Yanıtın sonunda şu uyarı birebir yer alır:

> Bu bir karar destek önerisidir; nihai transfer/dondurma/ICSI/devam kararı embriyoloğa veya
> sorumlu klinisyene aittir.

Gün/foto uyuşmazlığı için yukarıdaki "Genel kurallar" bölümüne bakın.

---

## 3-5 devam kararı

**Tetikleyici:** Foto + `3-5`.

**Davranış:** Fotoğrafı Day-3 embriyosu olarak kabul et ve "Bölünme evresi (Day 2-3)"
kriterleriyle skorla (gün/foto uyuşmazlığı için "Genel kurallar" bölümüne bakın). Ardından, bu
skora dayanarak Day-5'e (blastosist evresine) kültüre devam edilip edilmemesi gerektiği
sorusuna bir değerlendirme ver (ör. hücre sayısı/fragmantasyon/multinükleasyon durumu devam
için elverişli mi, yoksa erken durdurmayı mı düşündürüyor). Bu, yalnızca morfolojiye dayalı bir
değerlendirmedir; laboratuvarın kültür kapasitesi, hasta/siklus bağlamı gibi fotoğrafta
görünmeyen faktörler nihai kararı ayrıca etkileyebilir. Yanıtın sonunda şu uyarı birebir yer
alır:

> Bu bir karar destek önerisidir; nihai transfer/dondurma/ICSI/devam kararı embriyoloğa veya
> sorumlu klinisyene aittir.

---

## Oosit değerlendirmesi

**Tetikleyici:** Foto, kod yok — fotoğraf bir oosit gösteriyor.

**Davranış:** `embriyo-oosit-derecelendirme.md` içindeki "Oosit" tablosundaki kriterlerle
(maturasyon sınıflaması: MII/MI/GV, kümülüs-korona kompleksi, zona pellusida morfolojisi) bir
kalite değerlendirmesi yap. Ardından hangi oosit(ler)in ICSI için uygun olduğuna dair bir
öneri ver: **genel klinik uygulamada yalnızca MII oositler ICSI için uygun kabul edilir —
bu kural referans dosyalarında yer almaz, genel embriyoloji pratiğidir ve bu haliyle "teyit
gerekir" olarak işaretlenir.** MI/GV oositlerin klinik kullanımına dair, `kötü prognozlu
olgularda` kullanımına işaret eden ve bu skill'in kendi etiketiyle "teyit gerekir" sayılan bir
ikincil-kaynak notu `embriyo-oosit-derecelendirme.md`'nin "Oosit" tablosunda yer alır (bu not,
2025 konsensus metninin kendisinin "teyit gerekir" dediği anlamına gelmez — doğrulama
durumunu bu skill atamıştır); bu nüansı yanıtta belirt. Yanıtın sonunda şu uyarı birebir yer
alır:

> Bu bir karar destek önerisidir; nihai transfer/dondurma/ICSI/devam kararı embriyoloğa veya
> sorumlu klinisyene aittir.

**Belirsizlik durumu:** Fotoğrafın bir oosit mi yoksa erken evre bir embriyo/zigot mu
gösterdiği net değilse, varsayım yapmak yerine kısa bir soru sor ("Bu bir oosit mi, yoksa
döllenme sonrası bir yapı mı?").

---

## PN (fertilizasyon) kontrolü

**Tetikleyici:** Foto + `pn`.

**Davranış:** Fotoğrafı zigot/pronükleer (PN) evresi kriterleriyle değerlendir. PN oryantasyonu
ve NPB paterni için `embriyo-oosit-derecelendirme.md` "Zigot" tablosuna atıf yap — bu modelin
kökeni 2011'dir ([2011, Hum Reprod 26(6):1270-83]) ve 2025 güncellemesindeki durumu "teyit
gerekir" (tabloda belirtildiği gibi). **PN sayısına göre fertilizasyon kategorileri (2PN =
normal fertilizasyon, 1PN/3PN = anormal, 0PN = fertilizasyon yok/henüz gözlenmedi) hiçbir
referans dosyasında yer almaz; bu, genel embriyoloji pratiğidir ve "teyit gerekir" olarak
işaretlenir.** 0PN/1PN okumaları gözlem zamanlamasına duyarlıdır (ör. erken bir gözlemde PN'ler
henüz görünür olmayabilir); bu belirsizliği yanıtta belirt. Bu senaryo bir
transfer/dondurma/devam önerisi üretmez, yalnızca fertilizasyon durumunu raporlar — zorunlu
karar-destek uyarısı burada gerekmez.

**Belirsizlik durumu:** Fotoğraf net bir zigot/PN yapısı göstermiyorsa (ör. daha ileri bir
evredeki bir embriyo gösteriyorsa, veya PN'ler net seçilemiyorsa), bir fertilizasyon
verdisi zorlamak yerine bunu açıkça belirt ve gerekirse daha net bir fotoğraf iste.
