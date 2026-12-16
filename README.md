<div align="center">

# KodDuck Presence Card

Anlık Discord durum, aktivite ve Spotify bilgisini dinamik SVG kartlara dönüştüren **KodDuck** servisi.

<br />

<a href="https://api.kodduck.com">
  <img src="https://api.kodduck.com/card/1027301058747310161?style=2" alt="KodDuck Presence Card" />
</a>

<br /><br />

`Node.js` · `Express` · `SVG & Base64` · `Nginx` · `PM2` · `Cloudflare`

</div>

---

## Hakkında

Bu depo, **KodDuck Presence Card** sisteminin kaynak kodlarını açmadan yalnızca **tanıtım ve canlı örnek** sunmak amacıyla hazırlanmış bir vitrin reposudur.

Servis; Discord üzerinden anlık kullanıcı durumu ve aktivite verilerini işleyip, dış platformlarda (özellikle GitHub profillerinde) kırılmadan görüntülenebilen dinamik SVG kartlar üretir.

---

## Öne Çıkan Özellikler

* **Canlı Durum ve Aktivite:** Çevrimiçi/Boşta/Rahatsız Etmeyin durumu, Spotify dinleme bilgisi ve oyun/uygulama aktiviteleri.
* **Kırılmayan Avatar Render:** Harici görsel engellerine takılmamak için avatarların sunucu tarafında Base64 olarak SVG içine gömülmesi ve önbelleklenmesi.
* **Çoklu Kart Stilleri:** Farklı yerleşim ve vurgu seçenekleri (`style=1`, `style=2`, `style=3`).
* **Üretim Altyapısı:** VDS üzerinde PM2 ile kesintisiz süreç yönetimi, Nginx ters vekil yönlendirmesi ve Cloudflare DNS/SSL katmanı.

---

## Stiller

| Stil | Açıklama | Örnek Kullanım |
| :--- | :--- | :--- |
| `style=1` | Geniş kart ve üst vurgu alanı | `?style=1` |
| `style=2` | Kompakt yatay görünüm | `?style=2` |
| `style=3` | Vurgu çerçeveli koyu tasarım | `?style=3` |

---

## Bağlantılar

* **API & Rehber:** [api.kodduck.com](https://api.kodduck.com)
* **KodDuck Platformu:** [kodduck.com](https://kodduck.com)
* **YouTube:** [@semihdev](https://youtube.com/@semihdev) · [@semoizm](https://youtube.com/@semoizm)

---

<div align="center">
  <sub><b>KodDuck</b> · Sadece tanıtım ve vitrin amaçlı depo</sub>
</div>
