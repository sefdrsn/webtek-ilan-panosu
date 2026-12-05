# Staj ve İş İlanı Panosu

**Ad Soyad:** Nurettin Sefa Dursun
**Site:** https://sefdrsn.github.io/webtek-ilan-panosu/

## Adımlar

- **Adım 0:** `webtek-ilan-panosu` adında herkese açık bir GitHub deposu oluşturdum, temel bir `index.html` dosyası ekleyip GitHub Pages üzerinden siteyi yayına aldım.
- **Adım 1:** Sayfa iskeletini `header`, `main`, `section` ve `footer` gibi anlamsal HTML5 etiketleriyle kurdum; ilanların listeleneceği alanları hazırladım.
- **Adım 2:** İletişim bilgileri, alan seçimi ve onay kutusu içeren başvuru formunu oluşturup `form.js` ile sayfa yenilenmeden doğrulama ve bildirim verecek şekilde ayarladım.
- **Adım 3:** `stil.css` dosyasında `:root` üzerinde öğrenci numaramdan hesapladığım renk tonunu (`--ton: 39`) ve ana tema değişkenlerini tanımlayarak sayfa görünümünü şekillendirdim.
- **Adım 4:** CSS Grid ve medya sorguları kullanarak ilan kartlarının mobil cihazlarda tek sütun, geniş ekranlarda ise çok sütunlu olarak duyarlı dizilmesini sağladım.
- **Adım 5:** `app.js` içindeki eksik kısımları tamamlayıp `fetch` ile `ilanlar.json` verisini sayfaya çektim ve veri dosyasına iki yeni hayali ilan ekledim.
- **Adım 6:** İlanları alana göre filtreleyen seçim kutusunu ve pozisyon ya da firma adına göre anlık arama yapan metin kutusunu birlikte çalışacak şekilde kodladım.
- **Adım 7:** Kartlara ekleme/çıkarma düğmeleri ekleyerek seçilen ilanların `localStorage` üzerinde kalıcı olarak tutulmasını ve üst bölümdeki sayacın güncellenmesini sağladım.
- **Adım 8:** Veri çekme işlemini `veri.js` modülüne taşıyıp `export`/`import` yapısını kurdum ve `index.html` üzerindeki betik etiketini `type="module"` olarak güncelledim.

## Yapay zekâ kullanımı

Ödev sürecinde düzenli ifade (regex) desenlerinin kontrolü, ES modüllerinin kapsam yapısı ve Git/README dokümantasyonunun düzenlenmesi aşamalarında fikir almak ve kod mantığını doğrulamak amacıyla yapay zekâdan yararlandım. Önerilen çözümleri inceleyip kendi projeme uyarlayarak kullandım.
