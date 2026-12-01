# Ağı kim işletiyor?

Yazılımı The Tor Project geliştirir; röleleri gönüllüler ve bağımsız kuruluşlar çalıştırır.

## Röle dernekleri

Tor Project'in topluluk sayfasında listelenenlerden örnekler [K7]. Sayfanın sürümleri farklı olduğundan güncel durumlar değişmiş olabilir.

| Kuruluş | Ülke |
|---|---|
| Zwiebelfreunde e.V. (Torservers.net'in Almanya'daki kurucu üyesi) | Almanya |
| Nos oignons | Fransa |
| Emerald Onion | ABD |
| Hart voor Internetvrijheid | Hollanda |
| Coldhak | Kanada |
| Foundation for Applied Privacy | Avusturya |
| Frënn vun der Ënn (pasif olarak işaretli) | Lüksemburg |

Torservers.net tek bir işletmeci değil, kendi altyapılarına sahip kuruluşların çatı projesidir.

## Dizin otoriteleri (directory authorities)

Ağın uzlaşısını (consensus) saat başı oylayan, adresleri Tor kaynak koduna (`src/app/config/auth_dirs.inc`) gömülü 9 sunucu [K3b] [K8] [K12] [K13]:

`moria1`, `tor26`, `dizum`, `gabelmoo`, `dannenberg`, `maatuska`, `longclaw`, `faravahar`, `sekhmet`

`Serge` ayrıdır: köprü otoritesidir (`bridge`), uzlaşı oylamasına katılmaz [K8] [K12].

Kasım 2026 değişikliği: 2017'de devreye alınan `bastet` [K18], olası bir ele geçirilme şüphesi nedeniyle 8 Kasım 2026'da varsayılan listeden çıkarıldı [K14]; aynı ağ adresi üzerinde yeniden kurulan `sekhmet` 17 Kasım 2026'da listeye eklendi [K12] [K15].

### Otorite işletmecileri

Tor Project, dizin otoritelerini ağ çeşitliliği ve güvenliği için uzun süredir tanınan, ayrı bireylere ve bağımsız kuruluşlara dağıtır [K18]. Aşağıdaki liste `auth_dirs.inc` [K12], Tor Onionoo verisi [K16] ve Tor Project'in resmi kişi/blog kayıtlarından derlenmiştir (1 Aralık 2026 itibarıyla; güvenlik ve gizlilik kuralı gereği IP adresleri ve e-posta adresleri tabloya eklenmemiştir):

| Otorite | Rol | İşletmeci / Kuruluş | Ülke / Ağ (AS) | Kaynak |
|---|---|---|---|---|
| `moria1` | Uzlaşı | Roger Dingledine (`arma`) | ABD — Massachusetts Institute of Technology | [K12] [K16] [K17] |
| `tor26` | Uzlaşı | Peter Palfrader | Avusturya — conova communications GmbH | [K12] [K16] [K17] |
| `dizum` | Uzlaşı | Alex de Joode | Hollanda — SABOTAGE LLC | [K12] [K16] [K19] |
| `gabelmoo` | Uzlaşı | Sebastian Hahn | Almanya — Verein zur Förderung eines Deutschen Forschungsnetzes e.V. (DFN) | [K12] [K16] [K17] |
| `dannenberg` | Uzlaşı | Andreas Lehner | Almanya — Chaos Computer Club e.V. | [K12] [K16] [K17] |
| `maatuska` | Uzlaşı | Linus Nordberg | İsveç — Verkligen Data AB | [K12] [K16] [K20] |
| `longclaw` | Uzlaşı | Riseup Networks | Kanada — Koumbit | [K12] [K16] |
| `faravahar` | Uzlaşı | Sina Rabbani | ABD — Hurricane Electric LLC | [K12] [K16] [K21] |
| `sekhmet` | Uzlaşı | Stefani Banerian (`stefani`) | ABD — Riseup Networks | [K12] [K15] [K16] [K18] |
| `Serge` | Köprü otoritesi | George / Tor BSD Diversity Project (NYCBUG) | ABD — NYI | [K12] [K16] [K22] |
