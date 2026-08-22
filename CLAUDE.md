# Kül ve Kıvılcım

Türkçe, tarayıcıda çalışan roguelike deckbuilder. **Açık kaynak (MIT)**, canlı:
<https://bilalfarukozdemir.github.io/kul-ve-kivilcim/>

Proje ayrıntısı `README.md`'de yazılı — kod yazmadan önce oku, burada tekrarlamıyorum.

## Bu projenin üç kuralı

Bunlar "henüz yapılmadı" değil, **bilinçli mimari kararlar**. Bozma:

1. **Bağımlılık yok.** Ne npm paketi, ne CDN, ne build adımı. `<script>` etiketleri
   ve düz CSS. Bir kütüphane eklemek istiyorsan önce sor — cevap büyük ihtimalle hayır.
2. **Varlık dosyası yok.** Depoda `.png`, `.jpg`, `.mp3`, font dosyası bulunmaz.
   Düşmanlar elle yazılmış SVG, kart görselleri karttan türeyen mühürler, ses
   WebAudio ile anlık sentezleniyor. Görsel gerekiyorsa kodla üret.
3. **`file://` üzerinden çalışmalı.** `index.html`'e çift tıklayınca açılmalı.
   Bu yüzden ES module `import`, `fetch` ile yerel dosya okuma, sunucu gerektiren
   hiçbir şey kullanılamaz.

## Doğrulama

```
node tests/run.js
```

Değişiklikten sonra çalıştır. CI de aynı testleri koşuyor (`.github/workflows/test.yml`),
kırık test doğrudan görünür.

## Dil

Kullanıcıya görünen her metin Türkçe. Kod içi isimlendirme ve yorumlar da Türkçe.

## Açık kaynak

Depo herkese açık. Katkı kuralları `CONTRIBUTING.md`'de, davranış kuralları
`CODE_OF_CONDUCT.md`'de. Commit geçmişi kalıcı ve herkese görünür — kişisel veri,
anahtar veya yarım not girmesin.
