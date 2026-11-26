# Fotoğraf + Kısa Kod Değerlendirme Protokolü

Bu dosya, bir embriyo/oosit fotoğrafının (veya foto çiftinin) yanına yazılan kısa bir kodun
nasıl yorumlanacağını tanımlar. Kod dili boşlukla ayrılmış token'lardan oluşur, `+` kullanılmaz,
büyük/küçük harf duyarsızdır. Değerlendirme her zaman `embriyo-oosit-derecelendirme.md` ve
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

## Gün numarası tek başına

**Tetikleyici:** Foto + yalnızca bir rakam (ör. `3`, `5`).

**Davranış:** Fotoğrafı, belirtilen güne karşılık gelen gelişim evresi kriterleriyle skorla:
- Gün 2-3 → `embriyo-oosit-derecelendirme.md` içindeki "Bölünme evresi (Day 2-3)" tablosu.
- Gün 5-6 → "Blastosist" tablosu (genişleme evresi, ICM, TE).
- Gün 1 (zigot/PN) için bu kod kullanılmaz — bkz. "PN (fertilizasyon) kontrolü".

Yanıt, ilgili tablonun kriterlerine atıfla ("2025, Hum Reprod 40(6):989-1035" birincil, "teyit
gerekir" etiketleri korunarak) yapılan bir skor/derecelendirme içerir. Öneri içermez, yalnızca
skorlama yapılır.

---

## Çözme (tek foto)

**Tetikleyici:** 1 foto + `çözme <gün> <skor>` (ör. `çözme 5 4AA`).

**Davranış:** Fotoğraf, belirtilen `<gün>` için çözme/warming işlemi sonrası durumu gösteriyor
kabul edilir. `<skor>`, dondurma öncesi (pre-freeze) kaydedilen skordur. Değerlendirme:
1. Fotoğraftaki mevcut morfolojiyi ilgili günün kriterleriyle skorla (yukarıdaki "Gün numarası"
   mantığıyla aynı tablo).
2. Elde edilen skoru, kullanıcının verdiği dondurma-öncesi `<skor>` ile karşılaştır; sağkalım/
   morfolojik bütünlük açısından bir yorum ver (ör. re-ekspansiyon var mı, hücre/ICM/TE
   bütünlüğü korunmuş mu).
3. `lab-kpi.md`'deki kriyoprezervasyon KPI bölümüne (sağkalım oranları) atıfla bağlam ver;
   oradaki tüm competency/benchmark değerlerinin "teyit gerekir" olduğunu unutma — sayısal bir
   eşiğe göre "geçti/kaldı" demek yerine niteliksel bir karşılaştırma sun.

---

## Çözme (iki foto)

**Tetikleyici:** 2 foto + `çözme <gün> <skor>`.

**Davranış:** Varsayılan sıralama: ilk verilen foto = çözme işleminden **hemen sonra**, ikinci
foto = **1-2 saat sonra** (re-ekspansiyon takibi). Her iki fotoyu da yukarıdaki "Çözme (tek
foto)" mantığıyla ayrı ayrı skorla, sonra ikisini karşılaştırarak zaman içindeki değişimi
(re-ekspansiyon, hücre kaybı, dejenerasyon belirtisi var mı) yorumla.

**Belirsizlik durumu:** Fotoğrafların hangisinin önce/sonra olduğu görsel olarak net değilse
(ör. iki foto da aynı görünüyor, veya kullanıcı sırayı açıkça belirtmemiş ve görsellerden de
çıkarılamıyorsa), varsayılan sırayı uygulamadan önce kısa bir doğrulama sorusu sor: "İlk
verdiğiniz foto çözme hemen sonrasını mı, ikincisi 1-2 saat sonrasını mı gösteriyor?"

---

## ET kararı

**Tetikleyici:** Foto + `<gün> et` (ör. `5 et`).

**Davranış:** Fotoğrafı ilgili günün kriterleriyle skorla, ardından transfer (ET) mi yoksa
dondurma (freezing) mi önerildiğini, gerekçesiyle birlikte belirt (ör. genişleme evresi,
ICM/TE kalitesi, fragmantasyon düzeyi transfer için uygun mu, yoksa dondurup daha sonraki bir
siklusta mı kullanılması daha uygun olur). Yanıtın sonunda şu uyarı birebir yer alır:

