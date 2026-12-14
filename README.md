# KampüsPaylaş — Üniversite Öğrencileri Arası Kitap ve Kutu Oyunu Paylaşım Panosu

Kapadokya Üniversitesi **MYE104 Yapay Zekâ Destekli Modern Yazılım Geliştirme** dersi Ödev 4 kapsamında **HTML, CSS, JavaScript**, **Supabase** ve **GitHub Pages** kullanılarak geliştirilmiş mobil uyumlu web uygulamasıdır[cite: 9, 10].

## Canlı Site Linki
* **GitHub Pages:** https://arslantasoluk38-netizen.github.io/mye104-supabase-web/

## Proje Ne Yapar?
* Öğrencilerin ellerindeki ders kitaplarını, romanları ve kutu oyunlarını takma ad, kategori ve teslim noktası bilgisiyle panoya eklemesini sağlar (`INSERT`).
* Supabase veritabanındaki güncel paylaşımları anlık olarak çekip kartlar hâlinde listeler (`SELECT`) ve toplam aktif paylaşım sayacını günceller.
* Masaüstü ekranlarda iki sütunlu, `390 px` mobil ekranlarda ise tek sütuna uyum sağlayan duyarlı (responsive) tasarıma sahiptir[cite: 9].

## Dosya Yapısı
* `index.html`: Uygulamanın arayüzü (HTML/CSS) ve Supabase istemci kodları (JavaScript).
* `supabase.sql`: `paylasimlar` tablosu, RLS politikaları ve `anon` rolü izin sorguları.
* `CONTEXT.md`: Projenin amacı, hedef kitlesi, bölümleri ve kapsam dışı kurallarını içeren bilgi dosyası.
* `prompts.md`: Kullanılan LLM bilgisi, geliştirme promptları ve karşılaşılan hataların çözümleri.
* `screenshots/`: Masaüstü görünümü, `390 px` telefon görünümü ve Supabase veritabanı kaydı ekran görüntüleri.

## Güvenlik ve Gizlilik
* Uygulamada yalnızca Supabase **Publishable** anahtarı kullanılmış, **Secret** anahtar hiçbir dosyaya eklenmemiştir[cite: 9].
* Veritabanında Row Level Security (RLS) aktif olup ziyaretçilere yalnızca okuma (`SELECT`) ve yeni kayıt ekleme (`INSERT`) yetkisi verilmiştir[cite: 9, 10].
* Kullanıcı girdileri XSS güvenliği amacıyla `innerHTML` yerine `textContent` ile ekrana yazdırılmaktadır[cite: 9].

## Yapay Zekâ Kullanım Beyanı
Bu projenin bilgi dosyasının (`CONTEXT.md`) kurgulanması, SQL tablo/izin yapısının oluşturulması, arayüz kodlaması ve dokümantasyon süreçlerinde **Google Gemini** yapay zekâ asistanından destek alınmıştır. Tüm kodlar yerel ortamda ve canlı GitHub Pages üzerinde test edilerek doğrulanmıştır.