# İkilik (Binary) Sayı Sistemine Dönüşüm

## Nerede karşılaştım?
Bilgisayar Mühendisliğine Giriş dersinde bilgisayarların verileri bellekte 0 ve 1'lerle nasıl sakladığını ve sayı sistemleri arasındaki dönüşümleri işlerken karşılaştım.

## Ne öğrendim?
Onluk (decimal) tabandaki pozitif bir tam sayıyı ikilik (binary) tabana çevirmek için sayı bölüm 0 olana kadar sürekli 2'ye bölünür. Her adımda elde edilen kalanlar (0 veya 1) not edilir ve en son adımdan ilk adıma doğru tersten yan yana yazıldığında sayının ikilik karşılığı bulunur.

## Örnek
```
Onluk tabandaki 13 sayısını ikilik tabana çevirme:

13 / 2 = 6, kalan 1
 6 / 2 = 3, kalan 0
 3 / 2 = 1, kalan 1
 1 / 2 = 0, kalan 1

Kalanları sondan başa okuyunca: 13 (10) = 1101 (2)

Sağlama:
(1 x 2^3) + (1 x 2^2) + (0 x 2^1) + (1 x 2^0) = 8 + 4 + 0 + 1 = 13
```

## Kaynak
[İkili sayı sistemi - Vikipedi](https://tr.wikipedia.org/wiki/%C4%B0kili_say%C4%B1_sistemi)
