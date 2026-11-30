<div align="center">

# tor-network

Tor'u anlamak için kaynaklı, Türkçe bir bilgi tabanı ve hareketli infografikler:<br>
kim yapıyor, rota nasıl değişiyor, kim neyi görüyor, hangi açıklar neyi sızdırdı?

[![PR'lara açık](https://img.shields.io/badge/PR'lara-a%C3%A7%C4%B1k-brightgreen?style=for-the-badge)](#katkıda-bulunun)
[![İçerik](https://img.shields.io/badge/not-9-257de0?style=for-the-badge)](knowledge/)
[![İnfografik](https://img.shields.io/badge/infografik-4-7a3fb5?style=for-the-badge)](#infografikler)
[![Lisans](https://img.shields.io/badge/lisans-MIT-blue?style=for-the-badge)](LICENSE)

**[Notlar](#notlar) · [İnfografikler](#infografikler) · [Katkıda bulunun](#katkıda-bulunun) · [Kaynaklar](knowledge/kaynaklar.md)**

</div>

## Kısaca

| Soru | Cevap | Ayrıntı |
|:--|:--|:--|
| **Tor kime bağlı?** | ABD'de kayıtlı, kâr amacı gütmeyen The Tor Project, Inc. Ağ ise tek bir kuruluşa ait değil. | [01](knowledge/01-kurulus.md) · [04](knowledge/04-agi-kim-isletiyor.md) |
| **Kaç katman var?** | Normal bir sitede 3 röle, 3 şifreleme katmanı. Site yalnızca Exit IP'sini görür. | [05](knowledge/05-devre-ve-gorunurluk.md) |
| **Rota ne zaman değişir?** | Devre ilk kullanımından 10 dakika sonra yeni bağlantılara kapanır. Guard uzun süre sabittir. | [05](knowledge/05-devre-ve-gorunurluk.md) |
| **Açıklar neyi gösterdi?** | Listelenen 139 CVE'den 54'ü bir gözlemciye bilgi veya avantaj sağladı ya da sağlayabilirdi. | [08](knowledge/08-tor-cve-listesi.md) · [09](knowledge/09-cve-kim-neyi-gordu.md) |

## İnfografikler

Tek dosyalık HTML'lerdir; kurulum ve internet gerektirmez. GitHub HTML'i kod olarak gösterir, bu yüzden repoyu indirip tarayıcıda açın.

<table>
<tr>
<td width="50%"><a href="knowledge/tor-devre-infografik.html"><img src="docs/media/devre.png" alt="Tor devresi infografiği: paket rölelerden geçerken katmanlar soyulur"></a><br><b>Tor devresi</b><br>Katmanlar, rota değişimi, kim neyi görür</td>
<td width="50%"><a href="knowledge/tor-komut-infografik.html"><img src="docs/media/komut.png" alt="Linux Tor komutları infografiği: komut seçimi ve etkisi"></a><br><b>Kali/Linux komutları</b><br>Devre, guard ve röleleri görüntüleme, yenileme</td>
</tr>
<tr>
<td><a href="knowledge/tor-cve-infografik.html"><img src="docs/media/cve.png" alt="CVE infografiği: önem kutuları ve tür kartları"></a><br><b>CVE'ler</b><br>139 kayıt, önem sırası, arama ve süzgeçler</td>
<td><a href="knowledge/tor-cve-kim-neyi-gordu.html"><img src="docs/media/kim-neyi-gordu.png" alt="Gözlemci ve açık seçimi infografiği"></a><br><b>Kim neyi gördü?</b><br>Hangi açık, hangi gözlemciye ne gösterdi</td>
</tr>
</table>

```bash
git clone https://github.com/keyvanarasteh/tor-network
cd tor-network
xdg-open knowledge/tor-devre-infografik.html   # macOS: open
```

## Notlar

| # | Not | Konu |
|:--|:--|:--|
| 01 | [Kuruluş](knowledge/01-kurulus.md) | Hukuki yapı, yönetim, Tails birleşmesi |
| 02 | [Tarihçe](knowledge/02-tarihce.md) | NRL, EFF ve bugünkü yapı |
| 03 | [Finansman](knowledge/03-finansman.md) | Gelir, fon verenler, ABD hükümetinin payı |
| 04 | [Ağı kim işletiyor](knowledge/04-agi-kim-isletiyor.md) | Röle dernekleri, dizin otoriteleri |
| 05 | [Devre ve görünürlük](knowledge/05-devre-ve-gorunurluk.md) | Katmanlar, süreler, kim neyi görür |
| 06 | [Linux komutları](knowledge/06-linux-komutlari.md) | Kontrol portu ile devre ve guard yönetimi |
| 07 | [Brave ve Tor](knowledge/07-brave-ve-tor.md) | Brave'in çıkarı, 2021 DNS sızıntısı |
| 08 | [CVE listesi](knowledge/08-tor-cve-listesi.md) | 139 CVE ve CVE'si bulunamayan 45 TROVE |
| 09 | [CVE'ler kime ne gösterdi](knowledge/09-cve-kim-neyi-gordu.md) | Gözlemciye göre sızan bilgiler |

> **Bilgi nasıl işaretleniyor?** Kaynaklar etiketle (`[K1]` gibi), doğrulanmamış bilgiler **(†)** ile gösterilir. Arama özetinden alınanlar ve okunamayan kaynaklar ayrıca belirtilir. Son kontrol: 30 Kasım 2026.

## Katkıda bulunun

**Bu proje, [os-lab](https://github.com/keyvanarasteh/os-lab) gibi katkıcılara açıktır.** Issue ve pull request'ler memnuniyetle karşılanır. Kod yazmanız şart değil: kaynak bulmak, hata düzeltmek, çeviri ve tasarım da katkıdır.

### Nereden başlayabilirsiniz?

| Alan | Yapılacak | Zorluk |
|:--|:--|:--|
| Kaynak | (†) işaretli bir bilgiyi birincil kaynakla doğrulamak | Kolay |
| Kaynak | Resmi kişi, yönetim kurulu ve sponsor sayfalarını kontrol etmek | Kolay |
| Araştırma | Dizin otoritelerini kimlerin işlettiğini kaynaklı yazmak | Orta |
| Araştırma | Haziran 2025'te biten mali yılın fon dağılımını eklemek | Orta |
| Güvenlik | 45 TROVE'u resmi TROVE listesi ve CVE'lerle eşleştirmek | Orta |
| Güvenlik | CVE'lerin tür, önem ve gözlemci eşleştirmesini gözden geçirmek | Orta |
| Çeviri | Notları ve infografikleri İngilizceye çevirmek | Orta |
| Tasarım | Erişilebilirlik, açık tema ve mobil görünüm iyileştirmeleri | Orta |

### Nasıl?

1. Büyük bir değişiklik için önce [issue açın](https://github.com/keyvanarasteh/tor-network/issues/new).
2. Repoyu fork'layın ve dal açın:
   ```bash
   git clone https://github.com/<kullanici-adiniz>/tor-network
   cd tor-network
   git switch -c docs/kisa-aciklama      # veya fix/…, feat/…
   ```
3. Tek bir konuya odaklanan bir pull request gönderin. Ne değiştiğini ve kaynağını yazın.

### Kurallar

- **Kaynaksız iddia eklemeyin.** Birincil kaynağı tercih edin; doğrulayamadığınızı (†) ile işaretleyin.
- **Kullanım kanıtı ile olasılığı ayırın.** "Mümkündü", "sahada kullanıldı" demek değildir.
- **Kişisel veri ve sır eklemeyin:** IP, günlük, çerez, anahtar veya ekran görüntüsündeki kişisel bilgiler dahil.
- **Çalışır exploit, zararlı örnek veya yasa dışı içerik bağlantısı eklemeyin.**
- **İnfografikler** tek HTML dosyası kalsın, dış bağımlılık içermesin ve `prefers-reduced-motion` ayarına uysun.
- Saygılı olun.

## Sorumlu kullanım

İçerik eğitim ve savunma amaçlıdır. Komutları yalnızca kendi sisteminizde veya yazılı izniniz olan sistemlerde kullanın. Bu proje The Tor Project ile bağlantılı değildir.

## Lisans

[MIT](LICENSE). Gönderdiğiniz katkılar da aynı lisansla yayımlanır.
