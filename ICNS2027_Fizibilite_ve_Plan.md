# DO-178C Surecine Yapay Zeka Dahil Edilmesi - ICNS 2027 Fizibilite Raporu ve Calisma Plani

Hazirlanma tarihi: 2026-12-06

## 0. Kisa karar

**Evet, bu projeden paper cikar.** Ancak mevcut haliyle ("AI dahil edilirse neler olur?") soru cok genis ve olculemez. Paper'in kabul edilebilir olmasi icin:

1. Soru, olculebilir 3-4 arastirma sorusuna indirgenmeli.
2. "Model-based olmanin etkisi" ile "AI'nin etkisi" birbirinden ayrilmali (2x2 deney tasarimi, Bolum 5).
3. Kapsam, tam bir DO-178C projesi (SOI 1-4) degil, **hazir SOI 1 seti uzerine kurulan, bir alt sistemin (IVDL, 50 HLR) SOI 2-4 sureclerini kapsayan vaka calismasi** olmali.
4. Ana katki "AI hizlandirir" iddiasi degil, **"AI ciktisini sertifikasyon icin kabul edilebilir hale getirmenin dogrulama maliyeti nedir?"** sorusuna veriyle cevap vermek olmali. Literaturde bu bosluk acik.

**Vaka calismasi kaynagi: ICNI projesinin IVDL (Intra Vehicle Data Link) alt projesi.** IVDL, ayni taraftaki ucaklarin AESA radarlari uzerinden, dusuk tespit/yakalanma olasilikli (LPI/LPD) bir veri baglantisiyla haberlesmesini saglayan bir sistemdir. Calismada kullanilacak SOI 1 plan seti, standartlar ve yazilim bilesenleri IVDL alt projesinden alinacaktir. Bu kullanim icin kurumsal izin mevcuttur. **Kapsam yalnizca DO-178C'dir;** DO-278A, destekleyici belgeler hazir olmadigi icin bu calismanin disindadir.

**SOI 1 belgelerinin rolu: AI'in girdi verisi.** Butun sureci AI'a yaptirabilmek icin AI'i besleyecek yapilandirilmis veri gerekir. Bu veri, DO-178C SOI 1 icin **muhendisler tarafindan tasarlanip yazilmis** sekiz belgeyle saglanir:

- **Planlar:** PSAC (Plan for Software Aspects of Certification), SDP (Software Development Plan), SVP (Software Verification Plan), SCMP (Software Configuration Management Plan), SQAP (Software Quality Assurance Plan)
- **Standartlar:** SRStd (Software Requirements Standard), SDStd (Software Design Standard), SCStd (Software Coding Standard)

Bu insan yazimi SOI 1 seti tum kollarda ayni tutulan sabit girdidir (kontrol degiskeni); AI'in etkisi surecin geri kalaninda (gereksinim, tasarim/model, kod, dogrulama, izlenebilirlik) olculur. Bunun yaninda iki alt calisma yurutulur:

1. **Planlama alt calismasi (R1, Bolum 5.2.1):** AI ayni sekiz belgeyi sistem girdilerinden yazar; taslaklarin inceleme eforu ayri olculur. AI'in yazdigi belgeler ana deneye girdi olarak verilmez.
2. **Belge kalitesi alt calismasi (Bolum 5.2.2):** SOI 1 belgelerinin kalitesinin AI ciktilarini nasil etkiledigi, ayni AI rolleri farkli kalitedeki girdi setleriyle calistirilarak olculur.

**Ikinci paper:** Kurumdaki model-based olmayan mevcut (legacy) safety-critical kodun AI destegiyle MBD'ye cevrilmesi ayri bir calismanin konusudur (Bolum 8.5). Bu paper'da yalnizca Future Work olarak anilir.

Zaman kritik: **abstract son tarihi 15 Aralik 2026, yani 9 gun.** Abstract'ta "beklenen sonuclar" yazilabildigi icin deneyin bitmis olmasi gerekmiyor.

---

## 1. ICNS 2027 cagrisi - ozet

| Konu | Bilgi |
|---|---|
| Konferans | 27th Integrated Communications, Navigation and Surveillance (ICNS) Conference |
| Tarih / yer | 6-8 Nisan 2027, Herndon, Virginia, ABD (yuz yuze sunum zorunlu) |
| Tema | ICNS for Sustainable, Intelligent, and Autonomous Aviation |
| Abstract | 250-750 kelime, **15 Aralik 2026** (son uzatma; uzatma ozellikle AI/ML makaleleri icin yapilmis) |
| Final paper | **28 Subat 2027**, en fazla 15 sayfa, IEEE sablonu zorunlu |
| Yayin | IEEE Xplore, EI/Compendex |
| Gonderim | Oxford Abstracts portali |
| AI politikasi | Yazida AI ile uretilen icerik detayli beyan edilmeli; AI kaynak olarak gosterilemez |
| Tekrar orani | Daha once yayinlanmis icerik en fazla %25 |

Abstract icinde istenen: calismanin amaci, gorevler/yontem/sonuclar (beklenen olabilir), potansiyel faydalar.

### Track uyumu

Cagrida "software" veya "DO-178C" gecmiyor. En yakin track:

- **Birincil: "Safety Assurance, Verification, and Validation of Autonomous Systems Using AI/ML"**
- Yedek: "Special Topics"

Dikkat: Bu track agirlikla "sistemin icindeki AI'nin guvencesi"ni kastediyor. Bizim konu "AI'yi gelistirme surecinde arac olarak kullanmak". Abstract'ta bu farki acikca yazip ICNS'e baglamak gerekiyor:

- Vaka calismasi **ICNI (Integrated Communication, Navigation and Identification) projesinin IVDL alt projesi**. ICNI dogrudan iletisim, navigasyon ve tanimlama alanini kapsadigi icin konferansin CNS odagiyla dogal olarak ortusuyor. Bu, track uyumu icin en guclu argumanimiz; abstract'in ilk paragrafinda vurgulanmali.
---

## 2. Fikrin mantiksal analizi

### 2.1 Guclu yonler

- **Guncel ve bosluk var.** EASA AI Roadmap 2.0 ve Concept Paper'lari, FAA AI Safety Assurance Roadmap (2024) ve EUROCAE WG-114 / SAE G-34 calismalari agirlikla *ucakta calisan ML*'e odakli. *Gelistirme surecinde kullanilan generatif AI araclari* icin kabul edilmis bir DO-330 yeterlilik yolu yok; sektor bunu "AI ciktisi tavsiye niteligindedir, insan tamamen dogrular" seklinde yonetiyor. Bunun maliyetini olcen kontrollu bir calisma bulamadik.
- **Hazir altyapi.** Insan yazimi SOI 1 dokumanlari (PSAC, SDP, SVP, SCMP, SQAP, SRStd, SDStd, SCStd) elinizde. Bu, deneyin en pahali kismini (planlama) ortadan kaldiriyor ve "AI'siz baseline" olarak kullanilabilir.
- **Model-based secimi mantikli.** DO-331 + DO-330 TQL-1 nitelikli kod ureteci (ornek: SCADE KCG) ile kaynak kod inceleme ve bazi kod dogrulama hedefleri icin kredi alinabiliyor. "Code review'daki zaman kaybindan kurtulmak" iddiasi standart tarafindan destekleniyor.

### 2.2 Zayif noktalar ve duzeltmeleri

