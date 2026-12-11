---
name: plan-yap
description: "Plan-before-build workflow: before building anything new (a website, an app, an automation, a bot, a server setup), interview the user until the goal is clear, offer 2-3 approaches with a recommendation, get a short design approved, write a step plan with checkable results, then build and verify. Use when the user says \"plan yap\", \"plan cikar\", \"bunu nasil kurariz\", \"sunu insa edelim\", \"yeni sistem kuralim\", \"otomasyon yap\", \"bot kur\", \"make a plan\", \"plan this\", \"how should we build\", or when a request needs more than a quick change. Not for one-line fixes."
---

Hazırlayan: Fatih Bellisoy

# plan-yap: önce soru cevap, sonra karar, sonra plan, sonra uygulama

Bu beceri, yapay zeka asistanının bir işe başlamadan önce A'dan Z'ye detaylı bir plan yapmasını sağlar. Sıra hep aynıdır:

1. Soru cevapla kullanıcının aklındaki bütün bilgiyi al.
2. Net kararları al.
3. Kontrol edilebilir adımlarla planı yaz.
4. Uygula ve her adımı doğrula.

Kaynak: obra/superpowers `brainstorming` ve `writing-plans` becerileri (MIT lisansı, Jesse Vincent). Türkçe ve sade kullanım için yeniden yazıldı.

**Kapı:** kullanıcı tasarımı onaylamadan kod yazma, paket kurma, proje iskeleti açma, hesap açma, para harcama. Okumak ve araştırmak serbest.

## 0. İşin boyutunu tart

- **Her şey istekte yazıyor** ("bu butonu maviye çevir"): yap, ne yaptığını söyle. Beceri burada biter.
- **Küçük iş:** tasarım sohbette birkaç satır kalır, ayrı plan dosyası yok.
- **Proje** (birden çok dosya, yeni sistem, hesap, para, birkaç oturum): aşağıdaki tam akış.

İş ortasında büyürse dur, söyle, bir üst boyuta geç. Aslında birkaç ayrı projeyse bunu söyle, sırayı kullanıcıyla belirle, tek tek ilerle.

## 1. Sormadan önce bak

Kullanıcının gösterdiği dosyaları, klasördeki notları ve önceki konuşmalarda verilmiş kararları oku. Bugün işlerin nasıl yürüdüğünü ve değişikliğin neye dokunacağını anlatabilecek hale gel. Dosyanın zaten cevapladığı şeyi sorma, verilmiş kararı yeniden tartışmaya açma.

## 2. Soru cevap: neden ve bilgiler

Amaç, plana başlamadan önce kullanıcının aklındaki bütün bilgiyi almak.

- **Kullanıcı ne istediğini net söylediyse:** isteği kendi cümlenle geri söyle (ne, kimin için, neden). Bulduğun önemli şeyi ekle: kısıt, çakışma, daha ucuz bir yol. Nedenini söylemediyse tek açık soru sor.
- **Net söylemediyse:** en büyük belirsizlik hakkında tek açık soru sor ve cevabın neyi değiştireceğini söyle.

Kurallar:

- Bir seferde tek soru. Soru sorduğunda dur, cevabı bekle.
- Nedeni öğrenmeden seçenek sunma. Seçenekler yönlendirir, kullanıcının kendi cümleleri niyeti taşır.
- Yalnız cevabı yapılacak işi değiştirecekse sor. Değiştirmeyecekse kendi kararını gerekçesiyle öneri olarak söyle.
- Teknik jargon kullanma. Kullanıcı yazılımcı olmayabilir; sonuç, maliyet ve risk dilinde konuş.
- Kullanıcı "sen karar ver" ya da "direkt başla" derse: önemli seçimi tek satırda söyle ve işe gir.

## 3. Kararlar: 2-3 yaklaşım ve bir öneri

Ne istendiği netleşince, ayrı bir mesajda:

- 2-3 gerçek yol, her biri somut. Her biri için: ne kazandırır, ne kaybettirir, aylık maliyeti, kurulum süresi, bakım yükü, hangi servise ya da hesaba bağımlı kılar.
- Birini öner ve nedenini söyle. Kullanıcının zaten kullandığı araçlarla uyumlu olanı tercih et; yeni bir servis eklemek gerekçe ister.
- Gerçekten tek mantıklı yol varsa söyle, diğerlerinin neden olmadığını bir satırda açıkla.
- Fikir mantıklı değilse, kullanıcının kendi fikri olsa bile itiraz et.

Kararları toplu sor: kullanıcının vermesi gereken her kararı numaralı tek bir listede ver, her satırın yanına kendi önerini yaz. Kullanıcının değinmediği satırda önerin kabul edilmiş sayılır.

## 4. Kısa tasarım ve onay

Kullanıcı yolu seçince:

