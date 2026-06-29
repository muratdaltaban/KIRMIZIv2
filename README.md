# Benim Adım Kırmızı — Dramaturji Dosyası

Tek sayfa statik site. `index.html` + `assets/`.

## Yayınlama (Netlify)
Depoyu Netlify'a bağla; build komutu yok, publish dizini kök (`.`). index.html otomatik kök sayfa olur.

## Düzenleme
İçerik, CSS ve JS hepsi index.html içinde. Görselleştirmeler `const DATA` nesnesinden beslenir (yine index.html içinde). Fontlar, poster önizlemeleri ve indirilebilir dosyalar `assets/` altında — taşıma, yola dokunma.