| # | Sorun | Neden onemli | Duzeltme |
|---|---|---|---|
| Z1 | Soru cok genis ("neler olur?") | Hakem "katki ne?" diye sorar | Bolum 4'teki RQ'lara indirgeyin |
| Z2 | MBD etkisi ile AI etkisi karisiyor | Olculen kazancin kaynagi belirsiz kalir (confounding) | 2x2 faktoriyel tasarim: {MBD, el ile kod} x {AI yok, AI var} |
| Z3 | "Butun sureci yurutmek" | Yaklasik 10 haftalik takvimde (16 Aralik - 28 Subat) SOI 1-4'un tamami gercekci degil | SOI 1 hazir ve sabit girdi olarak kullanilir; deney SOI 2-4 sureclerini kapsar. IVDL'in 50 HLR'sinin tamami iki bilesen grubuna (25 + 25 HLR) bolunur; tum alt sistem deneyde kapsanir (Bolum 5.5) |
| Z4 | Kucuk ornek (az sayida muhendis) | Istatistiksel genelleme yapilamaz, kisi etkisi sonucu bozar | "Exploratory case study" olarak konumlayin; 4 muhendisli Latin kare crossover (Bolum 5.1) |
| Z5 | AI sertifikasyon statusu belirsiz | Hakem "bu ciktiyi otorite kabul eder mi?" diye sorar | Her AI rolunu DO-330 acisindan siniflandirin (Bolum 7); bu tablo kendi basina katki |
| Z6 | LLM tekrarlanabilirligi | Ayni prompt farkli cikti; sonuc tekrarlanamaz | Tum AI'li kollarda ayni arac ve sabit model surumu (Bolum 5.3); Claude Code temperature ayarina izin vermedigi icin determinizm varsayilmaz. Her prompt/cikti konfigurasyon altinda; N=3 tekrar ile varyans olcun |
| Z7 | Deneyi yapanlarin yanliligi | Yazarlar AI'nin basarili cikmasini isteyebilir | Onceden tanimli metrikler, ekilmis hata (seeded defect) seti, bagimsiz gozden gecirici |
| Z8 | AI'nin SCADE modeli uretme yetenegi zayif olabilir; SCADE'in resmi AI entegrasyonu yok | MBD+AI kolu bos cikabilir | Python API uzerinden Claude Code koprusu (Bolum 5.3); pilotta model uretim basarisi olculur. Zayif cikarsa bu da bir bulgudur; AI MBD'de gereksinim, test ve inceleme rolunde kullanilmaya devam eder |
| Z9 | "MBD'nin avantajli oldugunu gostermek" amacli kurgu | Sonucu onceden belirlenmis deney yanlilik suphesi dogurur; "nitelikli kod ureteci kod incelemesini azaltir" zaten bilinen bir sonuc | Hedef MBD'yi kanitlamak degil, iki hipotezi test etmek: AI uretimli model incelemesi, AI uretimli kod incelemesinden ucuz mu (H3) ve AI, MBD'ye giris engelini dusuruyor mu (H4). Sonuc her iki yonde de raporlanir |

### 2.3 "Model-based olmadan da olcmek" fikri hakkinda

Dogru ve gerekli. Dogru cerceve su: **MBD, kod inceleme maliyetini arac yeterliligiyle ortadan kaldiriyor; AI ise el ile kod yazilan yolda kod inceleme maliyetini azaltmaya aday.** Paper'in en carpici sorusu bu olabilir:

> "AI destekli el ile kodlama + AI destekli inceleme, yeterlilikli kod ureteci kullanan MBD yolunun maliyetine ne kadar yaklasiyor, ve bu yaklasmanin sertifikasyon bedeli ne?"

MBD+AI kolunda dogrulama vergisi ortadan kalkmaz, **koddan modele kayar.** AI'in urettigi SCADE modeli insan yazimi bir model gibi DO-331'e gore tam dogrulanir (model incelemesi, simulasyon, model kapsami). KCG'nin TQL-1 niteligi ise kaynak kod dogrulama hedefleri icin kredi saglar (Bolum 7.2). Bu nedenle MBD+AI'in avantaji, model incelemesinin kod incelemesinden ucuz olmasina baglidir; bu, olculecek bir sorudur, varsayim degildir.

Daha guclu cerceve: **"AI, MBD'ye gecisin onundeki engeli dusuruyor mu?"** MBD'nin bilinen maliyeti modelleme becerisi ve arac ogrenme suresidir. AI model uretimini kolaylastiriyorsa, MBD'nin bilinen kod inceleme kredisi AI'in uretim hiziyla birlesir. Sonuc MBD lehine cikarsa bunu veri gosterir; cikmazsa (ornek: AI SCADE modelinde zayif kalirsa) bu da yayinlanabilir bir bulgudur.

---

## 3. Literatur konumlandirmasi (kisa)

- DO-178C ve ekleri: DO-330 (arac yeterliligi), DO-331 (model-based), DO-332 (OO), DO-333 (formal).
- EASA AI Roadmap 2.0 ve AI Concept Paper (Level 1/2); FAA Roadmap for AI Safety Assurance (2024). Ikisi de agirlikla uygulama (ucak icindeki ML) odakli.
- LLM + DO-178C ile dogrudan ilgili az sayida calisma var. Ornek: Sandia/OSTI raporu, LLM ile uretilen unit testleri DO-178C kapsam hedeflerine gore degerlendiriyor ve kucuk/orta modellerin Level C icin yetersiz kaldigini buluyor. Georgia Tech tezinde LLM kodunun kodlama standartlarina uyumu inceleniyor.
- LLM oncesi otomatik test uretimi (ornek: Sun ve ark., gereksinim tabanli avionik test uretimi) karsilastirma zemini sagliyor.
- Sektorde yaygin uygulama: AI araclarini "advisory" tutup DO-330'dan kacinmak.

**Bosluk:** Planlamadan teste kadar ayni proje uzerinde, MBD ve el ile kod yollarini AI'li/AI'siz karsilastiran, dogrulama maliyetini de hesaba katan kontrollu bir calisma bulunamadi. (Abstract'tan once IEEE Xplore ve arXiv'de "LLM AND (DO-178C OR airborne software OR MC/DC)" aramasini bir kez daha yapin.)

---

## 4. Arastirma sorulari ve hipotezler

- **RQ1 (verimlilik):** AI destegi, DO-178C yasam dongusu surecleri bazinda (gereksinim, tasarim/model, kod, dogrulama) efor ve takvimi ne kadar degistirir?
- **RQ2 (kalite):** AI destegi, gereksinim ve kod kalitesini ve hata kacirma oranini nasil etkiler?
- **RQ3 (dogrulama vergisi):** AI ciktisini DO-178C hedeflerine uygun kabul edilebilir hale getirmek icin gereken insan dogrulama eforu nedir? Net kazanc pozitif mi?
- **RQ4 (MBD vs AI):** El ile kod + AI yolu, yeterlilikli kod ureteci kullanan MBD yoluna kiyasla nerede durur? AI uretimli bir modeli incelemek, AI uretimli kodu incelemekten ucuz mu? AI, MBD'ye giris engelini (model uretim eforu) dusuruyor mu?
- **RQ5 (planlama alt calismasi):** AI'a yazdirilan SOI 1 belgelerini (PSAC, SDP, SVP, SCMP, SQAP, SRStd, SDStd, SCStd) kabul edilebilir hale getirmek icin gereken inceleme eforu ve bulgu profili nedir?
- **RQ6 (belge kalitesinin etkisi):** SOI 1 belgelerinin kalitesi, AI'in surecin geri kalanindaki ciktilarinin (gereksinim, kod/model, test, izlenebilirlik) kalitesini ve dogrulama vergisini nasil etkiler? Hangi belge en buyuk etkiye sahiptir?

Hipotezler:
- H1: AI, uretim eforunu (yazim) belirgin azaltir; ancak dogrulama vergisi bu kazancin onemli kismini geri alir.
- H2: En yuksek net kazanc test vakasi uretimi ve izlenebilirlikte, en dusuk net kazanc kod uretiminde olur.
- H3: MBD+AI kolunda dogrulama vergisi koddan modele kayar; AI uretimli modelin incelemesi (saat/HLR), AI uretimli kodun incelemesinden (saat/HLR) dusuktur.
- H4: AI, MBD kolunda model uretim eforunu azaltarak MBD'ye giris engelini dusurur.
- H5: AI'in yazdigi SOI 1 belgelerinin incelemesi, yazim kazancinin onemli kismini geri alir; AI'in bu belgelerde en zayif oldugu alan projeye ozgu kararlardir (DAL gerekcesi, bagimsizlik, sertifikasyon otoritesiyle mutabakat).
- H6: AI ciktilarinin kalitesi, girdi olarak verilen SOI 1 belgelerinin kalitesiyle artar. En buyuk etki, AI ciktisini dogrudan kisitlayan standartlardan (SRStd, SDStd, SCStd) gelir; planlarin (ozellikle SVP ve SDP) etkisi surec adimlari ve dogrulama ciktilari uzerinde gorulur.

