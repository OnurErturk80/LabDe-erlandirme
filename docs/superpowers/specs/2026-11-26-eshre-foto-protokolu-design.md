# ESHRE Skill — Fotoğraf + Kısa Kod Protokolü (Tasarım)

## Amaç ve Neden
Mevcut `eshre-embriyoloji-degerlendirme` skill'i şu ana kadar yalnızca metin tabanlı bir
bibliyografya/kriter referansıydı. Kullanıcı artık gerçek embriyo/oosit fotoğraflarını,
yanlarına yazılan kısa bir kodla birlikte vererek, skill'in bu kodu yorumlayıp ilgili ESHRE
kriterleriyle (2011/2025 derecelendirme, mevcut referans dosyaları) görsel değerlendirme,
skorlama ve karar-destek önerisi (transfer/dondurma, ICSI seçimi, Day3→Day5 devam, fertilizasyon
durumu) üretmesini istiyor.

Bu, skill'in kapsamını "pasif referans kütüphanesi"nden "aktif görsel değerlendirme + karar
destek" asistanına genişletiyor. Orijinal tasarımın bir non-goal'ü ("hasta verisi üzerinde
otomatik/nihai klinik karar yok") bu nedenle yeniden sınırlanıyor: skill öneri verir, ama her
öneride nihai kararın embriyoloğa/klinisyene ait olduğu açıkça belirtilir.

## Kod Dili (onaylandı)
Boşlukla ayrılmış token'lar, `+` yok, büyük/küçük harf duyarsız:

| Girdi | Tetiklenen davranış |
|---|---|
| `<gün>` (ör. `5`) | O günün embriyosunu ilgili gün kriterleriyle skorla |
| `çözme <gün> <skor>` (1 foto) | Çözme/warming sonrası değerlendirme; dondurma öncesi skorla karşılaştır |
| `çözme <gün> <skor>` (2 foto) | 1. foto = çözme hemen sonrası, 2. foto = 1-2 saat sonrası (re-ekspansiyon) |
| `<gün> et` | Skorla + transfer/dondurma (freezing) önerisi, gerekçeli |
| `3-5` | Day-3 embriyosu olarak skorla + Day-5'e devam edilmeli mi sorusuna cevap |
| Oosit fotosu (kodsuz) | Kalite değerlendirmesi + ICSI için öneri |
| `pn` | Fertilizasyon/PN (pronükleer) durumu değerlendirmesi |

## Hedefler
- Yukarıdaki 7 senaryonun her biri için skill'in doğru davranışı (ne soracağı, ne tür bir
  değerlendirme üreteceği) net tanımlı olsun.
- Her değerlendirme, mevcut 3 referans dosyasındaki (2011/2025 kriterleri, Gardner sistemi,
  fertilizasyon/PN kriterleri) ilgili bölüme atıfla yapılsın — uydurma kriter yok.
- Her transfer/dondurma/devam/ICSI önerisinde zorunlu "nihai karar embriyoloğa/klinisyene
  aittir" uyarısı bulunsun.
- Gün/kod belirsizse (ör. sadece foto, kod yok, oosit mi embriyo mu belli değil) skill
  tahmin etmek yerine kısa bir açıklayıcı soru sorsun.

## Hedef Olmayanlar
- Otomatik/nihai klinik karar (hâlâ geçerli — skill öneri verir, karar vermez).
- Hasta kimliği/PII işleme — fotoğraflar yalnızca o konuşma içinde değerlendirilir, saklanmaz.
- Yeni bir görüntü işleme/AI model entegrasyonu — değerlendirme, Claude'un kendi görsel analiz
  yeteneğiyle ve mevcut referans dosyalarındaki kriterlerle yapılır.

## Kısıtlar
- Fotoğraf yorumlama kalitesi, Claude'un genel görsel analiz yeteneğiyle sınırlıdır; bu bir
  FDA onaylı tanı cihazı değildir — bu sınırlama SKILL.md'de açıkça belirtilecek.
- Mevcut referans dosyalarındaki birçok kriter hâlâ "teyit gerekir" ile işaretli (birincil
  kaynaklara ağ erişimi yok); yeni protokol dosyası bu kısıtı miras alır ve tekrar belirtir.

## Yaklaşım (tek mantıklı yol — zaten onaylandı)
`SKILL.md`'ye kısa bir "Fotoğraf + kod protokolü" yönlendirme bölümü eklenir; detaylı
senaryo-bazlı mantık yeni `references/foto-degerlendirme-protokolu.md` dosyasında toplanır
(7 senaryo, her biri: tetikleyici kod, ne yapılacağı, hangi referans dosyasının/kriterin
kullanılacağı, zorunlu uyarı metni).

## Kararlaştırılan Yapı
- `SKILL.md`: yeni "Fotoğraf + kısa kod" bölümü — 7 kodun özet tablosu + protokol dosyasına
  yönlendirme + "bu bir tanı cihazı değildir" uyarısı.
- `references/foto-degerlendirme-protokolu.md`: her 7 senaryo için ayrıntılı davranış tanımı,
  belirsizlik durumunda sorulacak soru, zorunlu karar-destek uyarı metni (tek, tutarlı ifade).

## Builder'a Bırakılanlar
- Her senaryonun tam değerlendirme metninin (hangi ESHRE kriterine hangi cümleyle atıf
  yapılacağı) yazımı.
- Belirsizlik/soru metinlerinin tam ifadesi.
