# Algoritma 1

Bu depoda Algoritma 1 dersinde Python ile yazdığım [10 ödev](#ödevler) ve final projem var. Üçüncü ödevde tek bir voleybol maçının sonucundan lig puanlarını hesapladım. Altıncı ödevde aynı spora dönüp bu kez bütün sezonu set set takip ettim. Finalde ise iki kişinin aynı terminalde oynayabildiği bir taş oyunu yazdım.

Her dosya tek başına çalışır. Python 3 dışında bir şey kurmanız gerekmez. Proje klasöründe terminali açıp denemek istediğiniz dosyayı çalıştırın.

```bash
python3 Final_Project.py
```

## [Final projesi · Taş sıkıştırma oyunu](Final_Project.py)

İki oyuncu birer simge seçer. Tahta boyutu 4×4 ile 8×8 arasında değişir. İlk oyuncu alt sıradan, ikinci oyuncu üst sıradan başlar. Amaç rakibin taş sayısını bire düşürmek.

Taşlar yatay veya dikey ilerler ve başka bir taşın üzerinden atlayamaz. Rakibin taşını kendi iki taşınızın arasına sıkıştırırsanız o taşı alırsınız. Köşedeki bir taşı almak için köşeye komşu iki kareyi tutmanız yeterli.

### Üç hamlede ilk taşı almak

Oyuncular için sırasıyla `X` ve `O`, tahta boyutu için `4` girin. Hamle yazarken önce satır numarasını, ardından büyük harfle sütunu yazın. Başlangıç ve hedef kareleri arasında bir boşluk bırakın.

1. **X** → `4A 3A`
2. **O** → `1B 3B`
3. **X** → `4C 3C`

```text
   Son hamleden önce          Son hamleden sonra
    A   B   C   D              A   B   C   D
  -----------------          -----------------
1 | O |   | O | O |        1 | O |   | O | O |
  -----------------          -----------------
2 |   |   |   |   |        2 |   |   |   |   |
  -----------------          -----------------
3 | X | O |   |   |        3 | X |   | X |   |
  -----------------          -----------------
4 |   | X | X | X |        4 |   | X |   | X |
  -----------------          -----------------
```

Son hamlede `3B` karesindeki **O**, `3A` ve `3C` arasına sıkışır. Oyun bu taşı tahtadan kaldırır ve sıra **O** oyuncusuna geçer.

## Ödevler

### [1 · Dönem sonu notu ve fiyat değişimi](Project_1.py)

Dosyada art arda çalışan iki hesap var. İlkinde laboratuvar notunun %20’si, ara sınavın %30’u ve finalin %50’si alınır. Geçme sınırı 70’tir. İkincisinde bir ürünün iki aylık fiyatı karşılaştırılır ve aradaki fark hem tutar hem yüzde olarak gösterilir.

### [2 · Yerel kredi ve AKTS ile not ortalaması](Project_2.py)

Aynı iki dersin notları, kullanılan kredi sistemine göre farklı ortalamalar verebilir. Program yerel krediyi hesaplarken teorik ders saatine uygulama saatinin yarısını ekler.

| Ders | Not | Yerel kredi | AKTS |
| --- | ---: | ---: | ---: |
| 1. ders | 80 | 3 | 6 |
| 2. ders | 60 | 3 | 4 |

Bu örnekte yerel krediler eşit olduğu için ortalama **70** çıkar. AKTS hesabında ilk dersin ağırlığı daha fazla olduğu için ortalama **72** olur.

### [3 · Voleybolda maç puanları](Project_3.py)

İki takımın kazandığı set sayılarına göre lig puanlarını dağıtır. Maç 3–0 veya 3–1 biterse kazanan 3 puan alır, kaybeden puan alamaz. Maç 3–2 biterse puanlar 2 ve 1 olarak paylaşılır.

### [4 · Oyuncunun maç başına maliyeti ve serbest kalma bedeli](Project_4.py)

14 takımlı ligde her takım normal sezonda 26 maç oynar. İlk sekize giren takımların play-off maçları da hesaba katılır. Örneğin yılda 300.000 TL kazanan 24 yaşındaki bir oyuncunun takımı 4 play-off maçı oynarsa maç başına maliyeti 10.000 TL, yaşına göre serbest kalma bedeli 150.000 TL olur.

### [5 · Satış temsilcilerinin net maaşları](Project_5.py)

Her temsilcinin brüt maaşına ödevdeki üç vergi oranından biri uygulanır. `0` girildiğinde program maaş gruplarındaki kişi sayılarını, ortalama net maaşı ve toplam vergiyi gösterir.

Özet raporu denemek için sırasıyla `10000`, `20000`, `30000` ve `0` girin. Programın yüksek maaş grubundaki oranı hesaplayabilmesi için en az bir maaşın 25.000 TL veya üzerinde olması gerekir.

### [6 · Voleybolda sezon istatistikleri](Project_6.py)

Her maç için rakibin adı ve set skorları girilir. Takımlardan biri üç set kazandığında program o maçın sayı toplamlarını ve set başına ortalamalarını gösterir. Sezon özetinde kaç maçın beş sete uzadığı, takımın kaç maçı set vermeden kazandığı ve en büyük sayı farkının hangi rakibe karşı oluştuğu yer alır.

### [7 · Voleybolda maç özeti](Project_7.py)

Bu dosyanın içeriği 6. ödevle birebir aynı. Tek maçlık bir deneme için setleri `25–21`, `25–23` ve `25–18` olarak girin. Program 3–0 biten maçta takımın 75, rakibin 62 sayı aldığını ve aradaki farkın 13 olduğunu gösterir. Her iki dosyada da sezon sonu yüzdelerini hesaplamak için en az bir galibiyet gerekir.

### [8 · Bilye kutularında ağırlık kontrolü](Project_8.py)

Her kutuda en az 10 bilye bulunur. Program ilk üç ölçümde tekrarlanan ağırlığı referans alır. Tek bir bilye farklıysa ne kadar ağır veya hafif olduğunu hesaplar. İlk üç ölçüm birbirinden farklıysa ya da ikinci bir sapma bulunursa kalan bilyeleri sormadan kutuyu iadeye ayırır.

Özet rapor için hem ağır hem de hafif bilye örneği gerekir. İki kutuda da ilk dokuz bilyenin ağırlığını 100 mg girin. Son bilye ilk kutuda 105 mg, ikinci kutuda 95 mg olsun. Program birinin %5 daha ağır, diğerinin %5 daha hafif olduğunu gösterir.

### [9 · Okçulukta eşit puanlı sporcuların sıralaması](Project_9.py)

En az sekiz sporcunun katıldığı yarışmada her atış için `0` veya `5` ile `10` arasında bir puan girilir. Atış 10 puanlık bölgeye geldiyse program okun merkezdeki X bölgesine isabet edip etmediğini de sorar.

Aşağıdaki örnekte üç sporcu da 18 puan topladı. Ada ve Can birer kez 10 vurdukları için Ece’nin önünde. Ada’yı birinci sıraya taşıyan ise X isabeti.

| Sıra | Sporcu | İki atış | Toplam | 10 sayısı | X sayısı |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | Ada | 10 (X), 8 | 18 | 1 | 1 |
| 2 | Can | 10, 8 | 18 | 1 | 0 |
| 3 | Ece | 9, 9 | 18 | 0 | 0 |

### [10 · Okçulukta puan dağılımı ve rüzgâr](Project_10.py)

En az 10 okçunun puanları tur tur girilir. Program her okçunun hangi puandan kaç kez aldığını ve toplam puanını tabloya döker. Ok hedefi ıskaladığında o sırada esen rüzgârın adını da sorar.

Rüzgâr tablosundaki yüzdeler yalnızca ıskaları kapsar. Örneğin 10 atıştan 3’ü ıska geçerse ve bunların 2’sinde lodos esiyorsa tabloda lodosun payı **%66,67** görünür.
