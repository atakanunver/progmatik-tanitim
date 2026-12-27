# Progmatik — Haftalık Ders Programı Planlayıcı

Progmatik, okulun haftalık ders programını tarayıcıdan hazırlayan bir web uygulamasıdır. Öğretmen, sınıf, derslik ve ders saati bilgilerini alır; Google OR-Tools CP-SAT çözücüsüyle kısıtlara uyan bir program üretir. Bu depo tanıtım amaçlıdır; kaynak kod herkese açık değildir.

## Nasıl çalışır?

```mermaid
flowchart LR
  A["Öğretmen, sınıf,<br/>derslik ve dersler"] --> B["Kısıtlar"]
  B --> C["CP-SAT çözücü"]
  C --> D["Sürükle-bırak<br/>düzenleme"]
  D --> E["Raporlar ve PDF"]
```

## Özellikler

- **Adım adım hazırlık:** Veri girişinden rapora kadar sıralı ekranlar.
- **Otomatik dağıtım:** Çakışmaları ve öğretmen kısıtlarını hesaba katar.
- **Kısmi çözüm:** Yerleşmeyen dersleri gizlemez, listeler.
- **Sürükle-bırak düzenleme:** Dersler elle taşınabilir ve takas edilebilir.
- **Derslik kapasitesi:** Ortak kullanılan derslikler programa katılır.
- **Raporlar:** Hazırlanan program PDF olarak alınır.

Kullanılan teknolojiler: Python, FastAPI, OR-Tools CP-SAT, SQLite, React, TypeScript.

## Son Güncellemeler

- **15 Kasım 2026:** Arayüz okulun ortak cam temasına geçti.
- **14 Kasım 2026:** Adım adım ekranlar, raporlar, PDF ve sürükle-bırak düzenleyici eklendi.

## Geliştirici ve Okul

**Şehit Murat Ustaoğlu Anadolu Lisesi** — Kurşunlu / Çankırı  
Geliştirici: **Atakan Ünver** · [Diğer projeler](https://github.com/atakanunver/atakanunver)
