<h1 align="center">Okuma Salonu</h1>
<p align="center"><em>bir okuma kütüphanesi</em></p>

<p align="center">
  Tarayıcıda içinde dolaştığınız 3D bir kütüphane salonu. Yıllık okuma hedefinizi girin,
  Okuma Salonu rafta o kadar yer ayırsın. Okuduğunuz her kitap kendi sırtıyla rafa yerleşir.
</p>

<p align="center"><strong><a href="https://klcumut95-rgb.github.io/Okuma-Salonu/">▶ Hemen deneyin: klcumut95-rgb.github.io/Okuma-Salonu</a></strong></p>

<p align="center">
  <img src="docs/giris.jpg" alt="Mum ışığında iki katlı kütüphane salonu ve okuma hedefi paneli" width="100%">
</p>

<p align="center">
  <img alt="three.js" src="https://img.shields.io/badge/three.js-0.147-black?logo=three.js">
  <img alt="Tek dosya" src="https://img.shields.io/badge/kurulum-gerekmez-8a6d3b">
  <img alt="Sunucu yok" src="https://img.shields.io/badge/sunucu-yok-2f6b4f">
  <img alt="Lisans MIT" src="https://img.shields.io/badge/lisans-MIT-c9a45c">
</p>

---

## Neler yapabilirsiniz?

- **Rafınızı ayırın.** Bu yıl kaç kitap okumak istediğinizi yazın (1–120). Kamera salonda rafınıza
  iner ve numaralı, boş ciltler tek tek yerine kayar.
- **Bir cildi raftan çekin.** Bir cilde tıklayınca raftan öne çıkar ve bir katalog fişi açılır:
  başlık, yazar, başlama ve bitirme tarihi, sayfa sayısı, durum, tür, puan ve altını çizdiğiniz bir satır.
- **Kitap arayın.** Başlığı yazmaya başlayın: yaklaşık 120 kitaplık yerleşik katalog (Türk ve dünya klasikleri)
  anında öneri verir, internet varsa [Open Library](https://openlibrary.org) sonuçları ve gerçek kapaklar da gelir.
  Kendi kapak fotoğrafınızı da yükleyebilirsiniz.
- **Rafın dolmasını izleyin.** Kaydettiğiniz kitap kendi etrafında döner ve kapağının renginde, adı yazılı
  bir sırt olarak yerine geri girer. Köşedeki sayaç hedefinizi takip eder.
- **Etrafa bakın.** Geniş görünüme geçip sürükleyerek salonu gezin; akşam lamba ışığı ile gün ışığı
  arasında geçiş yapın.

<table>
  <tr>
    <td width="50%"><img src="docs/raf.jpg" alt="Bir kitabı rafa kaldırılmış, on bir yeri boş raf"></td>
    <td width="50%"><img src="docs/katalog-fisi.jpg" alt="Katalog fişi"></td>
  </tr>
  <tr>
    <td align="center"><sub>Rafınız: bir kitap kaldırıldı, on bir yer kaldı</sub></td>
    <td align="center"><sub>Katalog fişi</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/genis-gorunum.jpg" alt="Gün ışığında salonun geniş görünümü"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Gün ışığında geniş görünüm</sub></td>
  </tr>
</table>

## Nasıl çalıştırılır?

Kurulum yok, derleme yok: uygulamanın tamamı tek bir `index.html` dosyası.

- **Bilgisayarınızda:** `index.html` dosyasına çift tıklayın, tarayıcıda açılır.
  three.js ve yazı tipleri internetten yüklendiği için ilk açılışta internet bağlantısı gerekir.
- **İnternette yayınlamak için (GitHub Pages):** Bu depoyu fork'layın, *Settings → Pages* bölümünde
  kaynak olarak `main` dalını ve `/ (root)` klasörünü seçin. Birkaç dakika içinde
  `https://<kullanıcı-adınız>.github.io/okuma-salonu/` adresinde açılır.
  Netlify, Vercel ya da herhangi bir statik barındırma da olur.

## Nasıl yapıldı?

| Bölüm | İçerik |
| --- | --- |
| 3D salon | three.js ile raflar, galeri korkuluğu, mermer zemin, okuma masası, yeşil abajurlu lamba, aplikler, pencereden giren ışık hüzmeleri ve havada süzülen toz |
| Dokular | Ahşap damarı, sıva, mermer, kitap sırtları ve pirinç levha kodla, `canvas` üzerine çiziliyor; depoda ekran görüntüleri dışında görsel yok |
| Dekoratif kitaplar | Binlerce kitap tek bir `InstancedMesh` ile çiziliyor, böylece salon akıcı kalıyor |
| Sırt renkleri | Kapak görselinin ortalama renginden hesaplanıyor |
| Katalog | Yerleşik katalog dosyanın içinde; Open Library araması anahtar gerektirmiyor |

## Verileriniz

Hesap ve sunucu yok. Hedefiniz ve kitaplarınız tarayıcınızın `localStorage` alanında
(`okuma-salonu-v1` anahtarıyla) saklanır, yani yalnızca sizin cihazınızda kalır. Site verilerini temizlerseniz
ya da başka bir tarayıcı veya cihazda açarsanız raf boş başlar.

## Teşekkürler

- Fikir: [Folio — a reading library](https://github.com/GuldenizBektas/folio-digital-library) (MIT lisanslı).
  Okuma Salonu bu projeden esinlenerek, Türkçe olarak sıfırdan yazıldı.
- Kitap verisi ve kapaklar: [Open Library](https://openlibrary.org), Internet Archive'ın bir projesi.
- Yazı tipleri: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) ve
  [Lora](https://fonts.google.com/specimen/Lora), Google Fonts üzerinden.
- 3D: [three.js](https://threejs.org).

## Lisans

[MIT](LICENSE). Kullanın, değiştirin, kendi kütüphanenizi kurun; yalnızca telif notunu koruyun.

---

**English:** Okuma Salonu is a Turkish-language 3D reading library that runs in the browser from a single
`index.html`. Set a yearly reading goal, file each book you read on your own shelf as a coloured spine,
and look around a candlelit hall. No build step, no server; data stays in your browser's `localStorage`. MIT licensed.
