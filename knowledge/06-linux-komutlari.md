# Kali/Linux'ta Tor komutları

Görsel ve kopyalanabilir komutlar: [tor-komut-infografik.html](tor-komut-infografik.html). Sayfa komut çalıştırmaz.

## Hazırlık

`debian-tor` grubuna girilir (`sudo usermod -aG debian-tor "$USER"`, sonra oturum yenilenir) ve şu fonksiyon tanımlanır:

```sh
TOR_COOKIE=${TOR_COOKIE:-/run/tor/control.authcookie}
TOR_CTRL=${TOR_CTRL:-TCP:127.0.0.1:9051}
torctl() {
  { printf 'AUTHENTICATE %s\r\n' "$(xxd -p -c 64 "$TOR_COOKIE")"
    printf '%s\r\n' "$@" QUIT
  } | socat -t 10 - "$TOR_CTRL" | tr -d '\r'
}
```

Grup üyeliği Tor'u yönetme yetkisi verir; kontrol portu dışarı açılmamalı.

## Komutlar

| Amaç | Komut | Guard |
|---|---|---|
| Durum | `torctl 'GETINFO status/bootstrap-phase'` | Aynı |
| Devreler | `torctl 'GETINFO circuit-status'` | Aynı |
| Guard'lar | `torctl 'GETINFO entry-guards'` | Aynı |
| Tüm röleler | `torctl 'GETINFO ns/all'` | Aynı |
| Yeni devreler | `torctl 'SIGNAL NEWNYM'` | Aynı |
| İstek başına devre | `curl --proxy "socks5h://is$RANDOM:x@127.0.0.1:9050" URL` | Aynı |
| Devre kur / kapat | `torctl 'EXTENDCIRCUIT 0'` / `torctl 'CLOSECIRCUIT 15'` | Aynı |
| Yeniden başlat | `sudo systemctl restart tor@default` | Genelde aynı |
| Guard'ları yenile | `torctl DROPGUARDS` | **Değişir, anonimliği azaltabilir** |
| Çıkış ülkesi | `torctl 'SETCONF ExitNodes={de}'` | Aynı |
| Varsayılana dön | `torctl 'RESETCONF ExitNodes'` | Aynı |

## Testte görülenler (2026-11-30, Tor 0.4.9.11)

Ayrı, geçici bir Tor örneğinde denendi; sistem servisine dokunulmadı.

- Uzlaşıda 9454 röle: 5096 Guard, 2689 Exit bayraklı (bir röle ikisini de taşıyabilir).
- NEWNYM art arda istenince: `Rate limiting NEWNYM request: delaying by 10 second(s)`.
- Farklı SOCKS kullanıcı adıyla farklı çıkış IP'si geldi.
- `ExitNodes={de}` ile çıkış IP'si GeoIP'de `de` çıktı.
- `DROPGUARDS` sonrası guard listesi değişti.
- Devreler `CONFLUX_LINKED` göründü: aynı exit'e iki farklı guard üzerinden iki bacak.

`man tor` [K9]: `StrictNodes` yalnızca `ExcludeNodes` için geçerlidir, `ExitNodes` için değil.

Denenmeyenler: `sudo` isteyen komutlar, `nyx` (kurulu değil), `newgrp`.
