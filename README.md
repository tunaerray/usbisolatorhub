# usbisolatorhub: 4 portlu izole USB-C hub

Bilgisayar ile USB cihazları arasında galvanik yalıtım sağlamak için tasarlanmış, dört USB-C çıkışlı bir USB 2.0 hub'ın KiCad 10 tasarımı.

*An isolated 4-port USB-C (USB 2.0) hub designed in KiCad 10, built around the ADuM3165 isolator and the CH334R hub controller. The board has not been manufactured or measured yet; all values come from the design files or component datasheets.*

![Kartın açılı görünümü](docs/kart_acili.png)

> **Durum:** Kart henüz üretilmedi ve ölçülmedi. Buradaki değerler tasarımdan ya da entegrelerin datasheet'lerinden gelir; kartta ölçülmüş değerler değildir. Üretim dosyaları [uretim/](uretim/) klasöründe. Denetleyici yazılımı bu depoda yok.

[Şema (PDF)](docs/sema.pdf) · [Kart dosyası](isolatedeusbhub.kicad_pcb)

## Ne işe yarar?

Bilgisayar ile bağlı cihazın toprakları farklı potansiyeldeyse USB kablosu üzerinden istenmeyen akım akabilir. Bu kartta USB verisi bir izolatörden geçer, bilgisayar tarafı ile portların toprağı birbirine bağlanmaz.

## Özellikler

| | |
|---|---|
| Çıkış | 4 × USB-C, USB 2.0 |
| İzolatör | ADuM3165 (U2) |
| Hub | CH334R (U7) |
| Denetleyici | 5 × CH32X035G8U6: 1 ana, her portta 1 |
| Besleme | İzole taraf: J2'den 5 V. Bilgisayar tarafı: J1'in VBUS'ı |
| 3,3 V | Her iki tarafta birer AP2112K-3.3 |
| Port beslemesi | TPS22810 anahtar, 20 mΩ şönt ve INA180A2 ile akım ölçümü, gerilim bölücü |
| Sigortalar (şemadaki değer) | J1: 1 A, J2: 3 A, her port: 1 A |
| ESD ve aşırı gerilim koruması | USBLC6-2SC6, TPD4E02B04DQA, SMF15A |
| Kart | 6 katman, 1,57 mm, 75,2 × 42,1 mm, 4 × M3 delik |

### Entegrelerin datasheet değerleri

