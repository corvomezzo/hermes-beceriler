---
name: web-sitesi
description: "Design and build a complete website from scratch, review it a second time with an auditor's eye and fix the problems, then put it live and walk the user step by step through connecting their own domain. Use when the user says \"web sitesi yap\", \"site tasarla\", \"bana bir site kur\", \"landing page yap\", \"siteyi canliya al\", \"domain bagla\", \"build me a website\", \"make a landing page\", \"deploy my site\", \"connect my domain\"."
---

Hazırlayan: Fatih Bellisoy

# web-sitesi: A'dan Z'ye site, denetim, canlıya alma, domain

Bu beceri dört adımda çalışır ve sırası değişmez:

1. **Tasarla ve yap:** kullanıcının istediği siteyi baştan sona hazırla.
2. **Denetle:** ikinci bir denetçi gözle siteye baştan sona tekrar bak, hataları düzelt.
3. **Canlıya al:** kullanıcının domaini varsa iste, siteyi yayına al.
4. **Domaini bağla:** domain bağlama adımlarını kullanıcıya teker teker söyle.

Kullanıcı teknik bilgisi olmayan biri olabilir. Her adımda ona ne yapması gerektiğini sade bir dille, adım adım söyle.

## Gerekenler

- Bilgisayarda ya da sunucuda **Node.js** (sitenin önizlemesi ve yayın aracı için). Yoksa kurulumunu kullanıcıya söyle.
- Yayın için ücretsiz bir barındırma hesabı: **Vercel**, **Netlify** ya da **Cloudflare Pages**. Hangisini seçeceğini kullanıcıya sor; tercihi yoksa Vercel öner. Hesabı kullanıcı kendisi açar.
- Domain isteğe bağlı. Yoksa site barındırmanın verdiği ücretsiz adreste yayınlanır.

## 1. Tasarla ve yap

Başlamadan önce kısa bir soru cevap yap (bir seferde tek soru, en çok 5 soru):

- Site ne için ve kim için? (işletme, kişisel, ürün, etkinlik)
- Ziyaretçi sitede ne yapsın? (aramak, form doldurmak, satın almak, randevu almak)
- Hangi sayfalar ve bölümler olacak? (ana sayfa, hizmetler, hakkında, iletişim)
- Marka renkleri, yazı tipi, logo var mı? Örnek beğendiği bir site var mı?
- Metinler ve görseller hazır mı, yoksa sen mi yazacaksın?

Sonra:

- Tek, net bir görsel yön seç ve kullanıcıya bir cümleyle söyle (örneğin "sade ve ferah, koyu lacivert ve tek vurgu rengi"). Sıradan, her yerde görülen şablon görünümünden kaçın.
- Siteyi sade teknolojiyle yap: tek sayfa ya da birkaç sayfalık site için düz HTML, CSS ve biraz JavaScript yeterli. Kullanıcı özellikle istemedikçe ağır bir altyapı kurma.
- Mobil öncelikli yap: önce telefon ekranında doğru görünsün.
- Gerçek içerik kullan. Metin yoksa işletmeye uygun taslak yaz ve "taslak metin" diye işaretle; uydurma müşteri yorumu, uydurma rakam, uydurma adres yazma.
- Form varsa gönderilen bilginin nereye gideceğini kullanıcıya sor (e-posta, tablo, bildirim).
- Siteyi yerelde aç ve kullanıcıya önizlemeyi göster (örneğin `npx serve .` ile).

## 2. Denetle: ikinci göz

Site bitti demeden önce, sanki başkası yapmış gibi baştan sona tekrar tara. Mümkünse bu taramayı ayrı bir alt ajana yaptır ve ona yalnız sitenin dosyalarını ver. Kontrol listesi:

- **Görünüm:** telefon (375 px), tablet ve masaüstü genişliğinde taşan, üst üste binen, kesilen bir şey var mı?
- **Bağlantılar:** her buton ve bağlantı doğru yere gidiyor mu, kırık bağlantı var mı?
- **Formlar:** form gönderiliyor mu, boş gönderimde uyarı veriyor mu?
- **Metin:** yazım hatası, yarım cümle, unutulmuş "lorem ipsum" ya da taslak metin var mı?
- **Görseller:** her görsel yükleniyor mu, açıklama (alt) metni var mı, dosyalar gereksiz büyük mü?
- **Hız ve erişilebilirlik:** yazı ile zemin arasında yeterli kontrast var mı, sayfa hızlı açılıyor mu?
- **Temel SEO:** her sayfada başlık, açıklama, paylaşım görseli ve site simgesi (favicon) var mı?

Bulduğun her hatayı düzelt, sonra listeyi tekrar çalıştır. Kullanıcıya bulunan ve düzeltilen hataları kısa bir liste olarak söyle.

## 3. Canlıya al

- Kullanıcıya sor: "Bir domaininiz var mı? Varsa adı nedir, nereden aldınız?" (örneğin GoDaddy, Namecheap, Hostinger, Cloudflare).
- Siteyi seçilen barındırmaya yükle. Vercel için örnek: `npx vercel` ile ilk yükleme, kontrol ettikten sonra `npx vercel --prod`. Kullanıcının hesabına giriş gerekirse adımı ona söyle ve bekle.
- Yayına aldıktan sonra canlı adresi aç ve 2. adımdaki listenin kısa halini canlı sitede bir kez daha çalıştır.
- Canlı adresi kullanıcıya ver.

## 4. Domaini bağla: adım adım yönerge

Domain bağlamayı kullanıcı kendi domain panelinde yapar. Sen her adımı ayrı ayrı söyle, bir adım bitmeden sonrakine geçme:

1. Barındırma panelinde sitenin ayarlarından domain ekleme bölümünü aç ve domain adını yaz (bunu sen de yapabilirsin).
2. Barındırmanın gösterdiği kayıtları not et: genelde ana domain için bir **A** kaydı, `www` için bir **CNAME** kaydı.
3. Kullanıcıya şunu söyle: "Domaini aldığınız sitenin paneline girin, domaininizin DNS ayarlarını açın."
4. Her kaydı tek tek yazdır: tür, ad (host) ve değer. Kullanıcı ekledikçe onay al.
5. Aynı adda eski bir kayıt varsa onu değiştirmesini söyle; başka kayıtlara (özellikle e-posta kayıtlarına, MX) dokunmamasını hatırlat.
6. DNS değişikliğinin birkaç dakika ile birkaç saat arasında yayıldığını söyle.
7. Barındırma panelinde domain doğrulandı ve güvenlik sertifikası (HTTPS) hazır olunca siteyi domain üzerinden aç, çalıştığını kullanıcıya göster.

## Kurallar

- Kullanıcının onayı olmadan para harcama, ücretli plan seçme, domain satın alma.
- Şifre, API anahtarı ve token kodun içine ya da notlara açık yazılmaz; `.env` dosyasında durur ve o dosya yayına gönderilmez.
- Kullanıcıya her seferinde neyi neden yaptığını ve sıradaki adımda ondan ne beklediğini söyle.
