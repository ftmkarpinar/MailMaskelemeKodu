<!-- Animasyonlu üst banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=220&section=header&text=Mail%20Maskeleme%20Pro&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Gizlili%C4%9Finizi%20koruyarak%20payla%C5%9F%C4%B1n&descAlignY=58&descSize=18" alt="Mail Maskeleme Pro" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=7952B3&center=true&vCenter=true&width=600&lines=%F0%9F%9B%A1%EF%B8%8F+E-posta+adresinizi+maskeleyin;%E2%9A%A1+Toplu+maskeleme+deste%C4%9Fi;%F0%9F%93%B2+QR+kod+ile+payla%C5%9F%C4%B1m;%F0%9F%94%92+Taray%C4%B1c%C4%B1n%C4%B1zda+%C3%A7al%C4%B1%C5%9F%C4%B1r" alt="Özellikler animasyonu">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5.3">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="Vanilla JavaScript">
  <img src="https://img.shields.io/badge/Mobile-100%25-success?style=for-the-badge" alt="Mobile Friendly">
  <img src="https://img.shields.io/badge/Privacy-Client--Side-blueviolet?style=for-the-badge" alt="Client-Side Privacy">
</p>

<p align="center">
  <a href="#-proje-hakkında">Hakkında</a> •
  <a href="#-arayüz">Arayüz</a> •
  <a href="#-özellikler">Özellikler</a> •
  <a href="#-kurulum">Kurulum</a> •
  <a href="#-nasıl-kullanılır">Kullanım</a> •
  <a href="#-gizlilik-ve-veri-politikası">Gizlilik</a> •
  <a href="#-katkıda-bulunma">Katkı</a> •
  <a href="#-geliştirenler">Geliştirenler</a>
</p>

---

## 📖 Proje Hakkında

**Mail Maskeleme Pro**, e-posta adresinizi internette paylaşmanız gerektiğinde adresin belirli karakterlerini koruyup geri kalanını yıldız (`*`) ile gizleyen ücretsiz ve açık kaynaklı bir web uygulamasıdır. Web sitelerinde, forumlarda, yorum alanlarında veya ekran görüntülerinde adresinizin tamamını göstermek zorunda kalmazsınız.

| Orijinal E-posta | Maskelenmiş E-posta |
|---|---|
| `fatmakarpinar46@gmail.com` | `f************6@gmail.com` |
| `arslanengin3175@gmail.com` | `a*************5@gmail.com` |

> [!NOTE]
> Tüm maskeleme işlemleri tarayıcınızda gerçekleşir. E-posta adresleri herhangi bir uygulama sunucusuna gönderilmez.

---

## 🖥️ Arayüz

<p align="center">
  <img src="https://raw.githubusercontent.com/EnginArslan49/Mail-Maskeleme-Modu/main/arayuzler/001-Anasayfa%20Light%20(Ayd%C4%B1nl%C4%B1k%20Tema).png" alt="Anasayfa - Aydınlık Tema" width="90%">
  <br>
  <sub><b>Anasayfa – Aydınlık Tema</b></sub>
</p>

---

## ✨ Özellikler

### 🎯 E-posta Maskeleme

- **5 farklı maskeleme stili:**
  - İlk + son karakteri göster
  - İlk 2 + son 2 karakteri göster
  - Yalnızca domain bölümünü göster
  - Domain bölümünü gizle
  - Adresin tamamını gizle
- Tekli ve yüzlerce adresi kapsayan toplu işleme
- Virgül, noktalı virgül ve satır sonu ile ayrılmış giriş desteği
- `@` kontrolü, boş giriş ve kısa adres doğrulaması
- Anlaşılır hata mesajları ve yönlendirmeler

<details>
<summary><b>📱 Arayüz ve Kullanıcı Deneyimi</b></summary>
<br>

- **3 adımlı sihirbaz:** Mod → Giriş → Sonuç
- Mobil, tablet ve masaüstüne uyumlu Bootstrap 5.3 arayüzü
- Mobil cihazlar için offcanvas menü ve dokunmatik kontroller
- Karanlık/aydınlık tema (tercih `localStorage` üzerinde saklanır)
- Her adımda geri dönüş ve sonuç ekranında yeniden maskeleme
- Toast bildirimleri ve animasyonlu geçişler

</details>

<details>
<summary><b>📲 QR Kod İşlemleri</b></summary>
<br>

