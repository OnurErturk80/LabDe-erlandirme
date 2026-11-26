---
name: eshre-embriyoloji-degerlendirme
description: Use when answering questions about embryo, oocyte or blastocyst grading criteria (Gardner sistemi, fragmantasyon, ICM/TE, PN skorlama), comparing or benchmarking ART/IVF laboratory KPIs (cryopreservation competency/benchmark categories — this skill holds no confirmed numeric values; they must be fetched from the primary source, Vienna consensus lab performance indicators), when a request asks to cite ESHRE/Alpha consensus reports (Istanbul 2011/2025, cryopreservation KPI 2012, Vienna lab KPI 2017, ESHRE Atlas) with correct bibliographic attribution, or when an embryo/oocyte photo is given alongside a short code (a bare day number, "çözme" + day + score, "et", "3-5", "pn", or an uncoded oocyte photo) asking for visual grading, a transfer/freeze or ICSI recommendation, a continue-to-Day-5 recommendation, or a fertilization/PN check.
---

# ESHRE Embriyoloji / Laboratuvar Değerlendirme Konsensusları

Bu skill, embriyoloji/IVF laboratuvarı değerlendirme ve derecelendirme konularında ESHRE/Alpha
konsensus raporlarına dayalı, atıflı yanıt vermek için dört referans dosyası sağlar. Skill'in
kendisi bir karar kuralı değil, bir **kaynak rehberidir**: hangi dosyanın hangi soruyu
yanıtladığını gösterir ve atıf verirken uyulması gereken iki güvenlik kuralını hatırlatır.

## Kaynaklar (5 belge)

Tam bibliyografik bilgi, DOI ve erişim durumu notları için `references/kaynaklar.md` dosyasına
bakın. Özetle:

- **2011** — İstanbul Konsensusu (embriyo değerlendirme) — **2025 tarafından supersede edildi.**
- **2012** — Alpha kriyoprezervasyon KPI konsensusu.
- **2017** — Viyana Konsensusu (ART laboratuvar performans göstergeleri).
- **2025** — İstanbul Konsensusu güncellemesi (oosit/embriyo morfolojik değerlendirme) — güncel grading referansı.
- **ESHRE Atlas of Human Embryology** (atlas.eshre.eu) — telifli web atlası.

## Hangi dosya hangi soruyu yanıtlar

| Soru türü | Dosya |
|---|---|
| Oosit, zigot, bölünme evresi veya blastosist derecelendirme kriterleri; grading vs. ranking | `references/embriyo-oosit-derecelendirme.md` |
| Laboratuvar KPI seçimi/kıyaslaması: kriyoprezervasyon (2012) veya Viyana lab KPI (2017) | `references/lab-kpi.md` |
| Bibliyografik bilgi, DOI, erişim durumu, atıf formatı | `references/kaynaklar.md` |
| Foto + kısa kod (gün, `çözme`, `et`, `3-5`, oosit fotosu, `pn`) ile görsel değerlendirme | `references/foto-degerlendirme-protokolu.md` |

## Fotoğraf + kısa kod

Bir embriyo/oosit fotoğrafının yanına kısa bir kod yazıldığında, tam davranış tanımı için
`references/foto-degerlendirme-protokolu.md` dosyasına bakın:

| Kod | Anlamı |
|---|---|
| `<gün>` (ör. `5`) | O günün kriterleriyle skorla (öneri yok) |
| `çözme <gün> <skor>` (1 foto) | Çözme/warming sonrası değerlendirme |
| `çözme <gün> <skor>` (2 foto) | Çözme hemen sonrası + 1-2 saat sonrası karşılaştırması |
| `<gün> et` | Skor + transfer/dondurma morfolojik uygunluk önerisi |
| `3-5` | Day-3 skoru + Day-5'e devam kararı önerisi |
| Oosit fotosu (kodsuz) | Kalite değerlendirmesi + ICSI önerisi |
| `pn` | Fertilizasyon/PN durumu (öneri yok) |

Bu protokole göre üretilen her transfer/dondurma/ICSI/devam önerisi, protokol dosyasında
tanımlanan zorunlu karar-destek uyarısını birebir taşır ve bu değerlendirmenin bir tanı cihazı
değil, genel görsel analiz olduğunu hatırlatır.

## Uyulması zorunlu iki kural

1. **2025, 2011'in yerini alır.** Grading kriterlerine dair bir soruda 2011 İstanbul
   Konsensusu'nu güncelmiş gibi sunmayın; birincil referans her zaman 2025'tir (2011 yalnızca
   tarihsel karşılaştırma için anılabilir).
2. **ESHRE Atlas telifli içeriktir.** Atlas'tan asla içerik alıntılamayın veya yeniden
   üretmeyin; yalnızca atlas.eshre.eu bağlantısı verin.

## Birincil kaynağı getirmek varsayılan adımdır

Referans dosyalarındaki bilgiler ikincil kaynaklara dayanan özetlerdir. **Şu anki durumda
`embriyo-oosit-derecelendirme.md` dosyasındaki HER satırın `Durum` sütunu ve `lab-kpi.md`
dosyasındaki HER competency/benchmark hücresi "teyit gerekir" notu taşır** — bu "bazı satırlar"
değil, tamamıdır; `lab-kpi.md` şu an hiçbir birincil kaynaktan doğrulanmış sayısal
competency/benchmark değeri içermez.

Bu nedenle, bir grading kriteri veya bir KPI/competency/benchmark değeri sorulduğunda, yerel
özeti doğrudan nihai yanıt olarak sunmak yerine **varsayılan olarak** (yalnızca satır "teyit
gerekir" ile işaretliyse uygulanacak koşullu bir adım değil) WebFetch/WebSearch ile ilgili
DOI veya URL üzerinden birincil kaynağı getirip doğrulayın. Öncelikle denenecek açık erişimli
kopyalar:

- **2025 güncellemesi:** PMC'deki açık erişimli kopya — pmc.ncbi.nlm.nih.gov/articles/PMC12127515/
- **2017 Viyana Konsensusu:** eshre.eu üzerindeki açık erişimli PDF —
  eshre.eu/-/media/sitecore-files/SIGs/Safety-and-quality/The-Vienna-consenus_Lab-KPI.pdf

Tam/birebir orijinal ifade gerektiğinde de aynı adım (birincil kaynağı getirme) uygulanır.
