# Brave ve Tor

(†) Genel bilgi veya yorum; bu çalışmada kaynaktan doğrulanmadı.

## Brave'i kim yaptı?

**Brave Software, Inc.**, özel ve kâr amacı güden (†) bir ABD şirketi. 2015'te kuruldu [B1]. Resmi blogunda San Francisco adresi var [B2]. Kurucuları:

- **Brendan Eich:** JavaScript'in yaratıcısı, eski Mozilla CEO'su [B1]. Mozilla kurucu ortağı; CEO'luğu 2014'te kısa sürdü (†).
- **Brian Bondy:** Eski Mozilla geliştiricisi [B1].

Brave, The Tor Project'e bağlı değildir (†). Chromium tabanlıdır (†). Tor özelliği 28 Haziran 2018'de "Private Tabs with Tor" adıyla beta olarak duyuruldu [B2].

## Çıkarı ne?

- **Farklılaşma, kullanıcı çekme, düşük altyapı maliyeti:** yorum (†). Trafiği Tor röleleri taşır; Brave 2018'de kendisinin de röle çalıştırdığını yazdı [B2]. Bugün sürüp sürmediği doğrulanmadı.
- **Gelir:** 2017'de BAT token satışıyla yaklaşık 35 milyon dolar toplandı [B1]. Reklamlar, sponsorlu görseller, Brave Search, VPN ve abonelikler (†).

## Dikkat edilecekler

- **Tor Browser'ın yerini tutmaz:** Brave 2018'de sızdırmaz gizlilik gerekenlere Tor Browser'ı önerdi [B2]. Tor Browser parmak izine karşı sertleştirilmiştir (†).
- **2020 yönlendirme olayı:** Bazı kripto adreslerine ortaklık kodu eklendi; Eich bunu hata olarak niteledi ve isteğe bağlı yapılacağını söyledi [B1]. Tor ile ilgili değildir.

# 2021 DNS sızıntısı (CVE-2021-21323): ne açığa çıktı?

**Kısa cevap:** "Bütün onion'lar" değil. Etkilenen kullanıcının **o dönemde ziyaret ettiği adların** bir kısmı, kullanıcının **DNS sağlayıcısına** gitti. Site içeriği ve sitelerin sahipleri bu hatayla açığa çıkmadı.

| Alan | Bilgi | Kaynak |
|---|---|---|
| Etkilenen sürümler | 1.17.73 – 1.20.103 (masaüstü) | [B3] |
| Başlangıç | 1.17.73: 20 Kasım 2020 | [B4] |
| Kararlı düzeltme | 1.20.108: 19 Şubat 2021 | [B4] |
| Süre | yaklaşık 91 gün (iki tarih arası; güncellemeyenlerde daha uzun) | hesap |
| Sebep | CNAME reklam engelleme, Tor vekilini atlayan ayrı DNS sorgusu yapıyordu | [B3] |
| Koşul | Reklam engelleme açık olan Tor pencereleri | [B3] |
| Bildirim | GitHub kaydı 12 Ocak 2021 (HackerOne üzerinden) | [B5] |
| Önem | Brave: yüksek; CVSS 3.1: GitHub 4,3, NVD 5,3 | [B3] [B6] |

## Soru soru

### Ondan önceki onion'ların hepsi mi açığa çıktı?

**Hayır.**
- Hata bir onion listesi veya veritabanı yayımlamadı. Yalnızca gerçekten yapılan sorgular sızdı.
- 1.17.73 öncesi ziyaretler **bu** hatadan etkilenmez. Brave, GitHub kaydında sebebin bir gerileme (regression) olduğunu, daha eski bir sorun olmadığını yazdı [B5]. Aynı kayıt, eski Muon döneminden benzer bir soruna değinir ve o dönemde düzelip düzelmediğini belirsiz bırakır.
- Bu hata yalnızca Brave'deydi; Tor ağı ve Tor Browser kırılmadı.
- Normal sitelerin alan adları da sızabilirdi: duyuru `.onion` ayrımı yapmaz, "Tor pencerelerinden DNS istekleri" der [B3]; düzeltme normal bir siteyle test edildi [B5].

