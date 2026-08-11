# Kül ve Kıvılcım

[![testler](https://github.com/bilalfarukozdemir/kul-ve-kivilcim/actions/workflows/test.yml/badge.svg)](https://github.com/bilalfarukozdemir/kul-ve-kivilcim/actions/workflows/test.yml)
[![lisans: MIT](https://img.shields.io/badge/lisans-MIT-f97316.svg)](LICENSE)
[![bağımlılık](https://img.shields.io/badge/bağımlılık-yok-9c9188.svg)](#)

Türkçe, tarayıcıda çalışan bir **roguelike deckbuilder**. Üç perde, dallanan
harita, 87 kart, 33 düşman, 38 yadigâr, 18 iksir, 16 olay.

**Tek bir varlık dosyası yok.** Ne resim, ne ses, ne yazı tipi. Düşmanlar elle
yazılmış SVG siluetler, kart resimleri kartın kimliğinden türetilen mühürler,
ses efektleri ve müzik WebAudio ile anlık sentezleniyor. Depoda `.png` yok
çünkü hiçbir yerde gerekmiyor.

**▶ [Tarayıcıda oyna](https://bilalfarukozdemir.github.io/kul-ve-kivilcim/)**

## Oynamak

**`index.html` dosyasına çift tıkla.** Kurulum, derleme, sunucu yok — hepsi
klasik `<script>` etiketleriyle yüklendiği için `file://` üzerinden çalışır.

İstersen yerel sunucuyla da açabilirsin:

```bash
python -m http.server 8777
```

Koşu her odada `localStorage`'a otomatik kaydedilir; sekmeyi kapatıp geri
dönebilirsin. Aynı **tohum** aynı koşuyu üretir (harita, ödüller, düşman canları).

## Oyunun kalbi: Akkor

Standart deckbuilder iskeletinin (3 enerji, 5 kart, blok tur başında sıfırlanır)
üstüne tek bir özgün kaynak eklendi:

**Akkor** savaş boyunca birikir, turlar arasında kaybolmaz. Kartların bir kısmı
Akkor üretir; bir kısmı **tümünü harcayıp** biriken miktarla ölçeklenen bir etki
verir (Patlama: her Akkor için 4 hasar). Asıl karar şu: *ne zaman boşaltacaksın?*
Bir tur daha biriktirmek daha büyük bir patlama demek — o turu atlatabilirsen.

Üç yol bu kaynağı farklı kullanır:

| Yol | Nasıl oynanır |
|---|---|
| **Yangın** | Akkor biriktir, sonra patlat. Ani ve yüksek hasar. |
| **Kül** | Yanık yığ, çoklu vuruşlarla yıprat. Yavaş ama katlanarak büyür. |
| **Demir** | Blok, Diken, Zırh. Hasarı savunmaya çevirirsin. |

## Mimari

Tek kural: **motor arayüzü hiç bilmez.**

```
js/core/     rng.js      tohumlanabilir PRNG, akış başına ayrı sayaç
             util.js     genel yardımcılar
js/data/     cards.js    87 kart (bildirimsel: değer + etki fonksiyonu)
             enemies.js  33 düşman, niyet sistemi, karşılaşma tabloları
             relics.js   38 yadigâr (savaş kancaları + koşu kancaları)
             potions.js  18 iksir
             events.js   16 dallanan olay
             keywords.js durum etkisi sözlüğü
js/game/     combat.js   savaş motoru — SENKRON, saf, DOM bilmez
             run.js      harita üretimi, ödüller, dükkan, kayıt biçimi
             save.js     localStorage
js/ui/       audio.js    sentezlenmiş ses + prosedürel konvolüsyon reverb
             muzik.js    jeneratif arka plan müziği (Hicaz dizisi)
             sanat.js    SVG siluetler (25 şekil) + kart mühürleri
             yanma.js    yanarak yok olma (SVG gürültü maskesiyle aşındırma)
             arkaplan.js paralaks kül, dip kor ışığı, vinyet
             fx.js       canvas parçacıkları, uçuşan sayılar, ekran sarsıntısı
             kart.js     kart görseli (tek bileşen, üç boyut)
             pencere.js  modal + ipucu altyapısı
             savasEkrani.js  günlük oynatıcı + yelpaze + sürükle-bırak
             haritaEkrani.js SVG bağlantılar + düğümler
             ekranlar.js ödül, dükkan, kamp, olay, deste, oyun sonu
js/main.js               ekran yönlendirme, koşu yaşam döngüsü
```

### Görsel ve işitsel katman

**Siluetler.** Her düşman elle yazılmış SVG ilkellerinden (elips, çokgen,
eğri) kurulmuş bir siluet. Üç katman: arkada kor halesi, neredeyse siyah bir
gövde, gövdeye kırpılmış içten sızan ışık. Aşağı kaydırılmış bir kopya alttan
kenar ışığı verir — sahnedeki tek ışık kaynağı zemindeki kor.

**Mühürler.** 87 karta tek tek ikon çizmek yerine, her kart kimliğinden
türetilmiş benzersiz bir işaret alır: merkez biçim türe göre (saldırı sivri,
güç köşeli, beceri yuvarlak), ışınlar ve yay ise kart adının karmasından.
Aynı kart her zaman aynı mührü alır.

**Yanma.** `feTurbulence` bir gürültü dokusu üretir; `feColorMatrix` o dokunun
R kanalını eşikleyerek alfaya taşır. Eşik büyüdükçe ögenin alfası düzensiz
biçimde erir. Aynı gürültü biraz daha büyük eşikle ikinci kez uygulanınca iki
maskenin farkı "az sonra yanacak" bandı verir — o bant turuncuya boyanıp kor
hattı olur. Oynanan kartlar ve ölen düşmanlar bu şekilde yok olur.

**Müzik.** Bestelenmiş bir parça değil, her seferinde yeniden kurulan bir
doku. Dört katman (drone yatağı, akor pedi, seyrek melodi, nabız perküsyonu)
**Hicaz** dizisinde çalışır; oyunun durumu katman seviyelerini ve tempoyu
belirler, geçişler yumuşaktır. Menü sakin, patron savaşı yoğun.

### Motor / arayüz ayrımı

`Combat` tamamen senkrondur ve yaptığı her şeyi `log` dizisine olay olarak
yazar, önemli anlarda da görsel bir **anlık görüntü** (`snap`) bırakır.
Arayüz bu günlüğü sonradan gecikmelerle "oynatır": efekt + ses + bekleme,
`snap` geldiğinde ekranı o ana çizer.

Bunun bedeli bir soyutlama katmanı; karşılığı şu: motor Node üzerinde
deterministik olarak test edilebiliyor ve dengesi ölçülebiliyor.

## Test

```bash
node tests/run.js
```

55 birim + duman testi: hasar/blok/durum matematiği (Güç → Zayıflık →
Kırılganlık sırası dahil), Akkor kuralları, deste işlemleri, harita
geçerliliği (her düğüm erişilebilir, bağlantılar kesişmez), kayıt–yükleme
turu, ödül havuzları. Ayrıca **her kart, her düşman, her yadigâr, her iksir
ve her olay seçeneği** en az bir kez çalıştırılır.

> Testlerdeki sayılar kart verisinden türetilir, sabit yazılmaz — denge ayarı
> testleri kırmaz.

```bash
node tests/run.js --sim 250
```

Otomatik oynatıcı ile zorluk başına 250 tam koşu; kazanma oranı, perde başına
ölüm dağılımı, savaş başına can kaybı ve **can ekonomisi defteri** raporlanır.

```bash
node tests/tani.js
```

Tanı koşumu: her karşılaşmayı ayrı ayrı ölçer (kayıp oranı, ortalama can
kaybı, tur sayısı) — hem başlangıç destesiyle hem iyi kurulmuş bir desteyle.

**Arayüz testi:** oyunu aç, konsola `tests/tarayici-surucu.js` içeriğini
yapıştır, `__surucuBaslat(5)` çalıştır. Sürücü oyunu baştan sona kendi oynar
ve yakaladığı hataları `__t.hata` içinde biriktirir.

## Denge

Ölçümle ayarlandı, tahminle değil. Referans noktaları (iyi kurulmuş,
inceltilmiş ve yükseltilmiş deste ile):

| | Kayıp | Ort. can kaybı | Tur |
|---|---|---|---|
| Perde 1 patronu | %0 | 17 | 3.8 |
| Perde 2 patronu | %0 | 53 | 7.8 |
| Perde 3 patronu | %7 | 56 | 6.6 |

Başlangıç destesiyle Perde 1'in normal savaşları 2–11 can arasında maliyetli;
patron ise gerçek bir deste ister. Kasten vasat oynayan otomatik oyuncu 45
katın ortalama 20'sine ulaşıyor — yani oyun beceriyi ödüllendiriyor.

Üç zorluk: **Gezgin** (dengeli), **Kül Yemini** (düşmanlar dayanıklı),
**Kâbus** (acımasız).

## Kısayollar

| Tuş | İşlev |
|---|---|
| `1`–`9` | Eldeki kartı oyna |
| `Boşluk` / `Enter` | Turu bitir |
| `D` | Desteyi göster |
| `Esc` | Menü / pencereyi kapat |

Kart oynamak için tıkla ya da sürükle. Hedef gerektiren kartlarda önce kartı,
sonra düşmanı seç — ya da doğrudan düşmanın üstüne bırak.

## Katkı

Katkılara açık. Yeni kart eklemek tek bir kayıt, yeni düşman eklemek tek bir
fonksiyon — [CONTRIBUTING.md](CONTRIBUTING.md) ikisini de örnekle anlatıyor.

En değerli katkı türü **denge geri bildirimi**: hangi savaş sıkıcı, hangi kart
hiç oynanmıyor, nerede tıkandın. Bunlar simülasyonla bulunamıyor.
[Denge geri bildirimi aç](https://github.com/bilalfarukozdemir/kul-ve-kivilcim/issues/new?template=denge.yml)

Katılan herkesten [Davranış Kuralları](CODE_OF_CONDUCT.md)'na uyması beklenir.

## Lisans

[MIT](LICENSE) — © 2026 Bilal Faruk Özdemir

Emoji karakterler dışında hiçbir üçüncü taraf varlığı kullanılmıyor; emojiler
kullanıcının işletim sistemi yazı tipinden gelir ve depoda yer almaz.
