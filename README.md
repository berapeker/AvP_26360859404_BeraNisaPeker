# Isı ve Malzeme Laboratuvarı — Isıl Deney Simülasyonu

**Ders:** Algoritmalar ve Programlama (AvP)
**Kurum:** Bursa Teknik Üniversitesi — Bilgisayar Mühendisliği
**Öğrenci:** Bera Nisa Peker (26360859404)

## Proje Özeti
Bu proje, C dili ile geliştirilmiş konsol tabanlı bir ısıl deney simülasyonudur. Program kullanıcıdan mühendis adı ve sicil numarasını aldıktan sonra deney menüsü üzerinden sekiz farklı malzeme için hesaplamalar yapar ve çıktıları deney tutanağı biçiminde sunar.

## Kapsanan Malzemeler (İndis 0–7)
0. Alüminyum
1. Bakır
2. Demir
3. Gümüş
4. Altın
5. Kurşun
6. Titanyum
7. Cam

## Simülasyondaki Deneyler
1. Isı Miktarı Deneyi
2. Sıcaklık Değişimi Deneyi
3. Kütle Ölçüm Deneyi
4. Isı Sığası Deneyi
5. Boyca Uzama Deneyi
6. Hacimce Genleşme Deneyi
7. Isı İletimi Deneyi
8. Isıtıcı Süresi Deneyi
9. Isıl Denge (Kalorimetre) Deneyi

## Teknik Özellikler
- Tüm hesaplamalarda SI birimleri kullanılır.
- Malzeme verileri `struct` kullanılmadan paralel dizilerde tutulur; dizi erişimleri pointer aritmetiği (`*(ptr + i)`) ile yapılır.
- Her deneyde sonuçlar `malloc` / `calloc` ile ayrılan dinamik dizilere yazılır, `enBuyukEnKucuk` fonksiyonu ile en yüksek/en düşük değerler bulunur ve bellek `free` ile serbest bırakılır.
- Negatif fiziksel büyüklükler ternary operatör (`?:`) ile mutlak değere çevrilir; sıfıra bölme ve geçersiz menü seçimleri kontrol edilir.

## Derleme ve Çalıştırma
```bash
gcc main.c -o simulasyon -lm
./simulasyon
