# MYE104 Ödev 4 — LLM, Promptlar, Hatalar ve Çözümler

## Kullanılan LLM
* **Model:** Google Gemini

## Geliştirme Sürecinde Kullanılan Promptlar

### Prompt 1 (Sayfa Planı ve Mimari Onayı)
> Aşağıdaki `CONTEXT.md` bilgi dosyasına göre "KampüsPaylaş" adlı üniversite öğrencileri arası kitap ve kutu oyunu paylaşım panosu web uygulaması için önce sayfa bölümlerini, veri akışını ve mobil (390 px) düzen planını oluştur; henüz kod yazma.

### Prompt 2 (Supabase Tablosu, RLS ve İzin SQL Sorgusu)
> Supabase üzerinde `paylasimlar` (`id`, `takma_ad`, `kategori`, `esya_adi`, `aciklama`, `created_at`) tablosunu oluşturan, RLS (Row Level Security) özelliğini aktif tutan, `anon` rolüne yalnızca `SELECT` ve `INSERT` izni veren ve örnek bir kayıt ekleyen `supabase.sql` kodunu hazırla.

### Prompt 3 (HTML, CSS ve JavaScript Uygulama Kodu)
> Onaylanan plana göre tek dosyada (`index.html`) çalışan mobil uyumlu HTML, CSS ve JavaScript kodunu yaz. Supabase bağlantısı için `@supabase/supabase-js` CDN kullan; kodda gerçek anahtar yerine `SUPABASE_URL` ve `SUPABASE_KEY` yer tutucuları bırak. Kullanıcıdan gelen tüm verileri XSS güvenliği için `innerHTML` yerine `textContent` ile ekrana yazdır.

## Karşılaşılan Hatalar ve Çözümleri

1. **Hata:** `index.html` içinde yer tutucu satırı ararken Not Defteri'nde `"project url" bulunamadı` uyarısının alınması ve imlecin sayfa sonunda kalması nedeniyle arama eşleşmemesi.
   * **Çözüm:** `Ctrl + Home` ile sayfa başına dönülüp kod içindeki tam yer tutucu adı olan `SUPABASE_URL` aratılarak ilgili satır bulundu ve Supabase Project URL ile Publishable anahtarı yerleştirildi.

2. **Hata:** Yerel bilgisayardan (`file://`) açılan sayfada tarayıcı eklentisi kaynaklı konsol uyarısı görünmesi ve canlı ortama geçme ihtiyacı.
   * **Çözüm:** Kodun kendi Supabase sorgularında (`SELECT` ve `INSERT`) sıfır hata olduğu doğrulandı ve uygulamanın `https://` üzerinden temiz çalışması için GitHub Pages yayınına hazırlandı.

3. **Güvenlik ve Yetki Kontrolü:** `anon` kullanıcılarının veritabanındaki mevcut kayıtları silmesini veya değiştirmesini önlemek için RLS açık bırakıldı ve yalnızca `SELECT` ile `INSERT` politikaları tanımlandı.