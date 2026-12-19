# Hamming Kodu Simülatörü

8, 16 ve 32 bitlik verileri Hamming koduyla kodlayıp belleğe yazan, bitlere tıklayarak yapay hata eklemeye izin veren ve sendrom kelimesinden hatalı biti bulup düzelten bir tarayıcı simülatörü.

BLM230 Bilgisayar Mimarisi dersi dönem projesi, Bursa Teknik Üniversitesi (2025-2026 Bahar).

**Canlı demo:** [eneserkani.github.io/hamming-kodu-simulatoru](https://eneserkani.github.io/hamming-kodu-simulatoru/)
**Tanıtım videosu:** [YouTube](https://youtu.be/eiAoWWI0waA)

![Tek bit hatası bulunup düzeltiliyor](ekran-goruntuleri/tek-bit-hatasi.png)

## Özellikler

- 8, 16 veya 32 bitlik veri girişi, uzunluk ve yalnızca 0/1 kontrolü
- Gerekli parite biti sayısının hesaplanması (8 bit için 4, 16 bit için 5, 32 bit için 6) ve kod kelimesinin oluşturulması
- Bellekteki her bite tıklayarak hata ekleme, birden fazla biti bozabilme
- Sendrom kelimesinin hesaplanması, hatalı bitin bulunup düzeltilmesi
- Çift bit hatalarının tespit edilmesi (SEC-DED)
- Parite bitleri ile veri bitlerinin renkle ayrılması, düzeltme sonrası verinin (Data Out) gösterilmesi

## Nasıl çalışıyor?

Veri bitleri, 2'nin kuvveti olmayan konumlara (3, 5, 6, 7, 9 ...) yerleştirilir. 1, 2, 4, 8 ... konumlarındaki her parite biti, konum numarasında o biti içeren konumların XOR'udur. Okuma sırasında parite kontrolleri tekrar yapılır; tutmayan kontrollerin konum değerlerinin toplamı **sendromu** verir. Sendrom, tek bit hatasında doğrudan hatalı bitin konumudur.

Klasik Hamming kodu yalnızca tek bit hatasını düzeltebilir: iki bit bozulduğunda sendrom yanlış bir bite işaret eder ve sessizce yanlış düzeltme yapılır. Bunu önlemek için konum 0'a tüm kod kelimesinin **genel parite biti (P0)** eklendi:

| Sendrom | Genel parite | Sonuç |
|---|---|---|
| 0 | 0 | Hata yok |
| 0 | 1 | Hata P0 bitinde, veri sağlam |
| ≠ 0 | 1 | Tek bit hatası, sendromun gösterdiği bit düzeltilir |
| ≠ 0 | 0 | Çift bit hatası, tespit edilir ama düzeltilemez |

![Çift bit hatası tespit ediliyor](ekran-goruntuleri/cift-bit-hatasi.png)

## Çalıştırma

Kurulum gerekmez. `index.html` dosyasını tarayıcıda açmak yeterli. Kütüphane kullanılmadı: HTML, CSS ve JavaScript.

## Ders tesliminden sonra eklenenler

Teslim edilen sürüm tek bit hatalarını doğru düzeltiyordu, ancak iki bit bozulduğunda yanlış biti düzeltiyor, sendrom kod uzunluğunu aştığında da çıktıya fazladan bit ekliyordu. Bu sürümde:

- Genel parite biti (P0) ile çift bit hatası tespiti eklendi
- Düzeltme sonrası veri bitleri (Data Out) ayrıca gösteriliyor
- "Hataları temizle" düğmesi ve parite/veri bitleri için renk açıklaması eklendi

Mantık, 8, 16 ve 32 bitlik rastgele verilerde olası tüm tek ve çift bit hatalarıyla (22.480 durum) test edildi.

## Geliştirici

Enes Erkani
