# Katkı Rehberi

Katkılara açığız. Bu dosya, projeye bir şey eklemenin en hızlı yolunu anlatır.

## Kurulum

Kurulum yok. Depoyu klonla ve `index.html` dosyasına çift tıkla.

```bash
git clone https://github.com/bilalfarukozdemir/kul-ve-kivilcim.git
cd kul-ve-kivilcim
```

Testler için yalnızca Node gerekir (16+):

```bash
node tests/run.js            # 55 birim + duman testi
node tests/run.js --sim 250  # denge simülasyonu
node tests/tani.js           # karşılaşma bazlı tanı
```

Yerel sunucuyla açmak istersen (tarayıcı sürücüsünü çalıştırmak için gerekli):

```bash
python -m http.server 8777
```

## Altın kural: motor arayüzü bilmez

`js/game/combat.js` senkrondur, saftır ve DOM'a dokunmaz. Yaptığı her şeyi
`log` dizisine olay olarak yazar; arayüz o günlüğü sonradan animasyona çevirir.

**Savaş mantığına `document`, `setTimeout` veya animasyon sokma.** Bu ayrım
sayesinde oyun Node üzerinde deterministik test edilebiliyor ve dengesi
ölçülebiliyor. Bozulursa projenin en değerli özelliği gider.

Görsel bir şeye ihtiyacın varsa motora yeni bir olay türü ekle
(`C.olay({ t: 'yeniSey', ... })`) ve `js/ui/savasEkrani.js` içindeki `isle()`
fonksiyonunda karşıla.

## Yeni kart eklemek

`js/data/cards.js` içinde tek bir kayıt yeterli:

```js
K('kor_darbesi', {
  ad: 'Kor Darbesi', tur: 'saldiri', nadirlik: 'siradan', bedel: 1,
  yol: 'yangin', hedef: 'dusman',
  v:  { d: 8, a: 2 },        // temel değerler
  vu: { d: 11, a: 3 },       // yükseltilmiş (v'nin üzerine yazılır)
  metin: '{d} hasar ver. {a} Akkor kazan.',
  et: function (C, k, h, o) { C.vur(C.p, h, o.v.d); C.akkorEkle(o.v.a); }
});
```

Kurallar:

- Sayıları `et` içine gömme; `v` / `vu` içine koy ve `metin`de `{anahtar}`
  ile göster. Arayüz değerleri oradan doldurur, yükseltmeyle değişenleri
  otomatik vurgular. Testler de değerleri buradan okur.
- `js/ui/kart.js` içindeki `IKON` tablosuna bir emoji ekle.
- `nadirlik`: `siradan` · `nadir` · `efsanevi` (ödül havuzları buna göre).
- `yol`: `yangin` · `kul` · `demir` · `genel`.
- Kart otomatik olarak ödül havuzuna, dükkana ve duman testlerine girer.

## Yeni düşman eklemek

`js/data/enemies.js`:

```js
E('kor_yarasa', {
  ad: 'Kor Yarasası', art: '🦇', hp: [18, 23], perde: 1,
  hamleSec: function (C, e) {
    return C.rng.chance(60)
      ? M('isir', { tip: 'saldiri', hasar: 8 }, function (C, e) { C.vur(e, C.p, 8); })
      : M('kac', { tip: 'savunma', ipucu: '7 blok' },
          function (C, e) { C.blokVer(e, 7, { ham: true }); });
  }
});
```

Sonra aynı dosyanın altındaki `KARSILASMALAR` tablosuna ekle. Niyette yazan
hasar oyuncuya gösterilirken Güç/Zayıflık/Kırılganlık hesaba katılarak
yeniden hesaplanır — sen ham değeri yaz.

## Rastgelelik

`Math.random()` **kullanma.** Her şey tohumdan türer, yoksa koşular
tekrarlanamaz ve testler kırılganlaşır.

- Savaş içinde: `C.rng` (`.chance(60)`, `.pick(dizi)`, `.range(a,b)`, `.shuffle()`)
- Koşu düzeyinde: `run.rng.s('harita' | 'kart' | 'olay' | 'yadigar' | 'iksir')`

Ayrı akışlar var ki bir yerde yapılan fazladan çekiliş diğerlerini kaydırmasın.

## Denge değişiklikleri

Denge tahminle değil ölçümle ayarlanıyor. Bir sayıyı değiştirdiysen:

```bash
node tests/run.js --sim 250   # kazanma oranı, perde başına ölüm, can defteri
node tests/tani.js            # hangi karşılaşma ne kadar can götürüyor
```

Karar noktaları:

- Perde 1'in normal savaşları başlangıç destesiyle 2–12 can arasında olmalı.
- Patronlar iyi kurulmuş bir desteyle geçilebilmeli (bkz. README tablosu).
- Botun kazanma oranı **alt sınırdır** — bot kasten vasat oynar, sentezlenen
  desteleri kurmaz. %0'a düşerse bir şey kırılmıştır.

Testlerdeki beklenen değerler kart verisinden türetilir, sabit yazılmaz.
Bir testte sabit sayı görürsen düzeltmek de bir katkıdır.

## Arayüz değişiklikleri

Yerleşimi koddan doğrulamak zor. Değişiklikten sonra tarayıcı sürücüsünü
çalıştır:

1. Oyunu yerel sunucuyla aç.
2. Konsola `tests/tarayici-surucu.js` içeriğini yapıştır.
3. `__surucuBaslat(5)` çalıştır, `__t.hata` boş kalmalı.

Sürücü oyunu baştan sona kendi oynar; pencere akışlarındaki tıkanmaları ve
çözülmeyen döngüleri yakalar.

## Pull request

- Dal adı: `kart/...`, `dusman/...`, `denge/...`, `arayuz/...`, `duzeltme/...`
- PR açmadan önce `node tests/run.js` yeşil olmalı (CI de koşturur).
- Denge değiştiren PR'larda simülasyon çıktısını PR açıklamasına yapıştır.
- Kod stili: mevcut dosyalara bak. ES5 uyumlu `var`/`function`, 2 boşluk
  girinti, Türkçe tanımlayıcılar. Derleme adımı yok, o yüzden modül sözdizimi
  (`import`/`export`) kullanma — `file://` üzerinde çalışmaz.

## Fikir mi var, hata mı buldun?

Issue aç. Özellikle şunlar değerli:

- **Denge geri bildirimi**: hangi savaş sıkıcı, hangi kart hiç oynanmıyor,
  nerede tıkandın. Bunlar ölçümle bulunamıyor.
- **Tohum paylaşımı**: bir koşuda garip bir şey olduysa tohumu yaz, birebir
  aynısı yeniden üretilebilir.
