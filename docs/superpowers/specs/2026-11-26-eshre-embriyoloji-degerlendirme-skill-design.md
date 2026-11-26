# ESHRE Kaynakları Değerlendirme Skill'i — Tasarım

## Amaç ve Neden
Kullanıcı, embriyo/oosit derecelendirme ve laboratuvar KPI değerlendirmesi yaparken ESHRE'nin
dört konsensus raporuna (2011, 2012, 2017, 2025) ve ESHRE Atlas'ına hızlı, doğru atıflı ve
güvenilir şekilde erişebilmek istiyor. Bu bir Claude Code skill'i olarak paketlenecek; ilgili
görevlerde (embriyo/oosit/blastosist derecelendirme, lab SOP/KPI karşılaştırması, bu kaynaklara
atıf gerektiren yazım) otomatik devreye girecek.

Araştırmayla doğrulanan beş kaynak:

| Yıl | Belge | Yayın | DOI/Erişim |
|---|---|---|---|
| 2011 | İstanbul Konsensusu (embriyo/oosit morfoloji) | Hum Reprod 26(6):1270-83; RBMO 22(6):632-46 | 10.1093/humrep/der037 — paywall olabilir |
| 2012 | Alpha Konsensusu, kriyoprezervasyon KPI/benchmark | RBMO 25(2):146-67 | 10.1016/j.rbmo.2012.05.006 — paywall olabilir |
| 2017 | Viyana Konsensusu, ART lab performans göstergeleri | HROpen 2017, hox011 | açık erişim; ayrıca eshre.eu'da serbest PDF |
| 2025 | İstanbul Konsensusu Güncellemesi (grading/ranking ayrımı) | Hum Reprod 40(6):989-1035 | OUP sayfasında erişim durumu teyit edilmeli |
| — | ESHRE Atlas of Human Embryology | atlas.eshre.eu | ESHRE'nin fikri mülkiyeti; harici kullanım izne tabi |

Not: 2011 ve 2025 embriyo/oosit **derecelendirme** kriterleri; 2012 ve 2017 laboratuvar
**KPI/performans** kriterleri. Bu, projenin "LabDeğerlendirme" kapsamıyla örtüşüyor.

## Hedefler
- Her 5 kaynağın doğru bibliyografyası + DOI + erişim durumu yerel olarak kayıtlı olsun.
- Embriyo/oosit/blastosist derecelendirme kriterlerinin (2011 + 2025 güncellemesi) özet
  tabloları yerel referans dosyalarında bulunsun.
- Lab KPI eşiklerinin (2012 kriyo + 2017 Viyana) özet tabloları yerel referans dosyalarında
  bulunsun.
- Skill'in description'ı, ne zaman tetikleneceğini net tanımlasın (embriyo/oosit derecelendirme,
  lab KPI/kalite karşılaştırma, bu kılavuzlara atıf gerektiren yazım).
- 2025 güncellemesinin 2011'in **yerini aldığı** açıkça belirtilsin; eski kriterin yanlışlıkla
  kullanılmasının önüne geçilsin.

## Hedef Olmayanlar
- ESHRE Atlas'ın tam içeriğinin (görseller dahil) yerel kopyasının tutulması — telif riski;
  sadece atıf/bağlantı verilecek.
- Hasta verisi üzerinde otomatik/nihai klinik karar — skill yalnızca referans sağlar, karar
  embriyoloğa aittir.
- Belirtilen 4 rapor + atlas dışındaki ESHRE kılavuzlarının (add-on, PGT vb.) kapsanması.

## Anti-hedefler
- Güncel olmayan kriterleri (2011'i 2025 yerine) sunarak hatalı derecelendirmeye yol açmak.
- Atıfsız "ESHRE böyle der" iddiaları üretmek.

## Kısıtlar
- RBMO/Hum Reprod makalelerinin çoğu paywall; tam metne her zaman erişilemeyebilir. Skill bunu
  açıkça işaretleyecek ve mümkün olan açık erişim bağlantılarını (örn. 2017 Viyana) kullanacak.
- Atlas içeriği telifli; sadece referans/bağlantı verilecek, içerik çoğaltılmayacak.
- Bu tasarımdaki tablo taslakları ikincil kaynaklardan (web araması) derlenmiştir; skill
  yazımı sırasında birincil metinlerden (WebFetch ile) doğrulanacak ve doğrulanamayan noktalar
  "teyit gerekir" olarak işaretlenecek.

## Yaklaşımlar
- **A) İnce skill** (sadece "web'de ara" talimatı) — reddedildi: güvenilmez, her çalıştırmada
  ağ bağımlılığı var, paywall'da tam erişilemeyebilir.
- **B) Tam yerel kütüphane** (belgelerin tüm içeriği yerelde) — reddedildi: transkripsiyon hatası
  ve güncelleme bakım riski yüksek, Atlas için telif sorunu.
- **C) Hibrit** (SEÇİLDİ) — bibliyografya + özet kriter tabloları yerelde, orijinal ifade/tam
  detay gerektiğinde birincil kaynağa yönlendirme, Atlas'a sadece bağlantı.

## Kararlaştırılan Yapı
- Skill adı: `eshre-embriyoloji-degerlendirme`
- `SKILL.md`: tetikleme açıklaması (description), 5 kaynağın özeti, kullanım talimatı, telif
  uyarısı, "2025 > 2011" önceliği uyarısı.
- `references/kaynaklar.md`: 5 kaynağın tam bibliyografyası, DOI, erişim linki, erişim durumu.
- `references/embriyo-oosit-derecelendirme.md`: 2011 + 2025 güncellemesinin özet kriter
  tabloları (grading/ranking ayrımı dahil), her tabloda kaynak atıfı.
- `references/lab-kpi.md`: 2012 kriyo KPI + 2017 Viyana lab KPI özet tabloları, kaynak atıfı.

## Builder'a Bırakılanlar
- Tabloların gerçek içeriğinin birincil kaynaklardan (WebFetch/arama) araştırılıp doğru şekilde
  derlenmesi — asıl yazım işi burada.
- Dosya/dizin yerleşiminin `superpowers:writing-skills` kurallarına göre netleştirilmesi.
- `description` alanının nihai, tetikleyici kelimeleri içeren ifadesi.
