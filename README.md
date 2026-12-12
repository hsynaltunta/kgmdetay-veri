# KGM Detay veri deposu

KGM Detay Android uygulamasının (Torres EVX araç bilgileri ve Android Auto) internetten okuduğu açık veriler.
Uygulama bu dosyaları günde en çok bir kez indirir; aynı veriler uygulamanın içinde yedek olarak da durur.

## Fiyatlar

- `fiyatlar.json`: şarj işletmecilerinin AC / DC fiyatları (TL/kWh, KDV dahil) ve il bazlı benzin / motorin fiyatı.
- `guncelle.py`: dosyayı üretir (şarj: sarjharitasi.tr, akaryakıt: Opet).
- `.github/workflows/fiyat-guncelle.yml`: her gün 05:00 UTC (08:00 TR) çalışır, fiyat değişmişse dosyayı kendisi
  commit eder. Actions sekmesinden "Run workflow" ile elle de çalıştırılabilir.

## Araç verileri

`surum.json` dosya listesini ve sürümlerini tutar; uygulama yalnızca sürümü değişen dosyaları indirir.

- `ariza_kodlari.json`: Türkçe arıza kodu açıklamaları
- `mudahale_yontemleri.json`: arıza kodlarına genel kontrol / müdahale yöntemleri
- `obdb_library.json`: OBDb sinyal tanımları (CC BY-SA 4.0)
- `tarama_durumu.json`: modellerin tarama kapsamı
- `profiles/`: araç profilleri (Torres EVX: `wican_kgm_torres_evx.json`)

Bir dosya değiştirildiğinde `surum.json` içindeki sürümü de değiştirin (ör. içeriğin SHA-256'sının ilk 10 hanesi).

Kişisel veri (şasi numarası, SIM kimliği) bu depoya konmaz.