### Sitelerin içindekiler açığa çıktı mı?

**Hayır.** DNS sorgusu yalnızca alan adını taşır (`ornek.onion`). Sayfa yolu, içerik, parola, form ve mesajlar sorguda bulunmaz (protokolden çıkarım). Sayfa trafiği Tor üzerinden gitmeye devam etti; CNAME özelliği dışındaki DNS istekleri de Tor'dan gidiyordu [B3].

### Sitelerin kime ait olduğu açığa çıktı mı?

**Hayır.** Onion adı, sunucunun açık anahtarından türetilir [B7]; sorguda sunucunun IP'si, yeri veya sahibinin adı yoktur. `.onion` normal DNS'te kayıtlı olmadığından sorgunun yanıtı da bunu vermez.

### Peki ne açığa çıktı?

**Ziyaretçi.** RFC 7686 bunu "istemcinin Tor ile belirli bir servise ulaşmaya çalıştığının ifşası" olarak tanımlar ve kötü niyetli çözümleyicilerin bunu kaydedebileceğini söyler [B7].

| Bilgi | Sızdı mı? | Kim görebilirdi? |
|---|---|---|
| Ziyaret edilen alan adı | Evet | DNS sağlayıcısı |
| Ziyaretçinin gerçek IP'si | Evet (sorgunun kaynağı) (†) | DNS sağlayıcısı |
| Sorgu zamanı | Evet (†) | DNS sağlayıcısı |
| Abone kimliği | Dolaylı | İnternet sağlayıcısı IP'yi aboneye bağlayabilir (†) |
| Sayfa yolu, içerik, parola | Hayır | – |
| Onion sunucusunun IP'si, sahibi | Hayır | – |
| Başkalarının ziyaretleri | Hayır | – |

- **Kim görür?** Cihazda tanımlı DNS sunucusu; BleepingComputer'ın testinde bu 8.8.8.8'di [B8]. Şifresiz DNS'te yoldaki ağ da görebilir (†). DoH yalnızca yoldan gizler, sağlayıcıdan gizlemez (†).
- **Gizli adresler:** Halka açık olmayan bir onion adı sorguyla DNS sağlayıcısına öğretilmiş olur. Bu adın varlığını açığa çıkarır, içeriğini ya da sahibini değil. (çıkarım)
- **Kullanıldı mı?** İncelenen kaynaklarda kötüye kullanım, toplanan kayıt veya etkilenen kullanıcı sayısı yok. Bu, hiç kayıt tutulmadığını kanıtlamaz.
- **Geri alınamaz:** Düzeltme yeni sızıntıyı durdurur; DNS sağlayıcısının tutmuş olabileceği eski kayıtları silmez. (çıkarım)

## Kaynaklar

| Etiket | Kaynak | Not |
|---|---|---|
| B1 | https://en.wikipedia.org/wiki/Brave_(web_browser) | İkincil; kısmen özet üzerinden |
| B2 | https://brave.com/blog/tor-tabs-beta/ | Birincil, 28 Haziran 2018; okundu |
| B3 | https://github.com/brave/brave-browser/security/advisories/GHSA-mqjf-9x5g-2rv6 | Birincil; okundu |
| B4 | https://github.com/brave/brave-browser/releases (v1.17.73, v1.20.108) | Birincil; API'den okundu |
| B5 | https://github.com/brave/brave-browser/issues/13527 | Birincil; okundu |
| B6 | https://nvd.nist.gov/vuln/detail/CVE-2021-21323 | Birincil; API'den okundu |
| B7 | https://www.rfc-editor.org/rfc/rfc7686.txt | Birincil; güvenlik bölümü okundu |
| B8 | https://www.bleepingcomputer.com/news/security/brave-privacy-bug-exposes-tor-onion-urls-to-your-dns-provider/ | 19 Şubat 2021; okundu |

Okunamayanlar: ZDNet, The Verge, Brave destek sayfası, HackerOne 1077022.