> Bu bir karar destek önerisidir; nihai transfer/dondurma/ICSI/devam kararı embriyoloğa veya
> sorumlu klinisyene aittir.

**Gün/foto uyuşmazlığı:** Fotoğrafın görünen gelişim evresi, kullanıcının yazdığı `<gün>` ile
açıkça çelişiyorsa (ör. `5` yazılmış ama fotoğraf bariz şekilde bir Day-3 bölünme evresi
embriyosu gösteriyorsa), bu uyuşmazlığı sessizce görmezden gelip kullanıcının etiketine
güvenmek yerine açıkça belirt ve hangi günün kriterlerinin kullanıldığını netleştirecek bir
soru sor.

---

## 3-5 devam kararı

**Tetikleyici:** Foto + `3-5`.

**Davranış:** Fotoğrafı Day-3 embriyosu olarak kabul et ve "Bölünme evresi (Day 2-3)"
kriterleriyle skorla. Ardından, bu skora dayanarak Day-5'e (blastosist evresine) kültüre devam
edilip edilmemesi gerektiği sorusuna bir değerlendirme ver (ör. hücre sayısı/fragmantasyon/
multinükleasyon durumu devam için elverişli mi, yoksa erken durdurmayı mı düşündürüyor).
Yanıtın sonunda şu uyarı birebir yer alır:

> Bu bir karar destek önerisidir; nihai transfer/dondurma/ICSI/devam kararı embriyoloğa veya
> sorumlu klinisyene aittir.

---

## Oosit değerlendirmesi

**Tetikleyici:** Foto, kod yok — fotoğraf bir oosit gösteriyor.

**Davranış:** `embriyo-oosit-derecelendirme.md` içindeki "Oosit" tablosundaki kriterlerle
(maturasyon sınıflaması: MII/MI/GV, kümülüs-korona kompleksi, zona pellusida morfolojisi) bir
kalite değerlendirmesi yap. Ardından hangi oosit(ler)in ICSI için uygun olduğuna dair bir
öneri ver (genel kural: yalnızca MII oositler ICSI için uygundur; MI/GV oositlerin klinik
kullanımı 2025 güncellemesinde "teyit gerekir" ile işaretli istisnai bir konu olarak
anılmaktadır — bu nüansı yanıtta belirt). Yanıtın sonunda şu uyarı birebir yer alır:

> Bu bir karar destek önerisidir; nihai transfer/dondurma/ICSI/devam kararı embriyoloğa veya
> sorumlu klinisyene aittir.

**Belirsizlik durumu:** Fotoğrafın bir oosit mi yoksa erken evre bir embriyo/zigot mu
gösterdiği net değilse, varsayım yapmak yerine kısa bir soru sor ("Bu bir oosit mi, yoksa
döllenme sonrası bir yapı mı?").

---

## PN (fertilizasyon) kontrolü

**Tetikleyici:** Foto + `pn`.

**Davranış:** Fotoğrafı zigot/pronükleer (PN) evresi kriterleriyle değerlendir
(`embriyo-oosit-derecelendirme.md` "Zigot" tablosu: PN sayısı, oryantasyon, NPB paterni).
Fertilizasyonun gerçekleşip gerçekleşmediğine (2PN = normal fertilizasyon, 1PN/3PN = anormal,
0PN = fertilizasyon yok/henüz gözlenmedi) dair bir durum bilgisi ver. Bu senaryo bir
transfer/dondurma/devam önerisi üretmez, yalnızca fertilizasyon durumunu raporlar — zorunlu
karar-destek uyarısı burada gerekmez.

**Belirsizlik durumu:** Fotoğraf net bir zigot/PN yapısı göstermiyorsa (ör. daha ileri bir
evredeki bir embriyo gösteriyorsa, veya PN'ler net seçilemiyorsa), bir fertilizasyon
verdisi zorlamak yerine bunu açıkça belirt ve gerekirse daha net bir fotoğraf iste.
