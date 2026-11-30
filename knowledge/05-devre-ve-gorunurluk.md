# Devre (circuit), rota değişimi ve görünürlük

Görsel anlatım: [tor-devre-infografik.html](tor-devre-infografik.html) (tarayıcıda açın, internet gerekmez).

## Kaç katman, kaç IP?

```
Siz → Guard (giriş) → Middle (orta) → Exit (çıkış) → Site
```

- Normal bir sitede **3 röle, 3 Tor şifreleme katmanı** vardır. Her röle bir katmanı açar.
- Güncel Tor, **Conflux** ile aynı exit'e iki guard üzerinden iki yol kurabilir (testte görüldü, bkz. [06](06-linux-komutlari.md)). Her yol yine 3 röledir.
- Sizin IP'niz değişmez. Site yalnızca **exit rölesinin IP'sini** görür.
- `.onion` adreslerinde exit yoktur; iki taraf ortada bir rölede buluşur, yol genelde 6 atlamadır. (†)

## Rota ne zaman değişir?

Rotayı merkezi bir sunucu vermez. Röle listesi dizin otoritelerinden gelir, seçimi **Tor istemcisi** yapar. Değişim hem otomatik hem manueldir.

| Parça | Otomatik davranış | Kaynak |
|---|---|---|
| Guard | Uzun süre sabit; kabaca 2-3 ay (eski öneri metni, ağ parametreleriyle değişebilir). Erişilmez olursa daha erken | [K9] [K10] |
| Middle + Exit | Her yeni devrede yeniden seçilir | [K9] |
| Devre | İlk kullanımından 10 dakika sonra yeni bağlantı kabul etmez (`MaxCircuitDirtiness`) | [K9] |
| Kontrol | Yeni devre gerekir mi diye 30 saniyede bir bakılır (`NewCircuitPeriod`) | [K9] |

- Açık bağlantı taşınmaz: uzun indirme 10 dakikayı geçse de aynı devrede sürer.
- Tor Browser her site için ayrı devre kullanır (†). `KeepAliveIsolateSOCKSAuth` olan portta devre, son bağlantıdan sonra 10 dakika daha yaşar [K9]; site kullanıldıkça süre uzar.
- Guard bilerek sabittir: sık değiştirmek, kötü niyetli bir guard'a denk gelme olasılığını artırır [K9].
- Aynı /16 bloğundan iki röle aynı devreye konmaz (`EnforceDistinctSubnets`) [K9].

### Manuel değişim (†)

| İşlem | Etki |
|---|---|
| New Tor circuit for this site | Yalnızca o sitenin devresi yenilenir; guard genelde aynı kalır |
| New Identity | Oturum temizlenir, sekmeler kapanır, yeni devreler kurulur; guard genelde aynı kalır |
| `SIGNAL NEWNYM` (kontrol portu) | Yeni bağlantılar yeni devre kullanır; farklı exit IP'si garanti değildir |

## Kim neyi görür?

| Kim | Sizin IP'niz | Hedef site | İçerik |
|---|---|---|---|
| Siz | Evet | Evet | Evet |
| İnternet sağlayıcınız (†) | Evet | Hayır | Hayır |
| Guard | Evet | Hayır | Hayır |
| Middle | Hayır (guard ve exit'i görür) | Hayır | Hayır |
| Exit | Hayır (middle'ı görür) | Evet | HTTP: evet, HTTPS: hayır (†) |
| Hedef site | Hayır (exit IP'sini görür) | Evet | Evet |
| Dizin otoriteleri (†) | Devreyi görmez | Hayır | Hayır |

Yalnızca ilk rölenin istemci IP'sini, yalnızca exit'in hedefi görmesi: [K11]. Tüm rotayı normalde tek başına yalnızca siz görürsünüz.

### İstisnalar

- **Trafik korelasyonu:** Giriş ve çıkış trafiğini birlikte izleyen biri zamanlamadan sizi hedefle eşleştirebilir [K11]. Tor tam koruma sağlamaz.
- **Tor kullandığınız:** Röle IP'leri açık olduğundan sağlayıcı fark edebilir; köprüler bunu zorlaştırır. (†)
- **Hesaba giriş:** Giriş yaparsanız site sizi tanır. (†)
- **HTTPS:** Exit içeriği göremez, ama hedef IP'yi ve genelde alan adını görür. (†)

(†) Genel bilgi; bu çalışmada ayrı bir kaynaktan doğrulanmadı.