- Maskeli veya maskesiz adres için QR kod oluşturma
- Maskesiz ↔ Maskeli görünüm seçeneği
- Tekli ve toplu QR kod desteği
- PNG olarak tek tek veya toplu indirme

</details>

<details>
<summary><b>💾 Geçmiş ve Veri Yönetimi</b></summary>
<br>

- `localStorage` tabanlı işlem geçmişi (son 50 kayıt)
- Excel uyumlu, UTF-8 BOM destekli CSV dışa aktarma
- JSON dışa aktarma
- Kullanıcı onayıyla geçmişi temizleme
- Verilerin nerede saklandığını açıklayan bilgilendirme alanı

</details>

<details>
<summary><b>🔒 Güvenlik</b></summary>
<br>

- İstemci tarafında çalışan mimari
- Harici API gerektirmeyen maskeleme mantığı
- XSS riskini azaltmak için `escapeHtml` kullanımı
- Harici bağlantılarda `rel="noopener noreferrer"`

</details>

<details>
<summary><b>👨‍💻 Geliştirenler Menüsü</b></summary>
<br>

- Proje sahibi ve katkıda bulunan bilgileri
- GitHub, e-posta ve YouTube bağlantıları
- Harici bağlantıların yeni sekmede açılması

</details>

---

## 🚀 Kurulum

```bash
# 1. Depoyu klonlayın
git clone https://github.com/EnginArslan49/Mail-Maskeleme-Modu.git

# 2. Proje dizinine geçin
cd Mail-Maskeleme-Modu
```

**3.** `index.html` dosyasını güncel bir tarayıcıda (Chrome, Edge, Firefox vb.) açın.

> [!IMPORTANT]
> Bootstrap, ikonlar ve QR kod kütüphanesi CDN üzerinden yüklendiği için internet bağlantısı gerekir. Temel maskeleme işlemi harici bir sunucuya ihtiyaç duymaz.

---

## 🧭 Nasıl Kullanılır?

```mermaid
flowchart LR
    A([🎛️ Mod Seç]) --> B([✍️ E-posta Gir]) --> C([✅ Sonuç])
    C --> D[📋 Kopyala]
    C --> E[📲 QR İndir]
```

### 1️⃣ Tek E-posta Maskeleme

1. **Tek E-posta** kartını seçin.
2. E-posta adresinizi girin ve maskeleme stilini belirleyin.
3. **Maskele** butonuna tıklayın.
4. Sonucu kopyalayın veya QR kod olarak indirin.

### 2️⃣ Toplu E-posta Maskeleme

1. **Toplu** seçeneğini açın.
2. Adresleri satır satır, virgülle veya noktalı virgülle ayırarak yapıştırın.
3. **Hepsini Maskele** butonuna tıklayın.
4. Sonuçları kopyalayın veya QR kodlarını indirin.

### 3️⃣ QR Kod ile Paylaşım

1. Sağ üstteki menüden QR bölümüne gidin.
2. Maskesiz ↔ Maskeli kaydırıcısıyla görünümü seçin.
3. QR kodlarını tek tek veya **Tümünü İndir** ile PNG olarak kaydedin.

---

## 🛠️ Teknoloji Yığını

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,bootstrap,js,git,github" alt="Teknolojiler">
</p>

| Katman | Kullanılan Teknolojiler |
|---|---|
| HTML | HTML5, semantik HTML, Open Graph, SVG Favicon |
| CSS | Bootstrap 5.3, özel CSS, CSS değişkenleri, animasyonlar |
| JavaScript | Vanilla JavaScript (ES6+) |
| QR Kod | qrcodejs |
| Veri Saklama | localStorage |
| Dışa Aktarma | CSV, JSON |
| Arayüz | Responsive tasarım, Offcanvas, Toast |

---

## 📁 Proje Yapısı

```text
Mail-Maskeleme-Modu/
├── arayuzler/      # Arayüz görselleri
├── index.html      # Ana sayfa ve arayüz yapısı
├── style.css       # Özel stiller, temalar ve animasyonlar
├── app.js          # Maskeleme, QR kod, geçmiş ve uygulama mantığı
└── README.md       # Proje dokümantasyonu
```

---

## 🔐 Gizlilik ve Veri Politikası