---

## 5. Deney tasarimi

### 5.1 2x2 faktoriyel duzen

| | AI yok | AI var |
|---|---|---|
| **El ile kod (C, MISRA C:2012)** | Kol A (baseline) | Kol B |
| **Model-based (SCADE benzeri, nitelikli kod ureteci)** | Kol C | Kol D |

Tum kollar IVDL alt projesinin ayni, insan yazimi SOI 1 setini (PSAC, SDP, SVP, SCMP, SQAP, SRStd, SDStd, SCStd) ve sistem gereksinimlerini kullanir. AI'li kollarda bu sekiz belge AI'a baglam (girdi verisi) olarak verilir; SRStd, SDStd ve SCStd ayni zamanda prompt kisiti ve inceleme checklist'i olarak kullanilir.

### 5.1.1 Muhendis sayisi ve atama: 4 gelistirici, Latin kare crossover

Bu tur calismalarda en buyuk karistirici faktor muhendisin kendisidir (deneyim, hiz, AI'ya yatkinlik). Kisi basina tek kol atanirsa kollar arasi fark ile kisiler arasi fark ayrilamaz. Bu nedenle olcum acisindan en mantikli duzen:

- **4 gelistirici muhendis** (E1-E4)
- **IVDL'den karmasikligi benzer 2 bilesen** (F1, F2)
- **2 periyot** (her biri 13 is gunu, yaklasik 2.5 hafta; periyot etkisinin takvimle karismamasi icin is gunu sayilari esit tutulur)
- Her muhendis 2 kol yurutur: **biri AI'li biri AI'siz, biri MBD biri el ile kod**

| Muhendis | Periyot 1 (F1) | Periyot 2 (F2) |
|---|---|---|
| E1 | A: El ile kod, AI yok | D: MBD, AI var |
| E2 | B: El ile kod, AI var | C: MBD, AI yok |
| E3 | C: MBD, AI yok | B: El ile kod, AI var |
| E4 | D: MBD, AI var | A: El ile kod, AI yok |

Bu duzenin olcume katkisi:

- Her kol **iki kez** (iki farkli muhendis, iki farkli bilesen) yurutulur; tek gozlemle sonuc cikarma riski kalkar.
- Her muhendis hem AI'li hem AI'siz calisir; AI etkisi **muhendis icinde** (within-subject) karsilastirilabilir.
- Her kol her periyotta bir kez yer alir; ogrenme etkisi (ikinci periyotta herkesin hizlanmasi) kollar arasinda dengelenir.
- Her bilesen dort kolun hepsiyle gelistirilir; bilesen zorlugu farki dengelenir.

Ek roller (gelistirici kollara katilmaz):

- **1 bagimsiz inceleyici/dogrulayici:** Tum kollarin ciktilarini ayni checklist ile inceler, ekilmis hata tespitini puanlar. Kollara kor (blind) olmasi icin artefaktlarda AI kullanim izleri temizlenir. DO-178C bagimsizlik gerekliligini de temsil eder.
- **1 metrik/analiz sorumlusu:** Ekilmis hata setini hazirlar ve artefaktlara ekler (gelistiricilerden ve inceleyiciden gizli, Bolum 5.6), zaman kayitlarini toplar, NEK hesaplar. Hata setini bildigi icin gelistirici olamaz. Planlama alt calismasinda (Bolum 5.2.1) AI'a PSAC ve standart taslaklarini da bu kisi urettirir.

**Toplam: 6 kisi.** Muhendis on kosullari: dordunun de hem C hem SCADE/MBD deneyimi olmali (crossover bunu gerektirir); baslangicta kisa bir deneyim anketi (C, MBD, AI araci, DO-178C deneyim yili) alinip sonuclarda raporlanmali.

Kaynak az ise geri cekilme secenekleri (olcum gucu azalarak):

| Ekip | Duzen | Kayip |
|---|---|---|
| 4 + 2 | Yukaridaki Latin kare | Onerilen |
| 2 + 1 | Her muhendis 4 kolun 2'sini, 2 periyotta; kollar tek gozlemli | Kisi etkisi kismen dengelenir, kol basina 1 gozlem |
| 4 + 0 | Inceleme ve metrik rolu gelistiricilere dagitilir | Bagimsizlik ve korluk kaybolur; hakem itirazi yuksek |

### 5.2 Vaka calismasi: ICNI projesinin IVDL alt projesi

Vaka calismasi **ICNI projesinin IVDL alt projesinden** secilen iki yazilim bileseni (F1, F2) uzerinde yurutulur. Insan yazimi SOI 1 baseline'i (PSAC, SDP, SVP, SCMP, SQAP, SRStd, SDStd, SCStd) IVDL'den alinir; kurumsal kullanim izni mevcuttur.

Bilesen secim kriterleri:

- Iki bilesen benzer buyuklukte ve karmasiklikta olmali (HLR sayisi, karar noktasi sayisi yakin).
- IVDL'in **50 HLR'si** iki bilesen grubuna bolunur: **F1 = 25 HLR, F2 = 25 HLR**. Boylece deney bir ornek parca degil, IVDL alt sisteminin tamami uzerinde yurutulur. Bu, paper'daki en guclu iddiadir ("tum bir alt sistem, dort kol, iki tekrar").
- Bolmenin nedeni: Ayni muhendis ayni gereksinimleri iki kez gelistiremez (ikinci seferde cozumu bildigi icin hizlanir). Iki ayri grup sayesinde her muhendis iki farkli kolu iki farkli parcada yurutur; boylece AI etkisi kisi etkisinden ayrilir (Bolum 5.1.1).
- Bolme kriteri: iki grubun karar noktasi sayisi, durum makinesi icerigi ve beklenen LLR sayisi yakin olmali. Fonksiyonel olarak bagli HLR'ler ayni grupta kalmali.
- 25 HLR, bir periyoda (yaklasik 2.5 hafta) sigma sinirina yakindir. Pilot haftasinda kisi basi HLR/gun hizi olculur; yetismeme riski varsa her grup oncelik sirali fonksiyonlara bolunur ve son fonksiyon dort kolda birlikte kesilir.
- Durum makinesi ve sayisal/mantiksal kosullar icermeli ki yapisal kapsam ve MC/DC anlamli olsun.
- Veri baglantisi yazilimlarinda tipik aday turleri: mesaj cozumleme ve dogrulama, baglanti durum yonetimi (state machine), zamanlama/zaman asimi denetimi, hata tespiti ve raporlama.
- Bilesenler hem el ile koda hem MBD'ye uygun olmali (asiri donanim bagimli surucu kodu MBD koluna uymaz).

### 5.2.1 SOI 1'in rolu ve planlama alt calismasi (R1)

SOI 1 seti, muhendisler tarafindan tasarlanip yazilmis sekiz belgeden olusur:

| Belge | Tur | AI'a girdi olarak islevi |
|---|---|---|
| PSAC | Plan | Sertifikasyon temeli, DAL, uygulanacak hedefler, arac kullanimi ve yeterlilik kararlari |
| SDP | Plan | Gelistirme yasam dongusu, ortam, gereksinim/tasarim/kod surecleri ve gecis kriterleri |
| SVP | Plan | Inceleme, analiz ve test yontemleri, kapsam kriterleri, bagimsizlik |
| SCMP | Plan | Konfigurasyon kalemleri, baseline, degisiklik kontrolu (AI prompt/cikti kayitlari dahil) |
| SQAP | Plan | Surec uyum denetimleri, gecis kriteri kontrolleri |
| SRStd | Standart | HLR/LLR yazim kurallari; R2 icin dogrudan kisit ve checklist |
| SDStd | Standart | Mimari/tasarim ve model kurallari; R3 (model) icin dogrudan kisit |
| SCStd | Standart | Kodlama kurallari (MISRA C:2012 uyarlamasi); R3 (kod) icin dogrudan kisit |

SOI 1 seti uc ayri sekilde kullanilir:

| Katman | Ne yapilir | Ne olculur |
|---|---|---|
| Ana deney (SOI 2-4) | Insan yazimi SOI 1 seti tum kollarda ayni sabit girdidir. AI'li kollarda AI'a baglam olarak verilir | Gereksinim, model/kod, dogrulama ve izlenebilirlik sureclerinde AI etkisi (M1-M17, NEK) |
| Planlama alt calismasi (R1) | AI, ayni sistem girdilerinden (sistem gereksinimleri, DAL, proje bilgileri) sekiz SOI 1 belgesinin tamamini (PSAC, SDP, SVP, SCMP, SQAP, SRStd, SDStd, SCStd) yazar. Bagimsiz inceleyici taslaklari SOI 1 checklist'iyle inceler; taslaklar kabul edilebilir hale gelene kadar duzeltilir | Uretim eforu (prompt dahil), inceleme eforu, inceleme tur sayisi, bulgu sayisi ve turu, mevcut insan belgesinden sapma (eksik/fazla/celisen madde) |
| Belge kalitesi alt calismasi (Bolum 5.2.2) | Ayni AI rolleri, kalitesi farkli SOI 1 girdi setleriyle calistirilir | Girdi kalitesinin AI cikti kalitesine ve dogrulama vergisine etkisi (M21-M23) |

Kurallar:

- AI'in yazdigi belgeler **ana deneye girdi olarak verilmez.** Verilirse girdi kalitesinin etkisi ile AI'in surec icindeki etkisi birbirine karisir. Bu belgeler yalnizca belge kalitesi alt calismasinda (Bolum 5.2.2) kontrollu bir girdi seviyesi olarak kullanilir.
- Inceleme bulgulari belge bazinda raporlanir; boylece AI'in hangi belge turunde (plan vs standart) daha zayif oldugu gorulur.
- Mevcut sekiz insan belgesinin yazim eforu kurum kayitlarinda varsa baseline olarak kullanilir. Yoksa yalnizca inceleme eforu ve bulgu profili raporlanir; bu bir sinirlama olarak yazilir.
- Alt calisma, hazirlik doneminde ve ana deneyden bagimsiz yurutulur; 4 gelistiricinin eforunu kullanmaz.
- Beklenen bulgu: Planlama verisinin kalitesi AI destekli gelistirmenin on kosuludur. DO-178C'nin planlamayi zorunlu tutmasi, AI'in denetlenebilir calismasi icin dogal bir zemin olusturur.

### 5.2.2 Belge kalitesi alt calismasi: SOI 1 kalitesi AI'i nasil etkiler?

Amac: SOI 1 belgelerinin kalitesinin, AI'in surecin geri kalanindaki ciktilarini nasil etkiledigini olcmek (RQ6, H6). Ana deneyde girdi sabit oldugu icin bu soru ayri ve kontrollu bir duzenle cevaplanir.

**Girdi seviyeleri:**

| Seviye | AI'a verilen girdi | Kaynak |
|---|---|---|
| Q0 | Yalnizca sistem gereksinimleri; SOI 1 belgesi yok | - |
| Q1 | AI'in yazdigi, incelenmemis SOI 1 taslaklari | Planlama alt calismasi (R1) ilk taslak surumu; incelemeden once konfigurasyon altina alinir |
| Q2 | Insan yazimi, onayli SOI 1 seti | IVDL (ana deneyle ayni) |
| Q2-x (opsiyonel) | Q2'den tek bir belge cikarilmis set (ornek: SCStd'siz, SVP'siz) | Belge bazinda etki (ablation) |

**Yurutme:**

- F1 ve F2'den, ana deneyde kullanilan gereksinimlerle ayni olan 20 HLR'lik bir ornek secilir (grup basina 10, karmasiklik dagilimi temsil edilir).
- R2 (LLR yazimi), R3 (el ile kod ve SCADE modeli), R4 (test vakasi) ve R6 (izlenebilirlik) rolleri, gelistirici mudahalesi olmadan, ana deneyle ayni dondurulmus Claude Code yapilandirmasiyla her seviye icin N=3 kez calistirilir.
- Calistirmalari metrik sorumlusu betiklerle yurutur; 4 gelistiricinin eforunu kullanmaz.
- Ciktilar mumkun oldugunca otomatik olculur (statik analiz, kapsam araci, mutasyon testi, altin izlenebilirlik matrisi). Insan degerlendirmesi gereken olcumler (M5, M15, M23) icin bagimsiz inceleyici, girdi seviyesine kor olarak ornekleme ile inceleme yapar.
- Girdi hatalari (Bolum 5.6) bu ornekte de bulunur; AI'in hatali sistem gereksinimini hangi girdi seviyesinde fark ettigi kaydedilir.

**Belge kalitesinin olculmesi:** Her SOI 1 belgesine (Q1 ve Q2) DO-178C Bolum 11 icerik gereklerine dayanan bir checklist ile kalite skoru verilir (M21): eksik bolum, belirsiz/dogrulanamaz kural, ic celiski, diger belgelerle tutarsizlik. Boylece "kalite" seviye etiketi degil, olculen bir degisken olur ve AI cikti kalitesiyle iliskisi gosterilebilir.

**Beklenen sekil:** Girdi seviyesine (Q0 -> Q1 -> Q2) gore AI cikti kalitesi ve dogrulama vergisi egrisi; belge bazinda ablation ile hangi belgenin en buyuk etkiyi yarattigi. Paper'in tartisma bolumundeki "planlama verisi AI icin on kosuldur" iddiasini veriyle destekleyen bolum budur.

DAL: IVDL bileseninin gercek DAL'i esas alinir. Takvim izin verirse en az bir bilesende MC/DC (DAL A/B) uygulanmasi, paper'in degerini artirir; aksi halde DAL C kapsam kriterleri (statement + decision) kullanilir ve bu sinirlama raporlanir.

### 5.3 Arac onerileri

| Rol | Birincil oneri | Alternatif |
|---|---|---|
| Model-based gelistirme | **Ansys SCADE Suite + KCG** (DO-330 TQL-1 nitelikli kod ureteci; kurumda lisans mevcut) | - |
| AI - SCADE koprusu (D kolu) | **Claude Code + SCADE Suite Python API** (`ansys-scade-apitools`, `create` modulu). SCADE'in resmi Claude/MCP entegrasyonu yok; Claude modeli Python betikleriyle olusturur/gunceller, ince bir MCP sarmalayici veya skill ile standart islemler (operator olustur, baglanti kur, model kontrolu, KCG calistir) sabitlenir | AI'nin SCADE textual/XML ciktisini dogrudan uretmesi (daha kirilgan) |
| Statik analiz / kodlama standardi | Mevcut MISRA araciniz (ornek: Polyspace, PC-lint, Cppcheck MISRA addon) | - |
| Yapisal kapsam | Mevcut kapsam araciniz (ornek: VectorCAST, LDRA, gcov/gcovr DAL C icin) | - |
| Test etkinligi | Mutasyon testi (ornek: Mull, mutate_cpp) | - |
| Gereksinim/izlenebilirlik | Mevcut aracınız veya CSV tabanli izlenebilirlik matrisi | - |
| AI (B ve D kollari, planlama alt calismasi) | **Tum AI'li kollarda ayni arac: Claude Code**, sabit model surumu, ayni dondurulmus yapilandirma (sistem promptu, skill'ler, prompt sablonlari). B kolunda SCADE koprusu kullanilmaz; diger her sey D koluyla aynidir. Tum prompt ve ciktilar loglanir. Claude Code temperature ayarina izin vermez; bu nedenle determinizm varsayilmaz ve tekrarlanabilirlik N=3 ile olculur (M16) | Ikinci bir model ile kucuk karsilastirma (opsiyonel) |

