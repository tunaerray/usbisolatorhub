# Üretim notları

Kaynak: `isolatedeusbhub.kicad_pcb` ve `isolatedeusbhub.kicad_sch`, KiCad 10.0.9.

## Kart
6 katman, 75,2 × 42,1 mm, ENIG, dış bakır 35 µm, iç bakır 15,2 µm. En küçük iz ve boşluk 0,15 mm, en küçük delik 0,3 mm. Bütün parçalar üst yüzde.

## Katman dizilimi (JLC06161H-3313)

| Sıra | Katman | Kalınlık (mm) | Er | Görev |
|---|---|---|---|---|
| | Üst lehim maskesi | 0,015 | 3,8 | |
| 1 | F.Cu | 0,035 | | Parçalar, USB, toprak dolgusu |
| | Prepreg 3313 | 0,0994 | 4,1 | |
| 2 | In1.Cu | 0,0152 | | Toprak |
| | Çekirdek | 0,55 | 4,6 | |
| 3 | In2.Cu | 0,0152 | | İzole 3,3 V, yavaş sinyaller |
| | Prepreg 2116 | 0,1088 | 4,16 | |
| 4 | In3.Cu | 0,0152 | | İzole 5 V |
| | Çekirdek | 0,55 | 4,6 | |
| 5 | In4.Cu | 0,0152 | | Toprak |
| | Prepreg 3313 | 0,0994 | 4,1 | |
| 6 | B.Cu | 0,035 | | Yavaş sinyaller, toprak dolgusu |
| | Alt lehim maskesi | 0,015 | 3,8 | |

Toplam 1,57 mm (sipariş kalınlığı 1,6 mm).

## Empedans
Siparişte empedans kontrolü: 90 Ω diferansiyel, dizilim JLC06161H-3313.

USB D+/D− çiftleri: hedef 90 Ω diferansiyel (USB 2.0, ±%15). F.Cu üzerinde 0,15 mm iz, 0,15 mm boşluk, referans In1.Cu.

## Dizgi
- Fab'ın takacağı parça sayısı 111; BOM.csv ve CPL.csv aynı 111 parçayı içerir.
- J3, J4, J6, J8, J10 yalnızca programlama pedi, H1–H4 delik: takılacak parça değil, BOM ve CPL'de yoklar.
- CPL'deki açılar ve USB konnektör merkezleri fab kütüphanesindeki footprint'lere göre düzeltildi. **Siparişten önce yerleşim önizlemesinde 1. pinlere bakılacak.**

## Sonradan takılacak
Sonradan takılacak: Y1, ASCO-24.000MHZ-EK-T3. Takılmadan USB çalışmaz.

- **1. pin sol üst köşede.** Karta üstten, HOST konnektörü solda kalacak şekilde bakılır. Beyaz L çizgisinin köşesi 1. pini gösterir; parçanın üstündeki nokta bu köşeye gelir.
- Üstten görünüşte pinler: sol üst 1 (tri-state, boş), sol alt 2 (GND), sağ alt 3 (çıkış), sağ üst 4 (3,3 V).
- Yer, sıra ve ped ölçüleri Abracon ASCO datasheet'i (Rev. E, sayfa 3) ile karşılaştırıldı ve uyuyor.
- Lehim pastası katmanında Y1'in pedleri de var; fab bu pedlere lehim basabilir.
