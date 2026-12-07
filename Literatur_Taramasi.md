# Literatur Taramasi - ICNS 2027 Paper

Hazirlanma tarihi: 2026-12-06

Kapsam ve sinirlama: Tarama web aramasiyla yapilmistir; cogu kaynagin yalnizca ozeti/arama ozeti incelenmistir. Yazar, yil ve sayisal degerler atif yapilmadan once tam metinden dogrulanmalidir. IEEE Xplore'daki DASC ve ICNS bildirilerine dogrudan erisilememistir; gonderimden once orada ayrica "LLM" ve "DO-178C" aramasi yapilmalidir.

## Kisa sonuc

Bu calismanin aynisi bulunamadi. Gercek bir DO-178C projesinde AI'li ve AI'siz kollari kontrollu bir deneyle karsilastiran, inceleme eforunu (dogrulama vergisi) hesaba katan ve bunu MBD ile el ile kod icin birlikte yapan bir calisma yoktur. Her parcaya yakin calismalar ise vardir; bunlarin bir kismi mutlaka atif almalidir.

## 1. Mutlaka atif alacak en yakin calismalar

| Calisma | Ne yapiyor | Bizden farki |
|---|---|---|
| *An Empirical Study of the Code Generation of Safety-Critical Software Using LLMs* (Applied Sciences, 2024) | Gercek muhendislik vakalarinda GPT-4 ile kod uretimini SCADE ile karsilastiriyor; ornek vakada sure yaklasik 1 saate karsi 24 saat. **En yakin calisma.** | LLM'i SCADE'e alternatif olarak ele aliyor. Kontrollu deney yok, DO-178C yasam dongusunun tamamini kapsamiyor, dogrulama eforunu sistematik olcmuyor. Biz MBD ile AI'i birlikte (D kolu) inceliyoruz. |
| *LusGen* (Springer, 2026) | Lustre (SCADE'in temel dili) modellerini LLM ile uretiyor; Kind2 geri bildirimi, halusinasyon taksonomisi, DO-178C uyumlu izlenebilirlik hedefi. | Yetenek calismasi; surec eforu ve KCG'nin sertifikasyon kredisi yok. H4 ve Z8 icin atif. |
| *Qualification Considerations of ML-Based Tools* (DASC 2025) | ML tabanli araclarin DO-330 acisindan yeterliligini tartisiyor. | Kavramsal; bizim rol bazli DO-330 siniflandirmamiz bunu deneysel veriyle tamamlar. |
| Sandia/OSTI raporu | LLM'in urettigi birim testlerini DO-178C'den esinlenen kapsam olcutlerine gore degerlendiriyor; hicbir model "D" seviyesini asamiyor. | Yalnizca test uretimi, benchmark; gercek proje ve insan inceleme eforu yok. H2 icin temkin gerekcesi. |
| METR randomize kontrollu deneyi (2025) | Deneyimli gelistiriciler AI ile %19 daha yavas calismis, ama kendilerini %20 hizlanmis sanmislar. | Genel yazilim isi, sertifikasyon baglami yok. Dogrulama vergisi kavraminin ve nesnel zaman kaydinin en guclu gerekcesi; Introduction'da kullanilmali. |

## 2. Rollere gore diger ilgili calismalar

- **R2 (gereksinim):** DLR'nin LLM ile havacilik-uzay gereksinimi cikarma calismasi (insan dongude). JWST gereksinimleriyle belirsizlik tespiti (MoDRE 2026): proje baglami verilmediginde yanlis alarm artiyor; SOI 1 belgelerini AI'a girdi olarak verme yaklasimini destekliyor. Req2LTL: havacilik gereksinimlerinden LTL'e cevirimde en sik hata baglam eksikligi.
- **R3 (kod):** METU tezi (2026), MISRA C:2012: "uyum paradoksu" (en az ihlal ureten model sik sik calismayan kod uretiyor). MISRA C++ calismasi (arXiv 2506.23535): hicbir model uyumlu kod uretemiyor. Georgia Tech tezi. Otomotiv insan-ajan calismasi (arXiv 2610.35982): ozel kontrolcu skoru MISRA uyumu anlamina gelmiyor.
- **R3 (model):** SLGPT, SimuAgent, SimuVerity (Simulink). SimuVerity'de en iyi sistem 100 uzerinden yaklasik 43 puan; model uretimi zor, Z8 riski gercek.
- **R6 (izlenebilirlik):** TraceLLM (2026): yuksek recall, ancak safety-critical sistemlerde tam otomasyona yetmiyor; "insan onayli oneri" statusunu destekliyor.
- **Genel SE:** LLM destegi uzerine karma yontemli calisma (arXiv 2609.04214): AI eforu planlamadan prompt yazma, entegrasyon ve AI kaynakli hata ayiklamaya kaydiriyor; dogrulama eforu oz bildirimle olculmus.
- **Duzenleyici cerceve:** EASA AI Concept Paper Proposed Issue 03 (Haziran 2026). Ikincil kaynaklar LLM'lerin kapsama alindigini ve DAL D/TQL-5 ile sinirlandigini yaziyor; birincil metinden dogrulanmadi, paper'da yalnizca EASA PDF'ine dayanilmali.
- **Surec degisikligi emsalleri:** Agile'in DO-178C'ye uyarlanmasi (arXiv 2311.04344, 2511.14215); DO-331 tabanli otomatik MBD sureci (arXiv 2010.06505).

## 3. Bosluk ve katkilar

1. **Net etkinin kontrollu olcumu:** Mevcut calismalar ya yetenek benchmark'i ya da sertifikasyon baglami olmayan genel deneyler. Bu calisma, gercek bir DO-178C alt sisteminde (50 HLR) crossover tasarimla dogrulama vergisi dusulmus net etkiyi olcen ilk calisma olur.
2. **MBD ile AI etkilesimi:** Bilinen tek karsilastirma LLM ile SCADE'i alternatif olarak ele aliyor. "AI uretimli model incelemesi, AI uretimli kod incelemesinden ucuz mu?" (H3) ve "AI, MBD'ye giris engelini dusuruyor mu?" (H4) sorulari literaturde yok.
3. **Rol bazli sertifikasyon haritasi:** AI rollerinin Tablo A hedeflerine ve DO-330 kriterlerine veriyle desteklenmis eslemesi.
4. **AI ile SOI 1 belgesi yazimi:** PSAC, SDP, SVP, SCMP, SQAP, SRStd, SDStd, SCStd'nin AI'a yazdirilip inceleme maliyetinin olculdugu bir calisma bulunamadi.
5. **SOI 1'in AI icin yapilandirilmis girdi olarak kullanilmasi:** "Planlama verisi, AI'in denetlenebilir calismasinin on kosuludur" cercevesi.
6. **Endustriyel CNS vakasi:** ADL (anonimlestirilmis, askeri ucak CNI sistemi icindeki veri baglantisi yazilimi) gercek bir proje; calismalarin cogu benchmark veya acik kaynak kullaniyor.
7. **Olcum altyapisinin sertifikasyon kanitina donusmesi:** Prompt ve cikti kayitlarinin SCMP'de konfigurasyon kalemi olmasi.

## 4. Related Work omurgasi (oneri)

SCADE karsilastirmasi (2024), LusGen, Sandia, METR, DASC 2025 arac yeterliligi, EASA Issue 03. Hakemin en cok soracagi calisma 2024 SCADE karsilastirmasidir; fark acikca yazilmalidir.

## Kaynaklar

- An Empirical Study of the Code Generation of Safety-Critical Software Using LLMs: https://www.mdpi.com/2076-3417/14/3/1046
- LusGen: https://link.springer.com/chapter/10.1007/978-3-032-22774-4_4
- Qualification Considerations of ML Based Tools (DASC 2025): https://loonwerks.com/publications/pdf/liu2025dasc.pdf
- Sandia/OSTI: https://www.osti.gov/servlets/purl/3547206
- METR: https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ ve https://arxiv.org/pdf/2507.09089
- Mixed-Method Empirical Study of LLM Assistance: https://arxiv.org/html/2609.04214
- METU MISRA C tezi: https://open.metu.edu.tr/bitstream/handle/11511/118338/Comparative%20Analysis%20Of%20The%20Commonly%20Used%20Code%20Generated%20By%20Large%20Language%20Models%20For%20MISRA%20C%20Compliance.pdf
- MISRA C++ LLM calismasi: https://arxiv.org/abs/2506.23535
- Georgia Tech tezi: https://repository.gatech.edu/server/api/core/bitstreams/76678099-4e63-45dd-8ab9-36e42f0320c3/content
- Human-Agent Collaboration for Safety-Critical Automotive SE: https://arxiv.org/pdf/2610.35982
- TraceLLM: https://arxiv.org/pdf/2602.01253
- DLR gereksinim calismasi: https://elib.dlr.de/224950/3/Automated_Extraction_and_Cross-Document_Analysis_of_Aerospace_Project_Requirements_Using_LLMs_copyright.pdf
- MoDRE 2026 JWST belirsizlik calismasi: https://www.modre2026.ece.mcgill.ca/proceedings/MoDRE2026_4.pdf
- Req2LTL: https://arxiv.org/pdf/2512.17334
- SimuVerity: https://arxiv.org/pdf/2610.02304
- SimuAgent: https://arxiv.org/pdf/2601.05187
- SLGPT: https://arxiv.org/html/2105.07465.pdf
- EASA AI Concept Paper Proposed Issue 03: https://www.easa.europa.eu/sites/default/files/dfu/easa_concept_paper_guidance_for_artificial_intelligence_applications_proposed_issue_03.pdf
- EASA duyurusu: https://www.easa.europa.eu/en/newsroom-and-events/news/easa-releases-latest-issue-its-concept-paper-artificial-intelligence
- Lean MBD process DO-178C/DO-331: https://arxiv.org/pdf/2010.06505
- Agile under DO-178C: https://arxiv.org/pdf/2311.04344 ve https://arxiv.org/pdf/2511.14215
- Ikincil: https://aether-intelligence.com/ai-generated-code-do-178c ve https://bloomfilter.ai/writing/do-178c-ai-coding-agents/