B ve D kollarinin ayni araci kullanmasi zorunludur: Aksi halde AI etkisi ile arac etkisi birbirinden ayrilamaz.

Sertifikasyon zinciri (D kolu): AI modeli API uzerinden kurar, model insan yazimi bir model gibi DO-331'e gore tam dogrulanir (model incelemesi, simulasyon, model kapsami), kod KCG ile uretilir ve kaynak kod dogrulama kredisi KCG'nin TQL-1 niteliginden gelir (Bolum 7.2). AI'nin kendisi niteliklendirilmez; model dogrulama eforu D kolunun dogrulama vergisidir (M17). Yani dogrulama vergisi D kolunda koddan modele kayar.

Kopru gelistirme notlari:
- Kopru, tum kollarda ayni surumle kullanilmak uzere deney oncesi dondurulur ve konfigurasyon kalemi olarak kaydedilir.
- Kopru gelistirme eforu deney eforuna katilmaz, ayri raporlanir (tek seferlik yatirim).
- `ansys-scade-apitools` surumu ve kurumdaki SCADE Suite surumu ile uyumu hazirlik haftasinda dogrulanmalidir.

### 5.4 AI rolleri (her kolda ayni sekilde tanimli)

R1 yalnizca planlama alt calismasinda (Bolum 5.2.1) kullanilir; ana deneyde AI'li kollar R2-R6 rollerini kullanir.