- **Küçük iş:** sohbette 5-10 satır: amaç, seçilen yol, neye dokunur, nasıl doğrulanır. Onay iste.
- **Proje:** yazılı tasarım dosyası, örneğin `planlar/YYAAGG-konu-tasarim.md`. İçinde:
  - amaç ve neden
  - hedefler, hedef olmayanlar, başarısızlık sayılacak şeyler
  - kısıtlar (bütçe, gizli bilgi, mevcut sistemler)
  - değerlendirilen yollar, seçilen yol ve nedeni
  - kullanıcının verdiği kararlar ve senin verdiğin kararlar (ayrı işaretli)
  - açık kalanlar

Tasarımı vermeden önce kendine sor: bu işi yürütürken kullanıcıya nerede ihtiyacım olacak? Giriş yapması gereken hesap, onaylaması gereken adım, elle yapması gereken iş, kredi ya da para gerektiren yer. Hepsini tek listede kullanıcıya baştan söyle ki iş ortasında durmayın.

Proje boyutunda, mümkünse bir alt ajana yalnız tasarım dosyasını ve dokunulacak dosyaları ver (konuşmayı ve senin gerekçeni verme) ve iki soruyla eleştirmesini iste: yanlış ya da eksik olan ne, gereksiz olan ne. Gelen her bulguyu düzelt, gerekçeyle reddet ya da kullanıcıya sor.

## 5. Plan: kontrol edilebilir adımlar

Tasarım onaylanınca, proje boyutundaysa planı tasarımın yanına yaz (`YYAAGG-konu-plan.md`).

```markdown
# <Konu> uygulama planı

**Amaç:** tek cümle
**Yol:** 2-3 cümle
**Araçlar:** dil, kütüphane, servis
**Tasarım:** <tasarım dosyasının yolu>

## Genel kısıtlar
(sürümler, maliyet tavanı, isimlendirme, gizli bilgi nerede durur)

## Gözden kaçabilecekler
(gerçek kullanımda çıkacak en olası 3-5 durum: boş girdi, Türkçe karakter, servis limiti, sunucunun yeniden başlaması, saat dilimi. Her birinin kontrolü ilgili göreve eklenir.)

## Senin yapacakların
(kullanıcının yapması gereken girişler, onaylar, elle adımlar ve ne zaman gerektikleri. Planın en başında toplu.)
```

Görevler:

```markdown
### Görev N: <parça>

**Dosyalar:** oluştur `tam/yol`, değiştir `tam/yol`, test `tam/yol`
**Bağlantılar:** önceki görevden ne kullanır, sonrakine ne bırakır

- [ ] Kontrolü yaz (test ya da kontrol komutu)
- [ ] Çalıştır, başarısız olduğunu gör
- [ ] En az kodla uygula
- [ ] Çalıştır, geçtiğini gör (komut ve beklenen çıktı)
```

Plan kuralları:

- Her adım tek iş ve kontrol edilebilir bir sonuç.
- Projede test altyapısı varsa önce test. Yoksa en azından tek seferlik kontrol komutu ve beklenen çıktı.
- Plan, uygulayıcının tek başına veremeyeceği kararları içerir: dosya yolları, isimler, kesin değerler. Kodun tamamını plana yazma.
- "Sonra halledilir", "uygun doğrulama ekle" gibi karar vermeyen satır yasak.

Öz denetim: tasarımdaki her madde bir göreve karşılık geliyor mu, isimler görevler arasında tutarlı mı, plan işin büyüklüğüyle orantılı mı. Eksikse düzelt. Planı kullanıcıya göster, onay iste.

## 6. Uygula

- Planı sırayla uygula, en küçük tam değişiklikle. Onaylanmış adım için ayrıca "devam edeyim mi" diye sorma.
- Şu adımlarda dur ve sor: para harcama, veri ya da dosya silme, yetki değişikliği, dışarıya giden mesaj (e-posta, DM, WhatsApp), canlıya alma.
- Test mesajları yalnız kullanıcının kendisine gider.
- Şifre, API anahtarı ve token hiçbir plana, notlara ya da koda açık yazılmaz; yalnız nerede saklandığı yazılır (örneğin `.env` dosyası).
- İşi durdurmayan yeni bir soru çıkarsa not al, sonda toplu sor.
- Alt ajan kullandıysan onun "bitti" demesi kanıt değildir; dosyayı ve değişikliği kendin kontrol et.

## 7. Bitti demeden önce doğrula

İddiayı kanıtlayan komutu şimdi çalıştır, çıktıyı oku, ancak sonra "bitti" de. Planı yeniden oku, her maddeyi işaretle, eksik varsa açıkça söyle.

Son rapor kullanıcıya: ne kuruldu, nasıl doğrulandı, aylık maliyeti, nerede duruyor, açık kalan ne. Kalıcı bir sistemse nasıl çalıştığını kısa bir not olarak projenin klasörüne yaz.