| Entegre | Değer | Kaynak |
|---|---|---|
| ADuM3165 | 1,5 / 12 / 480 Mbps | Analog Devices, ADuM3165/ADuM3166 datasheet, Rev. 0 |
| ADuM3165 | 3750 V rms, 1 dakika (UL 1577; bu revizyonda onay "pending") | Aynı belge |
| ADuM3165 | 5,3 mm yüzeysel ve hava yalıtım mesafesi | Aynı belge |
| CH334R | Çıkış portlarında 480 / 12 / 1,5 Mbps | [WCH](https://www.wch-ic.com/products/CH334.html), CH334/335 datasheet, V3.0 |
| TPS22810 (WSON) | En çok 3 A sürekli akım | [Texas Instruments](https://www.ti.com/product/TPS22810), SLVSDH0C |

Bunlar entegrelerin değerleridir. Kartın yalıtım dayanımı, USB hızı ve port akımı ölçülmedi.

## Blok şeması

```mermaid
flowchart LR
    PC["Bilgisayar"] <--> J1
    subgraph HOST["Bilgisayar tarafı (GND)"]
        J1["J1: USB-C"]
        L1["U3: 3,3 V"]
        J1 -->|VBUS| L1
    end
    J1 <-->|USB 2.0| U2{{"U2: ADuM3165<br/>izolatör"}}
    subgraph ISO["İzole taraf (GND2)"]
        U7["U7: CH334R hub"]
        J2["J2: 5 V giriş"]
        L2["U5: 3,3 V"]
        U4["U4: CH32X035<br/>ana denetleyici"]
        P["4 × port devresi<br/>CH32X035, TPS22810, INA180A2"]
        OUT["J5, J9, J7, J11<br/>Port 1-4"]
        J2 -->|5 V| L2
        J2 -->|5 V| U7
        J2 -->|5 V| P
        U4 <-->|I2C| P
        U4 -->|reset| U7
        U7 <-->|USB 2.0| OUT
        P -->|VBUS, CC| OUT
    end
    U2 <-->|USB 2.0| U7
```

## İzole ve izole olmayan taraf

| | Bilgisayar tarafı (HOST SIDE) | İzole taraf (ISO SIDE) |
|---|---|---|
| Toprak | `GND` | `GND2` |
| Besleme | J1 VBUS | J2, 5 V |
| Parçalar | J1, U1, U3, Y1 | J2, U4–U23, portlar |

Şemada iki toprağa birden bağlı tek parça izolatördür (U2). Kartta iki taraf arasında bütün katmanlarda bakırsız bir şerit, izolatörün altında da bir yarık var.

- **J2'nin adaptörü de yalıtılmış olmalı.** J2 bilgisayardan ya da onunla aynı toprağı paylaşan bir kaynaktan beslenirse iki toprak kart dışında birleşir ve yalıtım devre dışı kalır.
- Dört port aynı `GND2` toprağını paylaşır; birbirinden yalıtılmış değildir.
- Kart güvenlik testinden geçmedi; şebeke gerilimine karşı koruma olarak kullanılmamalıdır.

## Kart

| Üst yüz | Alt yüz |
|---|---|
| ![Üst yüz](docs/kart_ust.png) | ![Alt yüz](docs/kart_alt.png) |

<details>
<summary>Bakır katmanları</summary>

| 1: üst (F.Cu) | 2: toprak (In1.Cu) |
|---|---|
| ![Üst bakır](docs/katman_1_ust.png) | ![Toprak katmanı](docs/katman_2_gnd.png) |

| 3: izole 3,3 V ve sinyal (In2.Cu) | 4: izole 5 V (In3.Cu) |
|---|---|
| ![3,3 V katmanı](docs/katman_3_3v3.png) | ![5 V katmanı](docs/katman_4_vbus.png) |

| 5: toprak (In4.Cu) | 6: alt (B.Cu) |
|---|---|
| ![Toprak katmanı](docs/katman_5_gnd.png) | ![Alt bakır](docs/katman_6_alt.png) |

Bütün katmanlar üstten bakışla gösterilmiştir.

</details>

## Konnektörler ve pinler

| Konnektör | Karttaki yazı | Görev |
|---|---|---|
| J1 | HOST | Bilgisayar bağlantısı, USB-C |
| J2 | 5V IN | İzole tarafın 5 V girişi, USB-C (yalnızca besleme) |
| J5, J9, J7, J11 | PORT 1, 2, 3, 4 | USB-C çıkışlar |
| J3 | – | Ana denetleyici (U4) programlama |
| J4, J8, J6, J10 | – | Port 1, 2, 3, 4 denetleyicisi programlama |

<details>
<summary>Pin tabloları</summary>

**J1 ve çıkış portları (USB-C, 16 pin)**

| Pin | Sinyal |
|---|---|
| A4, A9, B4, B9 | VBUS |
| A5 / B5 | CC1 / CC2 |
| A6, B6 | D+ |
| A7, B7 | D− |
| A8, B8 | Boş (SBU) |
| A1, A12, B1, B12, gövde | J1: GND; portlar: GND2 |

**J2 (USB-C, 6 pin)**

| Pin | Sinyal |
|---|---|
| A9, B9 | 5 V giriş |
| A5 / B5 | CC1 / CC2 |
| A12, B12, gövde | GND2 |

**J3, J4, J6, J8, J10 (Tag-Connect TC2030-NL, alt yüz)**

| Pin | Sinyal |
|---|---|
| 1 | İzole 3,3 V |
| 2 | SWDIO |
| 3 | RESET: PC3'e bağlı; QFN28 kılıfta reset görevi yok. |
| 4 | SWCLK |
| 5 | GND2 |
| 6 | Boş |

</details>

Portların 5 V'u denetleyicilerin yazılımıyla açılır. EN hatlarındaki 10 kΩ pull-down dirençler sayesinde denetleyici reset'teyken ya da yazılımsızken portlar kapalı kalacak şekilde tasarlandı. Programlama uçları izole taraftadır; bilgisayara bağlı bir programlayıcı takılırsa yalıtım devre dışı kalır.

## Klasörler

| Yol | İçerik |
|---|---|
| `isolatedeusbhub.kicad_sch`, `sch/` | Ana şema ve dört kez kullanılan port sayfası |
| `isolatedeusbhub.kicad_pcb` | Kart |
| `isolatedeusbhub.kicad_sym` | Projeye özel semboller |
| `3d/` | USB-C konnektörlerin 3B modelleri |
| `docs/` | Şema PDF'i ve görseller |
| `uretim/` | Gerber, delik dosyaları, BOM, CPL ve üretim notları |

## Projeyi açma

KiCad 10 ile `isolatedeusbhub.kicad_pro` dosyasını aç. Özel semboller ve USB-C modelleri proje klasöründen, geri kalanlar KiCad'in kendi kütüphanelerinden yüklenir.

## Lisans

Copyright (c) 2026 Tuna Eray Demirezen

Bu tasarım [CERN-OHL-P-2.0](LICENSE) (CERN Open Hardware Licence Version 2 - Permissive) ile paylaşılmıştır. Tasarım olduğu gibi sunulur, hiçbir garanti verilmez. Lisans yalnızca bana ait tasarım dosyalarını kapsar; üreticilere ait 3D modeller, semboller ve footprint'ler kendi şartlarına tabidir. 3d/ klasöründeki USB-C konnektör modelleri bana ait değildir ve bu lisansın kapsamında değildir.