| Kod | AI rolu | DO-178C sureci | Ciktinin statusu |
|---|---|---|---|
| R1 | SOI 1 belge taslagi: PSAC, SDP, SVP, SCMP, SQAP, SRStd, SDStd, SCStd (yalnizca alt calismalar) | Planlama (Tablo A-1) | Taslak, bagimsiz incelenir; ana deneye girdi olmaz, belge kalitesi alt calismasinda Q1 girdisi olur |
| R2 | HLR/LLR yazimi ve kalite incelemesi (belirsizlik, test edilebilirlik) | Gereksinim (A-2, A-3, A-4) | Taslak + inceleme bulgusu |
| R3 | Kod veya model uretimi | Kodlama/tasarim (A-2, A-5) | Gelistirme ciktisi, tam dogrulanir |
| R4 | Gereksinim tabanli test vakasi/proseduru uretimi | Dogrulama (A-6, A-7) | Dogrulama ciktisi, kritik nokta |
| R5 | Checklist tabanli inceleme asistani | Dogrulama (A-3..A-5) | Ikinci goz, bagimsizligi yerine gecmez |
| R6 | Izlenebilirlik linki onerisi | A-3, A-4, A-5, A-6 | Oneri, insan onayli |

### 5.5 Tam alt sistem kapsami ve olcek egrisi

IVDL 50 HLR oldugu icin cekirdek deney alt sistemin tamamini kapsar; ayri bir olcek izine gerek kalmaz. Onceki surumdeki olcek izi su sekilde cekirdek deneye katildi:

- Mevcut IVDL izlenebilirlik matrisi ve gereksinim inceleme kayitlari "altin standart" olarak kullanilir (M12 precision/recall).
- AI'li kollarda R2, R4 ve R6 ciktilari ayni prompt ile N=3 kez uretilir; tekrarlanabilirlik (M16) 50 HLR'nin tamami uzerinden raporlanir. Gelistirici yalnizca ilk calistirmanin ciktisiyla calisir; ek iki calistirmayi metrik sorumlusu yurutur ve bu tekrarlarin suresi **M1 ve NEK eforuna katilmaz.**
- Sonuc cumlesi: "50 HLR'lik bir alt sistemin tamaminda AI, surec X'te Y saat tasarruf, Z saat dogrulama vergisi getirdi."

Ayrica deneyden **olcek egrisi** cikarilir: bilesen gruplari icindeki fonksiyonlar buyukluge gore siralanip (kucuk/orta/buyuk) efor ve NEK'in HLR sayisiyla nasil degistigi gosterilir. MBD ile el ile kod yolunun maliyet egrilerinin kesisim noktasi, paper'in en carpici sekli olabilir.

Not: Sonuclarin etkileyici olmasi tasarimdan gelmeli, secimden degil. Metrikler ve analiz plani deney baslamadan yazili olarak sabitlenmeli (Z7).

### 5.6 Ekilmis hata (seeded defect) seti

Kalite metriklerini nesnel yapmak icin her bilesen grubuna (F1, F2) onceden belirlenmis yaklasik 20 hata eklenir. Hatalar metrik sorumlusu tarafindan hazirlanir; gelistiricilerden ve bagimsiz inceleyiciden gizlidir. Hatalar iki turdur ve eklenme yeri farklidir:

| Tur | Ornek | Nereye, ne zaman eklenir | Sayi (grup basina) |
|---|---|---|---|
| Girdi hatalari | Gereksinim celiskisi, eksik sinir durumu, belirsiz ifade | Deney oncesi, tum kollara verilen ortak sistem gereksinimlerine. Dort kolda aynidir | ~8 |
| Artefakt hatalari | Yanlis histerezis, off-by-one, tip donusumu, olu kod, izlenebilirlik kopuklugu | Her kolun kendi urettigi LLR, kod veya modele, **bagimsiz incelemeden hemen once** metrik sorumlusu ekler. Her kolda ayni hata kategorileri ve ayni sayi kullanilir; yalnizca konum artefakta uyarlanir. MBD kolunda hatalar modele eklenir | ~12 |

Hangi kolun hangi hatayi hangi asamada yakaladigi kaydedilir (M7, M8). Girdi hatalari gelistiricinin ve AI'in hatali girdiyi fark edip etmedigini, artefakt hatalari ise incelemenin etkinligini olcer. Eklenen hatalar sonrasinda geri alinir ve bu islem konfigurasyon kaydina yazilir.

---

## 6. Metrik onerileri

### 6.1 Verimlilik

| Metrik | Tanim | Nasil olculur |
|---|---|---|
| M1 Surec eforu | Her surec icin adam-saat (planlama, HLR, LLR/model, kod, inceleme, test, izlenebilirlik) | Gunluk zaman kaydi, surec etiketiyle |
| M2 Takvim suresi | Surec baslangicindan "kabul edildi" durumuna kadar gecen sure | Konfigurasyon yonetimi kayitlari |
| M3 Iterasyon sayisi | Bir artefaktin onaya kadar kac inceleme turu gectigi | Inceleme kayitlari |
| M4 Inceleme eforu yogunlugu | Kod incelemesi: saat/KLOC; model incelemesi: saat/model dugum | Inceleme kayitlari |

### 6.2 Kalite

| Metrik | Tanim |
|---|---|
| M5 Gereksinim kalite skoru | Belirsiz kelime, test edilemez ifade, birlesik gereksinim sayisi (EARS / INCOSE kurallarina gore checklist) |
| M6 Standart ihlal yogunlugu | MISRA ihlali / KLOC; model standardi ihlali / model |
| M7 Ekilmis hata yakalama orani | Yakalanan ekilmis hata / toplam ekilmis hata, asama bazinda |
| M8 Hata kacirma orani | Bir sonraki asamaya kacan hata / toplam hata |
| M9 Yapisal kapsam (ilk tur) | Ek test yazilmadan once ulasilan statement/decision/MC/DC orani |
| M10 Kapsam boslugu sayisi | Ek analiz/test gerektiren kapsanmamis yapilar |
| M11 Test etkinligi | Mutasyon skoru (oldurulen mutant / toplam mutant). El ile kod kollarinda el ile yazilan C koduna, MBD kollarinda KCG'nin urettigi C koduna uygulanir; boylece dort kol ayni seviyede (kaynak kod) karsilastirilir |
| M12 Izlenebilirlik dogrulugu | AI'nin onerdigi linklerin precision/recall degeri (altin standart: insan matrisi) |

### 6.3 AI'ya ozgu metrikler

| Metrik | Tanim |
|---|---|
| M13 Kabul orani | Duzeltmesiz kabul edilen AI ciktisi / toplam AI ciktisi |
| M14 Duzeltme orani | Kismen duzeltilerek kabul edilen ciktilarin orani ve duzeltme buyuklugu |
| M15 Halusinasyon orani | Gereksinimde olmayan davranis, var olmayan API/sinyal, yanlis standart referansi iceren ciktilar |
| M16 Tekrarlanabilirlik | Ayni prompt N=3 calistirmada ciktilar arasi fark (ornek: test vakasi kumesinin Jaccard benzerligi, kodda diff satir orani) |
| M17 Dogrulama vergisi (Verification Tax) | AI ciktisini kabul etmek icin harcanan insan dogrulama eforu. Artefakt bazinda ayri raporlanir: B kolunda kod incelemesi, D kolunda model incelemesi (H3 karsilastirmasi icin saat/HLR olarak normalize edilir) |

