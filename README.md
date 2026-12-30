# Parçacık Sürü Optimizasyonu ve Genetik Algoritma Karşılaştırması

> **Elektrik-Elektronik Mühendisliği | Proje Portfolyosu**

## Proje Hakkında

Parçacık Sürü Optimizasyonu (PSO) ile Genetik Algoritma (GA) yöntemlerini aynı optimizasyon problemi bağlamında karşılaştıran MATLAB çalışması.

## Amaç ve Kapsam

- PSO ile parçacıkların en iyi çözümü araması
- GA ile seçim, çaprazlama ve mutasyon temelli arama
- Yöntemlerin amaç fonksiyonu ve yakınsama davranışı üzerinden değerlendirilmesi

## Kullanılan Teknolojiler ve Konular

- MATLAB
- PSO
- Genetik Algoritma
- Optimizasyon

## Çalışmanın Özeti

Amaç, iki sezgisel optimizasyon yaklaşımının davranışını karşılaştırmalı olarak değerlendirmektir.

## Proje Dosyaları

Bu depoda bulunan kaynak kodlar, simülasyon dosyaları ve diğer materyaller projenin ilgili bileşenlerini içerir. Kullanılabilir dosyalar için depo içeriğini inceleyin. Gerekli yazılım sürümleri ve çalıştırma adımları dosyalar doğrulandıktan sonra ayrıca belgelenecektir.

## Final Çalışması: Çok Sürülü Hibrit PSO ile Yol Planlama

Yüksek lisans final projesi (EEM722, Aralık 2026), yukarıdaki karşılaştırmayı dönüş yarıçapı kısıtlı bir kara aracına genişletir. Rota kübik B-spline ile temsil edilir; altı bağımsız sürünün en iyi sonucu Nelder–Mead ile iyileştirilir (CS-PSO-NM).

| Senaryo (6000 çağrı, 30 deney) | CS-PSO-NM | PSO | GA |
|---|---:|---:|---:|
| 5 engel, ortanca maliyet | **119,53** | 143,36 | 143,35 |

- Dokuz engelli senaryoda aynı bütçeyle fark istatistiksel olarak anlamlı değildir.
- Kısıtlar ceza terimi yerine uygunluk kurallarıyla işlendiğinde uygun çözüm oranı %10'dan %100'e çıkmıştır.
- Sonuçlar benzetime dayanır.

![Dokuz engelli senaryoda en iyi rotalar](final/figures/02_senaryo2_en_iyi_rotalar.png)

Dosyalar: [final raporu](final/docs/EEM722_Final_Raporu.pdf) · [şekiller](final/figures)

`src/` klasöründeki kod vize aşamasına aittir; final aşamasının kaynak kodu bu depoya henüz eklenmemiştir.

## Geliştirici

**Muhammed Kılıç** — Elektrik-Elektronik Mühendisi  
GitHub: [@Hydrach](https://github.com/Hydrach)  
Portfolyo: [muhammed-kilic.com](https://muhammed-kilic.com)

---

*Bu depo akademik ve mühendislik çalışmalarının portfolyo amaçlı paylaşımı için hazırlanmıştır.*
