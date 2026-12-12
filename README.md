# MISTAK güncelleme kaynağı

Bu depo yalnızca **imzalı** MISTAK güncelleme dosyalarını barındırır.
Kaynak kodu ayrı, özel bir depodadır.

- `guncelleme.json` — ECDSA P-256 ile imzalanmış sürüm bildirimi
- `Mistak.exe` — yeni sürüm (SHA-256 özeti bildirimde doğrulanır)

Uygulama güncellemeyi şu adresten okur:

```
https://github.com/AirusFire/mistak-updates/releases/latest/download/
```

Dosyalar elle de indirilebilir. Uygulama, imza ve SHA-256 doğrulaması
geçmeden hiçbir dosyayı değiştirmez; bu depodaki bir dosyanın değiştirilmesi
güncellemeyi geçersiz kılar.