### 6.4 Bilesik ana metrik

Paper'in manset metrigi olarak onerilen:

```
Net Efor Kazanci (NEK) = (E_baseline - (E_uretim_AI + E_dogrulama_AI)) / E_baseline
```

- E_baseline: Ayni surecin, ayni gelistirme yolundaki (el ile kod veya MBD) AI'siz koldaki toplam eforu, HLR basina normalize (B icin A, D icin C)
- E_uretim_AI: AI ile uretim eforu (prompt yazma dahil)
- E_dogrulama_AI: M17

NEK > 0 ise AI net kazanc saglar. Surec bazinda (R1..R6) ayri ayri raporlanir. Kaliteyi dengelemek icin NEK her zaman M7/M8 ile birlikte verilir; kalite dususu varsa kazanc "kosullu" olarak isaretlenir.

### 6.5 Sertifikasyon seviyesi metrikleri

| Metrik | Tanim |
|---|---|
| M18 Hedef karsilama | Tablo A-1..A-10 hedeflerinden kac tanesine AI'nin katki verdigi, kacinda AI ciktisinin bagimsiz dogrulama gerektirdigi |
| M19 Arac yeterlilik etkisi | Her AI rolunun DO-330 kriterine (1/2/3) ve TQL'e gore siniflandirilmasi; yeterlilik gerekmeyen roller orani |
| M20 SQA bulgu sayisi | Kollar arasinda surec uyumsuzlugu bulgulari (plan disi uygulama vb.) |

### 6.6 Belge kalitesi metrikleri (Bolum 5.2.2)

| Metrik | Tanim |
|---|---|
| M21 SOI 1 belge kalite skoru | Her belge icin DO-178C Bolum 11 icerik checklist'ine gore skor: eksik bolum, belirsiz/dogrulanamaz kural, ic celiski, belgeler arasi tutarsizlik |
| M22 Standart kural uyum orani | AI ciktisinda SRStd/SDStd/SCStd kurallarina uyan madde orani (kod icin statik analiz, gereksinim ve model icin checklist) |
| M23 Girdi kalitesi duyarliligi | Girdi seviyesi (Q0/Q1/Q2) ve M21 skoruna gore AI cikti kalitesindeki (M5, M6, M9, M11, M12, M15, M22) ve tahmini dogrulama vergisindeki degisim |

---

## 7. Metriklerin sisteme ve surece etkileri

"Bu metrikleri toplamak ve AI'yi surece sokmak sistemde neyi degistirir?" sorusunun cevabi:

### 7.1 Plan dokumanlarina etkisi (SOI 1)

- **PSAC:** AI kullanimi "arac" olarak beyan edilmeli. Her AI rolu icin yeterlilik gerekip gerekmedigi gerekcelendirilmeli. Kullanilmasi otoriteyle Issue Paper / CRI konusu olabilir.
- **SDP / SVP:** AI'nin hangi adimda kullanildigi, ciktisinin nasil dogrulanacagi ve bagimsizligin nasil korunacagi yazilmali.
- **SCMP:** Model surumu, prompt sablonlari, sistem promptlari ve AI ciktilari **konfigurasyon kalemi** olur. Bu, mevcut CM surecine yeni bir yuk getirir.
- **SQAP:** AI kullaniminin plana uygunlugunun denetimi eklenir.

Yani metrikleri toplamak icin yapilan kayit (prompt log, efor kaydi) ayni zamanda sertifikasyon kaniti haline gelir. Bu, paper icin onemli bir bulgu: **olcum altyapisi = yeni yasam dongusu verisi.**

### 7.2 Arac yeterliligi (DO-330) etkisi

| Durum | DO-330 sonucu |
|---|---|
| AI ciktisi (kod, test) insanlar tarafindan tamamen ve bagimsiz dogrulaniyor | Yeterlilik gerekmez; ancak dogrulama vergisi (M17) maksimumdur |
| AI, bir dogrulama adimini ortadan kaldiriyor veya azaltiyor (ornek: AI incelemesi insan incelemesinin yerine geciyor) | Yeterlilik gerekir (Kriter 2 veya 3). Deterministik olmayan LLM icin bugun pratik olarak mumkun degil |
| AI, yeterlilikli araclarin (kod ureteci, kapsam araci) girdisini uretiyor | Girdinin (model, test) kendisi dogrulanmalidir; aracin kredisi girdinin dogrulugunu garanti etmez |

Sonuc: Bugunku cercevede AI'nin kazanci, ancak **dogrulama vergisi uretim kazancindan kucukse** gercek olur. M17 ve NEK bu yuzden merkezi.

**KCG kredisinin siniri (MBD kollari):** KCG'nin TQL-1 niteligi, kaynak kodun dogrulanmasina iliskin Tablo A-5 hedefleri icin kredi saglar (kodun LLR'ye ve standartlara uyumu, izlenebilirligi, dogrulugu ve tutarliligi gibi). Model dogrulamasini (DO-331 model incelemesi, simulasyon, model kapsami) ve EOC testlerini ortadan kaldirmaz. Kredilendirilen hedeflerin tam listesi KCG yeterlilik kitinden ve IVDL PSAC'indan alinip paper'da tablo olarak verilmelidir; hakem "kod incelemesinden kurtarir" ifadesinin hangi hedeflere karsilik geldigini soracaktir.

### 7.3 Bagimsizlik ve rol etkisi

- AI'nin hem ureten hem inceleyen oldugu durumda bagimsizlik (DAL A/B'de gereken) saglanmis sayilmaz. Ayni modelin iki rolde kullanimi ortak mod hatasi riskidir.
- M5/M7/M15 sonuclari, hangi rollerde AI'ye "ikinci goz" olarak guvenilebilecegini gosterir; ancak bunlar bagimsiz insan incelemesinin yerine gecmez.

### 7.4 Olcumun kendi yan etkileri

- **Goodhart etkisi:** Kabul orani (M13) hedef haline gelirse muhendisler AI ciktisini yuzeysel inceleyebilir. Bu yuzden M13 her zaman M7/M8 ile birlikte raporlanmali.
- **Otomasyon yanliligi (automation bias):** AI'li kolda inceleyicinin AI'nin buldugu hatalara odaklanip kendisinin aramayi birakmasi. Ekilmis hata seti bunu gorunur kilar.
- **Gozlemci etkisi:** Zaman kaydi tutmak eforu biraz artirir; tum kollarda ayni yontemle tutulursa karsilastirma bozulmaz.

### 7.5 Beklenen sistem etkisi (hipotez duzeyinde)

| Surec | El ile kod + AI | MBD + AI |
|---|---|---|
| Planlama | Taslak hizlanir, inceleme ayni kalir | Ayni |
| Gereksinim | Kalite incelemesi hizlanir; halusinasyon riski orta | Ayni |
| Planlama (alt calisma) | AI sekiz SOI 1 belgesini yazar; inceleme eforu yazim kazancinin bir kismini geri alir | Ayni |
| Belge kalitesi | Dusuk kaliteli SOI 1 girdisiyle AI ciktisinda standart ihlali ve halusinasyon artar, dogrulama vergisi yukselir | Ayni; SDStd'nin model kurallari model kalitesini belirler |
| Tasarim/kod | Yazim hizlanir, kod incelemesi hala gerekli | Model uretiminde AI zayif olabilir; kod incelemesi KCG ile kredilendirilir, dogrulama vergisi model incelemesine kayar |
| Test | En buyuk net kazanc beklenir; kapsam bosluklari kalir | Model seviyesinde test uretimi, benzer kazanc |
| Izlenebilirlik | Yuksek kazanc, insan onayi sart | Ayni |

---

## 8. Uygulanabilirlik

### 8.1 Zaman

