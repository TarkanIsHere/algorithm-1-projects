<h1 align="center"><a name="baslangic"></a>Algoritma 1</h1>

<p align="center">Python ile yazdığım 10 ders ödevi ve iki kişilik bir terminal oyunu.</p>

<p align="center">
  <a href="#oyun">Final oyunu</a> &nbsp;·&nbsp;
  <a href="#hesaplar">01–05 &nbsp; Hesaplamalar</a> &nbsp;·&nbsp;
  <a href="#voleybol">06–07 &nbsp; Voleybol</a> &nbsp;·&nbsp;
  <a href="#bilyeler">08 &nbsp; Bilyeler</a> &nbsp;·&nbsp;
  <a href="#okculuk">09–10 &nbsp; Okçuluk</a>
</p>

<a name="oyun"></a>
## Final projesi · Taş sıkıştırma oyunu

İki kişi aynı terminalde sırayla oynar. Taşlar yatay veya dikey ilerler, başka bir taşın üzerinden atlayamaz. Rakibin taşını iki taşınızın arasına sıkıştırarak alırsınız. Köşede ise iki komşu kareyi tutmanız yeterli. Rakibin tek taşı kaldığında kazanırsınız.

### Üç hamlede ilk taşı almak

İlk oyuncu için **X** 🔵, ikinci oyuncu için **O** 🟠 seçin. Tahta boyutunu `4` girin. Hamleyi yazarken başlangıç ve hedef kareleri arasında bir boşluk bırakın.

<table>
  <thead>
    <tr>
      <th colspan="5">1. hamle &nbsp; · &nbsp; X</th>
      <th colspan="5">2. hamle &nbsp; · &nbsp; O</th>
      <th colspan="5">3. hamle &nbsp; · &nbsp; X</th>
    </tr>
    <tr>
      <th></th><th>A</th><th>B</th><th>C</th><th>D</th>
      <th></th><th>A</th><th>B</th><th>C</th><th>D</th>
      <th></th><th>A</th><th>B</th><th>C</th><th>D</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <th>1</th><td>🟠</td><td>🟠</td><td>🟠</td><td>🟠</td>
      <th>1</th><td>🟠</td><td></td><td>🟠</td><td>🟠</td>
      <th>1</th><td>🟠</td><td></td><td>🟠</td><td>🟠</td>
    </tr>
    <tr align="center">
      <th>2</th><td></td><td></td><td></td><td></td>
      <th>2</th><td></td><td></td><td></td><td></td>
      <th>2</th><td></td><td></td><td></td><td></td>
    </tr>
    <tr align="center">
      <th>3</th><td>🔵</td><td></td><td></td><td></td>
      <th>3</th><td>🔵</td><td>🟠</td><td></td><td></td>
      <th>3</th><td>🔵</td><td></td><td>🔵</td><td></td>
    </tr>
    <tr align="center">
      <th>4</th><td></td><td>🔵</td><td>🔵</td><td>🔵</td>
      <th>4</th><td></td><td>🔵</td><td>🔵</td><td>🔵</td>
      <th>4</th><td></td><td>🔵</td><td></td><td>🔵</td>
    </tr>
    <tr align="center">
      <td colspan="5"><code>4A 3A</code></td>
      <td colspan="5"><code>1B 3B</code></td>
      <td colspan="5"><code>4C 3C</code></td>
    </tr>
  </tbody>
</table>

**Üçüncü hamlede** X, `4C` karesinden `3C` karesine ilerler. `3B` üzerindeki O iki mavi taş arasında kalır ve tahtadan çıkar.

[Oyunun kaynak kodu](Final_Project.py) &nbsp;·&nbsp; 2 oyuncu &nbsp;·&nbsp; 4×4 ile 8×8 arasında tahta boyutu

### Çalıştırma

Her dosya tek başına çalışır. Python 3 yeterli. Proje klasöründe aşağıdaki komutu çalıştırın. Ödevleri denemek için komutta ilgili dosyanın adını kullanın.

```bash
python3 Final_Project.py
```

<a name="hesaplar"></a>
## 01–05 · Not, puan ve ücret hesapları

### [01 · Dönem sonu notu ve fiyat değişimi](Project_1.py)

Laboratuvar, ara sınav ve final notları farklı ağırlıklarla ortalamaya katılır. Aşağıdaki örnekte öğrenci tam **70** puanla geçer.

| | Laboratuvar | Ara sınav | Final | Toplam |
| :--- | ---: | ---: | ---: | ---: |
| Ağırlık | %20 | %30 | %50 | %100 |
| Not | 80 | 60 | 72 | |
| Ortalamaya katkı | 16 | 18 | 36 | **70** |

Dosyanın ikinci bölümünde bir ürünün iki aylık fiyatı karşılaştırılır. Fiyat 100 TL’den 120 TL’ye çıkarsa program hem 20 TL’lik farkı hem de %20’lik artışı gösterir.

### [02 · Yerel kredi ve AKTS ile not ortalaması](Project_2.py)

Aynı iki dersin notlarıyla iki farklı ortalama hesaplanır. Yerel kredi, haftalık teorik ders saatine uygulama saatinin yarısı eklenerek bulunur.

| Ders | Not | Yerel kredi | AKTS |
| :--- | ---: | ---: | ---: |
| 1. ders | 80 | 3 | 6 |
| 2. ders | 60 | 3 | 4 |
| **Ağırlıklı ortalama** | | **70** | **72** |

İlk dersin AKTS’si daha yüksek olduğu için 80’in ortalamadaki payı artar.

