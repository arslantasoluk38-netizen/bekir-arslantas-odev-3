# KampüsPaylaş — Proje Bilgi Dosyası (CONTEXT.md)

## 1. Sitenin Amacı
KampüsPaylaş, üniversite öğrencilerinin ellerindeki ders kitaplarını, romanları ve kutu oyunlarını dönem boyunca diğer öğrencilerle ücretsiz paylaşabilmesi veya ödünç verebilmesi için tasarlanmış hafif ve hızlı bir ilan panosudur.

## 2. Hedef Kitle
Üniversite kampüsünde yaşayan yurt öğrencileri, bölüm arkadaşları ve ders kaynağı veya kutu oyunu arayan tüm öğrenciler.

## 3. Sayfa Bölümleri ve İçerik
* **Üst Başlık (Header):** Uygulama adı, kısa açıklama ve canlı ilan sayacı.
* **Yeni Paylaşım Ekleme Formu:** Öğrencinin takma adını (`takma_ad`), ürün kategorisini (`Ders Kitabı`, `Roman`, `Kutu Oyunu`, `Diğer`), eşya adını (`esya_adi`) ve teslim noktası/açıklamasını (`aciklama`) girerek Supabase veritabanına yeni ilan eklediği alan.
* **Güncel Paylaşım Panosu (Liste):** Supabase veritabanından çekilen tüm aktif paylaşımların kartlar hâlinde, en yeniden en eskiye doğru listelendiği alan.
* **Alt Bilgi (Footer):** Güvenlik ve gizlilik hatırlatması (gerçek kişisel veri girilmemesi uyarısı).

## 4. Tasarım Dili ve Tonu
* **Ton:** Samimi, sade, öğrenci dostu ve anlaşılır Türkçe.
* **Tasarım:** Masaüstünde iki sütunlu (sol tarafta form, sağ tarafta ilan kartları), mobil cihazlarda (390 px genişlik) tek sütuna düşen okunaklı ve modern arayüz.

## 5. Olmayacaklar (Kapsam Dışı Özellikler)
* Kullanıcı kayıt/giriş (şifre, e-posta, telefon numarası toplama) sistemi olmayacak (KVKK ve gizlilik gereği yalnızca takma ad kullanılacak).
* Site içi ödeme, kargo takibi veya puanlama sistemi olmayacak.
* Ziyaretçilerin mevcut kayıtları silme veya düzenleme yetkisi olmayacak (yalnızca ekleme ve görüntüleme izni açık olacak).
* Kullanıcının girdiği metinler güvenlik nedeniyle `innerHTML` ile değil, yalnızca `textContent` ile ekrana yazdırılacak.