| Asama | Tarih | Cikti |
|---|---|---|
| Abstract | 6-15 Aralik 2026 | 250-750 kelimelik abstract, Oxford Abstracts'a gonderim |
| Hazirlik | 16 Aralik - 1 Ocak | IVDL'den F1/F2 secimi, sistem gereksinimleri, ekilmis hata seti, metrik formlari, AI prompt sablonlari, arac kurulumlari, Claude Code - SCADE Python API koprusu, deneyim anketi. Yilbasi tatili nedeniyle efektif sure kisadir; kopru ilk is olarak kurulur |
| Planlama alt calismasi (R1) | 16 Aralik - 1 Ocak | AI'a sekiz SOI 1 belgesinin (PSAC, SDP, SVP, SCMP, SQAP, SRStd, SDStd, SCStd) yazdirilmasi, bagimsiz inceleme, efor ve bulgu kaydi (Bolum 5.2.1); belgelere M21 kalite skorunun verilmesi |
| Pilot | 4-6 Ocak (3 is gunu) | Kucuk bir alt fonksiyonla tum kollarin denemesi, HLR/gun hizinin olculmesi, F1/F2 boyutunun kesinlesmesi |
| Deney periyot 1 | 7-25 Ocak (13 is gunu) | 4 muhendis, F1, 4 kol paralel |
| Deney periyot 2 | 26 Ocak - 11 Subat (13 is gunu) | 4 muhendis, F2, kollar capraz |
| Erken yazim | 15 Ocak - 11 Subat | Introduction, Background, Related Work, Method bolumleri deney surerken yazilir |
| Belge kalitesi alt calismasi | 26 Ocak - 16 Subat | Calistirmalar periyot 2 boyunca metrik sorumlusu tarafindan (otomatik); olcum ve kor ornekleme incelemesi 12-16 Subat (Bolum 5.2.2) |
| Analiz | 12-18 Subat | Metrik hesaplari, olcek egrisi, tablolar, grafikler |
| Yazim | 18-25 Subat | Results ve Discussion, ic inceleme |
| Gonderim | 28 Subat 2027 | Final paper |
| Sunum | Mart 2027 | Slaytlar, prova |
| Konferans | 6-8 Nisan 2027 | Yuz yuze sunum |

Deney penceresi yaklasik 5 hafta (iki periyot x 13 is gunu); bunun icin pilot yilbasindan hemen sonraya cekildi ve yazimin yarisi deneyle paralel yapiliyor. Periyotlarin is gunu sayilari bilerek esitlendi (crossover tasariminda periyot etkisinin takvim farkiyla karismamasi icin).

Kapasite notu: Muhendis basina 25 HLR'nin 13 is gununde gereksinimden kapsama kadar tum surecten gecmesi gunde yaklasik 2 HLR demektir ve iddialidir. Pilotta olculen HLR/gun hizi belirleyicidir; kesme plani (Bolum 5.2) pilot sonunda kesinlestirilir. Final paper'dan sonra (Mart) deney uzatilirsa ek sonuclar Nisan sunumunda ve sonraki bir dergi makalesinde kullanilabilir.

### 8.2 Kaynak

- Insan: 4 gelistirici muhendis + 1 bagimsiz inceleyici + 1 metrik/analiz sorumlusu (toplam 6, Bolum 5.1.1).
- Lisans: SCADE Suite + KCG (mevcut), statik analiz, kapsam araci.
- AI: API erisimi, loglama altyapisi.
- Kurumsal: ICNI/IVDL dokumanlari ve bilesenlerinin kullanimi icin kurumsal izin mevcut. Paper'da hangi ayrintilarin (gereksinim metinleri, kod parcalari) yer alabilecegi yazim asamasinda kurumla tekrar teyit edilmeli.

### 8.3 Riskler

| Risk | Olasilik | Etki | Onlem |
|---|---|---|---|
| Buyutulmus bilesenler periyoda sigmaz | Orta-Yuksek | Yuksek | Boyutu pilottaki hiza gore ayarla; her bilesen grubunu oncelik sirali fonksiyonlara bol, yetismeyen fonksiyonu tum kollarda birlikte kes |
| Deney Subat sonuna yetismez | Orta | Yuksek | MC/DC uzantisi opsiyonel; F1/F2 icinde oncelik sirali fonksiyonlarla kesme plani |
| Paper'da IVDL teknik ayrintisi (LPI/LPD dalga formu, AESA arayuzu) | Orta | Yuksek | Paper'da IVDL'i sistem duzeyinde tanimla; yazilim sonuclarini metrik duzeyinde ver, dalga formu/protokol ayrintisina girme |
| SCADE Python API koprusu zamaninda hazir olmaz | Orta | Yuksek | Hazirlik doneminde ilk is olarak kurulur; yetismezse D kolunda AI, model uretimi disindaki rollerde (R2, R4, R5, R6) kullanilir |
| Paper'da IVDL ayrintilarinin paylasimi sinirli kalir | Orta | Orta | Sonuclari metrik duzeyinde raporla; gereksinim/kod orneklerini anonimlestir |
| 4 muhendisin hepsi C ve MBD'de yetkin degil | Orta | Yuksek | Hazirlik doneminde kisa SCADE/C uyum calismasi; deneyim anketini raporla |
| Ornek kucuk, hakem genelleme sorar | Yuksek | Orta | "Exploratory case study" olarak konumla, gecerlilik tehditleri bolumu yaz |
| AI model surumu deney sirasinda degisir | Orta | Orta | Sabit surum kimligi kullan, surumu raporla |
| Belge kalitesi alt calismasi bagimsiz inceleyicinin yukunu artirir | Orta | Orta | Olcumleri otomatik araclarla yap; insan incelemesini ornekleme ile sinirla; Q2-x ablation opsiyonel, zaman kalirsa |
| Track uyumsuzlugu | Dusuk-Orta | Orta | ICNI/IVDL'in CNS baglami abstract'ta acik |

### 8.4 Genel degerlendirme

| Kriter | Degerlendirme |
|---|---|
| Mantiksal tutarlilik | Iyi; 2x2 tasarim, sabit SOI 1 girdisi ve dogrulama vergisi ile guclu |
| Yenilik | Orta-yuksek; kontrollu karsilastirma, model vs kod inceleme vergisi ve DO-330 siniflandirmasi literaturde zayif |
| Uygulanabilirlik (~10 hafta) | SOI 1 hazir oldugu icin SOI 2-4 kapsaminda uygulanabilir; ana risk 25 HLR'nin 13 is gunune sigmasi (pilotta dogrulanir) |
| ICNS uyumu | Iyi; ICNI/IVDL vaka calismasi dogrudan CNS alaninda |
| Kabul ihtimali | Abstract asamasi icin iyi (konferans AI/ML makalesi ariyor) |

### 8.5 Ikinci paper: Mevcut kodun AI destegiyle MBD'ye cevrilmesi

Kurumda model-based olmayan, el ile yazilmis mevcut (legacy) safety-critical kod bulunmaktadir. Bu kodun AI destegiyle SCADE modeline cevrilmesi ve KCG ile yeniden uretilmesi **bu paper'in degil, ayri bir calismanin** konusudur (hedef: dergi makalesi veya ICNS 2028). Bu paper'da yalnizca Future Work olarak bir cumleyle anilir.

Ayri tutulma nedenleri:

- IVDL yeni gelistirilen bir projedir; cevrilecek legacy kod iceren farkli bir vaka gerektirir.
- Sertifikasyon sorusu farklidir: Koddan turetilen model koddaki hatalari da tasir. DO-331 modelin gereksinimlerden izlenebilir olmasini ister; tersine muhendislik icin FAA CAST-18 pozisyon belgesi dikkate alinmalidir.
- Iki calismanin bu takvimde birlikte yurutulmesi ikisini de zayiflatir.

Ikinci calismanin guclu yani: Legacy kod ile KCG'nin urettigi kod arasinda back-to-back test, esdegerlik icin nesnel bir dogrulama olcutu saglar. Claude Code - SCADE koprusu iki calismanin ortak altyapisidir. Bu paper'in deneyinden sonra, A kolunun urettigi C kodunun AI ile SCADE modeline cevrilmesi kucuk bir on deneme olarak yapilabilir.

---

## 9. Paper iskeleti (15 sayfa, IEEE)