| | İlke | Açıklama |
|:-:|---|---|
| ❌ | Uygulama sunucusu yok | Adresler uygulamanın sunucusuna gönderilmez |
| ❌ | Maskeleme API’si yok | İşlem harici bir API ile yapılmaz |
| ❌ | Takip sistemi yok | Analytics, takip pikseli veya reklam izleme kullanılmaz |
| ✅ | Yerel saklama | Geçmiş ve tema tercihi `localStorage` alanında tutulur |
| ✅ | Kontrol sizde | Veriler istediğiniz zaman silinebilir |

Kayıtlar yalnızca ilgili tarayıcıda saklanır; başka cihazlardan otomatik erişilemez. Silmek için menüdeki **Geçmişi Temizle** seçeneğini veya tarayıcınızın site verileri ayarlarını kullanın.

> [!WARNING]
> Maskeleme, kişisel verilerin görünürlüğünü azaltır; anonimlik veya mutlak güvenlik garantisi vermez. **Maskesiz** QR kod orijinal e-posta adresini içerebilir. Paylaşmadan önce QR kodun içeriğini kontrol edin.

---

## 🤝 Katkıda Bulunma

Katkılarınız memnuniyetle karşılanır.

```bash
# Depoyu fork'layıp klonladıktan sonra
git checkout -b ozellik/yeni-ozellik
git commit -m "feat: yeni özellik eklendi"
git push origin ozellik/yeni-ozellik
# Ardından GitHub üzerinden Pull Request açın
```

| Önek | Açıklama |
|---|---|
| `feat:` | Yeni özellik |
| `fix:` | Hata düzeltme |
| `docs:` | Dokümantasyon değişikliği |
| `style:` | Çalışma mantığını değiştirmeyen biçimlendirme |
| `refactor:` | Kod iyileştirme ve yeniden düzenleme |

Katkı göndermeden önce mevcut işlevlerin bozulmadığından emin olun.

---

## 👥 Geliştirenler

<table align="center">
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/ftmkarpinar"><img src="https://github.com/ftmkarpinar.png" width="100" alt="Fatma Karpınar"></a>
      <br><b>👑 Fatma KARPINAR</b>
      <br><sub>Proje Sahibi</sub>
      <br><a href="https://github.com/ftmkarpinar">@ftmkarpinar</a>
      <br><a href="mailto:ftmkarpinar46@gmail.com">ftmkarpinar46@gmail.com</a>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/EnginArslan49"><img src="https://github.com/EnginArslan49.png" width="100" alt="Engin Arslan"></a>
      <br><b>🛠️ Engin ARSLAN</b>
      <br><sub>Katkıda Bulunan</sub>
      <br><a href="https://github.com/EnginArslan49">@EnginArslan49</a>
      <br><a href="mailto:arslanengin3175@gmail.com">arslanengin3175@gmail.com</a>
      <br><a href="https://www.youtube.com/@ramkafe">▶️ @ramkafe</a>
    </td>
  </tr>
</table>

**Fatma Karpınar:** Orijinal maskeleme fikri ve temel `maskEmail()` fonksiyonu.

**Engin Arslan:** Arayüzün modernleştirilmesi, 3 adımlı sihirbaz, 5 maskeleme stili, tekli/toplu işleme, QR kod ve PNG indirme, geçmiş yönetimi, CSV/JSON dışa aktarma, Geliştirenler menüsü, SEO/AEO/GEO düzenlemeleri ve mobil uyumluluk iyileştirmeleri.

---

## 📄 Lisans

Bu proje [MIT Lisansı](https://opensource.org/licenses/MIT) altında yayımlanmıştır. Lisans koşullarına uyarak projeyi kullanabilir, inceleyebilir, değiştirebilir ve dağıtabilirsiniz.

---

## 🙏 Teşekkürler

- [Bootstrap](https://getbootstrap.com/) – Responsive arayüz altyapısı
- [Bootstrap Icons](https://icons.getbootstrap.com/) – İkon kütüphanesi
- [qrcodejs](https://github.com/davidshimjs/qrcodejs) – QR kod oluşturma
- [MDN Web Docs](https://developer.mozilla.org/) – Dokümantasyon
- Tüm açık kaynak yazılım topluluğu

---

<p align="center">
  ⭐ Projeyi beğendiyseniz yıldız vermeyi unutmayın!
  <br>
  <sub>Fatma Karpınar tarafından başlatılmış, Engin Arslan’ın katkılarıyla geliştirilmiştir.</sub>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" alt="" width="100%">
</p>
