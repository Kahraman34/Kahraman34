![Kahraman Akbulut, Uçak Mühendisi. CAD tasarım, CFD analizi, geometri optimizasyonu, yapay zekâ ile CAD. Fonda balondan uzaya havacılık tarihi çizimi](gorseller/kapak.svg)

## Merhaba, ben Kahraman 👋

Erciyes Üniversitesi Uçak Mühendisliği 2026 mezunuyum. Lisans eğitimimde edindiğim teorik bilgileri uygulamaya dökerek kendimi
tasarım ve analiz alanında geliştiriyorum. Teknik çizimde CATIA, mekanik ve aerodinamik odaklı temel mühendislik analizlerinde ANSYS
kullanıyorum. İletişimi güçlü, takım çalışmasına yatkın, disiplinli ve öğrenmeye açık biriyim. Hedefim, Türk havacılığına katkı sağlayan
bir mühendis olmak.

# ✈️ Projeler: Bitirme Tezi

### Jet motorlu akrobasi uçaklarında gösteri dumanının akışkan analizi

**Erciyes Üniversitesi Uçak Mühendisliği · Haziran 2026**

Gösteri uçaklarının beyaz izi, yanan bir maddenin dumanı değildir. Sıcak egzoza püskürtülen ince yağ damlacıkları önce buharlaşır, sonra soğuk
havada yoğuşarak görünür hâle gelir. Sıvı motorun içine verilirse egzoz akışını bozar ve malzemeyi yorar; dışarıdan verilirse motor korunur ama
sıvı, akışın sıcak merkezine ulaşmakta zorlanır ve iz çabuk dağılır. Literatür taramamızda duman sıvısının kimyasının çalışıldığını, enjektör
geometrisinin etkisinin ise derinlemesine incelenmediğini gördük. Biz de bu boşluğa odaklandık: sıvıyı, debisini ve motor koşullarını sabit tutup
sadece enjektörün açısını ve iç çapını değiştirdik.

**Amacımız, motora müdahale etmeden, yalnızca harici enjektörün geometri optimizasyonuyla daha uzun ve kararlı bir duman izi elde edilip
edilemeyeceğini araştırmaktı.**

<img src="gorseller/puskurtme.webp" alt="Canlandırma: harici enjektör duman sıvısını jet egzozuna püskürtüyor, damlacıklar buharlaşıyor ve beyaz duman izi oluşuyor" width="100%">

<p>
<img src="gorseller/duman-analizi.webp" alt="ANSYS Fluent duman analizleri: dokuz senaryonun duman buharı dağılımı, iz uzunluğu ve buharlaşma oranı" width="49%">
<img src="gorseller/tez-slayt.webp" alt="Tez slaytı: enjektör, dokuz tasarım, çözüm ağı, damlacık takibi ve sonuç grafiği" width="49%">
</p>

#### Temel bulgular

| Gösterge | Önerilen tasarım (45° / 5 mm) | Dokuz senaryonun aralığı |
|---|:---:|:---:|
| Duman izi uzunluğu | **18,05 m** | 13,54 – 18,05 m |
| Net buharlaşma | **%100** | %77,94 – %100 |
| Ortalama buharlaşma süresi | **3,95 ms** | 3,50 – 13,58 ms |

- Önerilen tasarım, en kısa izi veren tasarıma (30° / 7 mm) göre yaklaşık **%33 daha uzun** iz sağladı.
- Tam buharlaşan dört tasarım arasında en uzun iz ve en kısa buharlaşma süresi bu tasarımda elde edildi.
- 7 mm iç çapta hiçbir açıda tam buharlaşma sağlanamadı.

#### Kapsam ve yöntem

| | |
|---|---|
| **Referans sistem** | NF-5 uçağı, J85 turbojet motoru, harici enjektör |
| **Tasarım matrisi** | 3 püskürtme açısı (30, 45, 60°) × 3 iç çap (5, 6, 7 mm), sabit sıvı debisi |
| **Araçlar** | CATIA (geometri), ANSYS Fluent (k-omega SST, ayrık faz modeli) |
| **Hesap kontrolü** | 45° / 5 mm için lüle çıkışında el hesabına göre fark: hız %5,5, sıcaklık %2,3 |

## Diğer projeler

- **[Kulaklık ve telefon standı](https://github.com/Kahraman34/kulaklik-standi-catia)** · CATIA V5, 3B baskı · Aralık 2026

  Vidasız ve ayarlanabilir bir masa standı. Fikir, istekler ve düzeltmeler benden; CATIA V5 modelini Claude kurdu. Süreci, hataları ve
  ölçüm raporlarını olduğu gibi paylaştım. Henüz basılmadı.

  <a href="https://github.com/Kahraman34/kulaklik-standi-catia"><img src="https://raw.githubusercontent.com/Kahraman34/kulaklik-standi-catia/main/gorseller/kapak.gif" alt="Standın parçaları birleşiyor ve hareketleri gösteriliyor" width="340"></a>

## Deneyim ve araçlar

| | |
|---|---|
| **Staj** | Turkish Technic, uçak bakım koordinasyonu (1 ay) |
| **Tasarım** | CATIA V5, başlangıç düzeyinde FreeCAD |
| **Analiz** | ANSYS Fluent (CFD) |
| **Eğitim** | CATIA V5 ve ANSYS Fluent kursları (Udemy), R/C model uçak kursu (Türk Hava Kurumu) |

## İletişim

[LinkedIn](https://www.linkedin.com/in/kahraman-akbulut-07b14927a) · [kahramanakbulut34@gmail.com](mailto:kahramanakbulut34@gmail.com)

---

**In English:** I'm Kahraman, an aeronautical engineering graduate (Erciyes University, 2026) from Türkiye. I'm building my skills in
CAD design with CATIA V5 and CFD analysis with ANSYS Fluent, and exploring how AI can help with CAD. Our graduation thesis used CFD to study
how injector angle and diameter affect the smoke trails of jet aerobatic aircraft. Feel free to get in touch on LinkedIn.