### [03 · Voleybolda maç puanları](Project_3.py)

İki takımın kazandığı set sayılarını lig puanına çevirir. Maçı beşinci sete taşıyan takım, maçı kaybetse bile bir puan alır.

| Maç sonucu | Kazanan | Kaybeden |
| :---: | :---: | :---: |
| **3–0** veya **3–1** | 3 puan | 0 puan |
| **3–2** | 2 puan | 1 puan |

### [04 · Oyuncunun maç başına maliyeti ve serbest kalma bedeli](Project_4.py)

14 takımlı ligde her takım normal sezonda 26 maç oynar. İlk sekize giren takımların play-off maçları da hesaba katılır. Serbest kalma bedeli ise oyuncunun yaşına bağlıdır.

> **24 yaş · 300.000 TL yıllık ücret · 4 play-off maçı**<br>
> Toplam 30 maç için maç başına maliyet **10.000 TL**, serbest kalma bedeli **150.000 TL** olur.

### [05 · Satış temsilcilerinin net maaşları](Project_5.py)

Brüt maaşa ödevde tanımlanan üç vergi oranından biri uygulanır. Aşağıdaki maaşları sırayla girip `0` ile bitirdiğinizde program ortalama net maaşı ve toplam vergiyi hesaplar.

| Brüt maaş | Vergi oranı | Kesinti | Net maaş |
| ---: | ---: | ---: | ---: |
| 10.000 TL | %15 | 1.500 TL | 8.500 TL |
| 20.000 TL | %20 | 4.000 TL | 16.000 TL |
| 30.000 TL | %25 | 7.500 TL | 22.500 TL |

<details>
<summary>Özet raporda neden en az bir yüksek maaş gerekiyor?</summary>

Program, brüt maaşı 50.000 TL’yi aşanların yüksek maaş grubu içindeki oranını hesaplar. En az 25.000 TL kazanan kimse yoksa bu işlemde payda sıfır olur.

</details>

<a name="voleybol"></a>
## 06–07 · Voleybol

### [06 · Sezon istatistikleri](Project_6.py)

Üçüncü ödevde maçın set sonucunu doğrudan giriyorduk. Burada her setin skorunu giriyoruz. Bir takım üç set kazandığında maç biter. Sezon sonunda kaç maçın beş sete uzadığını, kaçını set vermeden kazandığımızı ve en büyük sayı farkının hangi rakibe karşı oluştuğunu görebiliriz.

### [07 · Tek maçlık örnek](Project_7.py)

Bu dosyanın içeriği 6. ödevle birebir aynı. Bir maçlık sezon girip rakip olarak Kuzey’i seçtiğimizde aşağıdaki skorlarla **3–0** kazanıyoruz.

| Takım | 1. set | 2. set | 3. set | Toplam sayı | Set |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Biz | **25** | **25** | **25** | **75** | **3** |
| Kuzey | 21 | 23 | 18 | 62 | 0 |

Sayı farkı **13**. Sezon sonundaki galibiyet yüzdelerinin hesaplanabilmesi için her iki dosyada da en az bir galibiyet gerekir.

<a name="bilyeler"></a>
## [08 · Bilye kutularında ağırlık kontrolü](Project_8.py)

Her kutuda en az 10 bilye bulunur. İlk üç ölçümde tekrarlanan ağırlık referans alınır. Üçü de farklıysa veya sonradan ikinci bir sapma bulunursa program kalan bilyeleri sormadan kutuyu iadeye ayırır.

| İlk 9 bilyenin her biri | Son bilye | Sonuç |
| ---: | ---: | :--- |
| 100 mg | 95 mg | ↓ %5 daha hafif |
| 100 mg | 100 mg | Tümü eşit |
| 100 mg | 105 mg | ↑ %5 daha ağır |

Özet rapor ağır ve hafif bilyelerin ortalamalarını ayrı ayrı hesaplar. Raporu görmek için ilk ve son satırdaki kutuları aynı çalıştırmada girin.

<a name="okculuk"></a>
## 09–10 · Okçuluk

### [09 · Eşit puanlı sporcuların sıralaması](Project_9.py)

En az sekiz sporcunun katıldığı yarışmada her atış için `0` veya `5` ile `10` arasında bir puan girilir. Atış 10 puanlık bölgeye geldiyse program okun merkezdeki X bölgesine isabet edip etmediğini de sorar.

| Sıra | Sporcu | İki atış | Toplam | 10 sayısı | X sayısı |
| :---: | :--- | :--- | ---: | ---: | ---: |
| **1** | **Ada** | 10 (X), 8 | 18 | 1 | **1** |
| 2 | Can | 10, 8 | 18 | 1 | 0 |
| 3 | Ece | 9, 9 | 18 | 0 | 0 |

İlk üç sporcu da 18 puan topladı. Ada ve Can birer kez 10 vurdukları için Ece’nin önünde. Ada’yı birinci sıraya taşıyan ise X isabeti.

### [10 · Puan dağılımı ve rüzgâr](Project_10.py)

En az 10 okçunun puanları tur tur girilir. Program her okçunun hangi puandan kaç kez aldığını ve toplam puanını gösterir. Ok hedefi ıskaladığında o sırada esen rüzgârın adını da sorar.

**10 atıştan 3’ü ıska** &nbsp;·&nbsp; Rüzgâr tablosundaki yüzdeler yalnızca bu üç atışı kapsar.

```text
Lodos    ████████████░░░░░░   2 / 3   %66,67
Poyraz   ██████░░░░░░░░░░░░   1 / 3   %33,33
```

[Başa dön ↑](#baslangic)