1. Introduction (1 s) - Problem, motivasyon, katkilar
2. Background (1.5 s) - DO-178C, DO-330, DO-331, EASA/FAA AI yol haritalari
3. Related Work (1 s)
4. AI Role Taxonomy and Certification Mapping (2 s) - R1-R6, Tablo A hedefleri, DO-330 siniflandirmasi (katki 1)
5. Metric Framework (2 s) - M1-M20, NEK (katki 2)
6. Case Study Design (2 s) - ICNI/IVDL baglami, insan yazimi sekiz SOI 1 belgesinin AI girdisi olarak rolu, 2x2 tasarim, Latin kare atama, araclar, ekilmis hatalar, planlama ve belge kalitesi alt calismalari
7. Results (3 s) - Surec bazinda efor, kalite, NEK, model vs kod inceleme vergisi, MBD vs AI karsilastirmasi (katki 3), planlama alt calismasi sonuclari, SOI 1 belge kalitesinin AI ciktisina etkisi (katki 4)
8. Discussion (1.5 s) - Planlama verisinin AI icin on kosul olmasi, plan dokumanlarina etkiler, bagimsizlik, AI'in MBD'ye giris engeline etkisi, genellenebilirlik
9. Threats to Validity (0.5 s)
10. Conclusion and Future Work (0.5 s) - Legacy kodun AI destegiyle MBD'ye cevrilmesi (Bolum 8.5)

---

## 10. Abstract taslagi (EN)

Uslup: IAC-26 makalesindeki (Prioritized Structural Coverage Framework for Safety-Critical Space Software) cumle yapisi esas alindi. Kisa, edilgen ve genis zamanli cumleler; "is necessary to ensure", "A practical outcome of", "This study tests whether", "During the experiments", "are used as metrics", "Then,", "As a result" kaliplari; kisaltmalar ilk geciste parantez icinde.

Not: ICNS AI politikasi geregi, bu taslak AI destegiyle hazirlandigi icin ekip tarafindan son haline getirilmeli veya AI kullanimi beyan edilmelidir.

**Title (oneri):** Generative AI in the DO-178C Software Life Cycle: Measuring the Net Assurance Benefit in Model-Based and Hand-Coded Development

Life cycle processes are necessary to ensure that airborne software is developed and verified with sufficient assurance. Airborne software must satisfy the objectives of DO-178C according to its software level. A practical outcome of these objectives is increased project hours, especially in the code review and verification stages. Model-based development with a qualified code generator reduces this cost, since the source code review is credited through tool qualification. Generative Artificial Intelligence (AI) tools are also used in software development. However, their outputs cannot be accepted as certification evidence without human verification. Consequently, the time saved by AI generation is partly spent again on verification.

This study tests whether generative AI assistance reduces the net project effort in a DO-178C process, and whether this effect differs between hand-coded and model-based development. The case study is the Intra Vehicle Data Link (IVDL) sub-project of an Integrated Communication, Navigation and Identification (ICNI) program. IVDL provides a low probability of intercept data link between friendly aircraft over Active Electronically Scanned Array (AESA) radars. The Stage of Involvement 1 (SOI 1) documents of IVDL are already designed and written by engineers. These are the Plan for Software Aspects of Certification (PSAC), the Software Development Plan (SDP), the Software Verification Plan (SVP), the Software Configuration Management Plan (SCMP), the Software Quality Assurance Plan (SQAP), and the Software Requirements, Design and Code Standards (SRStd, SDStd, SCStd). In this study, these human-authored documents are used as the input data of AI for the remaining life cycle processes. Additionally, the same documents are drafted by AI from the system inputs, and the review effort of these drafts is measured separately. Then, the effect of SOI 1 document quality on AI outputs is examined. For this purpose, the AI roles are repeated on a sample of requirements with three inputs: no SOI 1 documents, unreviewed AI drafts and the approved human-authored documents.

During the experiments, the 50 high-level requirements of IVDL are divided into two component groups of 25 requirements each. Each group is developed in a 2x2 design: hand-coded C or model-based development in SCADE Suite with its qualified code generator, each with and without AI assistance. Four engineers are assigned in a Latin square crossover. So, every engineer works both with and without AI and in both development paths. AI is utilized in five roles: requirement authoring and review, code or model generation, requirements-based test generation, review assistance and trace link recommendation. In the model-based path, the AI-generated SCADE model is verified at model level according to DO-331, while the source code review is credited through the qualification of the code generator. Thus, the verification tax is moved from the code to the model. An independent reviewer evaluates all outputs against a hidden set of seeded faults.

Effort per life cycle process, review iterations, seeded fault detection rate, structural coverage, mutation score and trace link precision and recall are used as metrics. Acceptance rate, hallucination rate and run-to-run reproducibility are used as AI-specific metrics. Then, the Net Effort Gain (NEG) metric subtracts the human verification effort, which is called verification tax, from the effort saved by AI generation. Additionally, each AI role is classified according to the DO-330 tool qualification criteria.

The expected outcome is a process-by-process map of where AI provides a net gain and where the verification tax cancels it. The study also shows whether reviewing an AI-generated model is less costly than reviewing AI-generated code, and how far AI-assisted hand coding approaches model-based development in review effort. It is also expected to show how the quality of the SOI 1 documents affects the AI outputs and the verification tax. Furthermore, the results are expected to indicate whether AI lowers the entry barrier of model-based development for safety-critical software. As a result, the framework is expected to guide applicants and certification authorities in planning AI use in DO-178C projects.

Track: Safety Assurance, Verification, and Validation of Autonomous Systems Using AI/ML (yedek: Special Topics)

---

## 11. Abstract'a kadar yapilacaklar (6-15 Aralik)

1. IVDL'in 50 HLR'sini F1/F2 olarak 25 + 25 bolun (Bolum 5.2 kriterleri).
2. SCADE Suite surumunu ve `ansys-scade-apitools` uyumunu, statik analiz ve kapsam araci erisimini dogrulayin.
3. 4 gelistirici + 1 bagimsiz inceleyici + 1 metrik sorumlusunu isimlendirin; Latin kare atamasini yapin (Bolum 5.1.1).
4. IEEE Xplore ve arXiv'de son bir yenilik taramasi yapin.
5. Abstract'i ekip diliyle yeniden yazin, AI kullanim beyanini ekleyin, 750 kelime sinirini kontrol edin.
6. Abstract'taki IVDL tanimi (LPI veri baglantisi, AESA radar, dost ucaklar) icin kurumdan kamuya acik metin onayi alin.
7. KCG yeterlilik kitinden kredilendirilen Tablo A-5 hedeflerinin listesini cikarin (Bolum 7.2).
8. Planlama alt calismasi icin mevcut sekiz SOI 1 belgesinin (PSAC, SDP, SVP, SCMP, SQAP, SRStd, SDStd, SCStd) yazim eforu kurum kayitlarinda var mi kontrol edin (Bolum 5.2.1).
9. Belge kalitesi alt calismasi icin 20 HLR'lik ornegi ve DO-178C Bolum 11 tabanli belge kalite checklist'ini (M21) hazirlayin (Bolum 5.2.2).
10. Oxford Abstracts hesabini acin (kullanici adi: sunucunun soyadi), track secin, gonderin.

---

## Kaynaklar (bu rapor hazirlanirken bakilan)

- ICNS 2027 Call for Papers: https://i-cns.org/2027/call-2027/
- ICNS 2027 Author Instructions: https://i-cns.org/icns-2027/author-instructions/
- Sandia/OSTI, LLM ile uretilen unit testlerin DO-178C kapsam hedeflerine gore degerlendirilmesi: https://www.osti.gov/servlets/purl/3547206
- Georgia Tech, LLM kod karsilastirmasi ve DO-178C: https://repository.gatech.edu/server/api/core/bitstreams/76678099-4e63-45dd-8ab9-36e42f0320c3/content
- Sun ve ark., Functional Requirements-Based Automated Testing for Avionics: https://arxiv.org/pdf/1707.01466
- Using AI to write aerospace software: Navigating the DO-178C landscape: https://aerospaceglobalnews.com/opinion/ai-aerospace-software-do-178c-certification/
- EASA/FAA yaklasim karsilastirmasi (Frontiers): https://www.frontiersin.org/journals/aerospace-engineering/articles/10.3389/fpace.2024.1475139/pdf
- EASA dokumani: https://www.easa.europa.eu/en/downloads/144162/en

Bu kaynaklarin bir kismi ikincil kaynaktir; paper'da EASA, FAA ve RTCA birincil dokumanlarina atif yapin.
