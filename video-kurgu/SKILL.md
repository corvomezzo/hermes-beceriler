---
name: video-kurgu
description: "Edit a raw talking video from start to finish: transcribe it, cut repeats and half sentences, then build an animated edit with the user's own brand colours, fonts and tone, as a long horizontal YouTube video (16:9) or a vertical Reels / Shorts / TikTok video (9:16). Use when the user says \"videoyu kurgula\", \"videomu editle\", \"bu videoyu reel yap\", \"YouTube videosu kurgula\", \"tekrarlari kes\", \"altyazi ekle\", \"edit my video\", \"cut this video\", \"make a reel from this\", \"make a short from this\"."
---

Hazırlayan: Fatih Bellisoy

# video-kurgu: ham kayıttan bitmiş videoya

Bu beceri bir konuşma videosunu baştan sona kurgular. İster uzun, yatay bir YouTube videosu olsun, ister dikey bir Instagram Reels ya da YouTube Shorts videosu. Kurgu, kullanıcının belirlediği renkler, marka dili ve yazı tipleriyle, animasyonlu yapılır.

Akış:

1. Formatı ve marka kimliğini öğren.
2. Ham kaydı yazıya dök.
3. Tekrarları ve yarım cümleleri kes.
4. Ekrana gelecek kartları ve animasyonları çiz.
5. Birleştir, kontrol et, teslim et.

## Gerekenler (kurulu olmalı)

- **ffmpeg**: kesme, birleştirme, yazı ve görsel bindirme. Kontrol: `ffmpeg -version`.
- **Python 3** ve **Whisper** (yazıya dökme, bilgisayarda ücretsiz çalışır): `pip install openai-whisper` ya da daha hızlısı `pip install faster-whisper`.
- **Pillow** (kart görselleri için): `pip install pillow`.

Biri eksikse kullanıcıya hangisinin eksik olduğunu ve kurulum komutunu söyle, kurulmadan devam etme. Ekran kartı varsa Whisper ve ffmpeg onu kullanabilir; yoksa işlemcide de çalışır, yalnız daha yavaştır.

## 1. Format ve marka kimliği

Başlamadan önce sor (bir seferde tek soru):

- **Format:** yatay YouTube (1920x1080) mı, dikey Reels/Shorts (1080x1920) mi?
- **Renkler:** zemin rengi, yazı rengi ve tek bir vurgu rengi (renk kodlarıyla, örneğin `#0B1020`, `#FFFFFF`, `#3D7BFA`).
- **Yazı tipi:** başlık ve metin için hangi font? Font dosyası (`.ttf`/`.otf`) yoksa ücretsiz bir Google Fonts yazı tipi öner.
- **Marka dili:** sade ve ciddi mi, enerjik ve eğlenceli mi? Logo var mı?
- **Altyazı:** her kelime mi, yalnız vurgu kelimeleri mi, hiç mi?

Cevapları proje klasöründe `marka.json` dosyasına yaz. Sonraki her adım bu dosyayı kullanır; renk ve fontu her seferinde yeniden sorma.

## 2. Yazıya dök

- Ham dosyaya asla dokunma; iş kopyada yapılır.
- Videonun sesini Whisper ile yazıya dök, **kelime zamanlarıyla** birlikte:
  `whisper video.mp4 --language tr --word_timestamps True --output_format json`
  (`faster-whisper` kurduysan komut satırı aracı yoktur; aynı işi kısa bir Python betiğiyle `word_timestamps=True` vererek yap.)
- Videoda geçen marka ve araç adlarını Whisper'a ipucu olarak ver (`--initial_prompt "ChatGPT, Claude, ..."`), yoksa adlar yanlış yazılır.
- Çıkan metni cümle başına bir satır olacak şekilde düzenle ve her satırın başlangıç ve bitiş zamanını yaz (`metin.md`).

## 3. Tekrarları ve yarım cümleleri kes

- Metni oku ve şunları işaretle: aynı cümlenin tekrar söylendiği yerler (genelde **son söylenen** en iyisidir, onu tut), yarım kalan cümleler, "ııı", "şey" gibi dolgular, uzun sessizlikler.
- Kalacak parçaların listesini zamanlarıyla çıkar (`kesimler.json`: her parça için başlangıç ve bitiş).
- Kesimi kelime zamanlarına göre yap; bir kelimenin ortasından kesme. Parçaların arasında gereksiz boşluk bırakma.
- Kesilmiş metni kullanıcıya göster: "Bu metinle devam edeyim mi?" Onay gelmeden 4. adıma geçme.
- Parçaları ffmpeg ile kes ve birleştir. Her parçayı yeniden kodlayarak ayrı dosyaya al (`-c copy` ile kesme; kesim bir önceki anahtar kareye kayar ve görüntü ile ses kayar):
  `ffmpeg -ss 12.40 -to 18.95 -i kopya.mp4 -c:v libx264 -crf 18 -c:a aac -ar 48000 parca-001.mp4`
  Sonra parçaları sırayla bir listeye yaz (`liste.txt`, her satır `file 'parca-001.mp4'`) ve birleştir:
  `ffmpeg -f concat -safe 0 -i liste.txt -c copy kesik.mp4`
  Ekran kartı varsa `libx264` yerine `h264_nvenc` (NVIDIA), `h264_amf` (AMD) ya da `h264_videotoolbox` (Mac) daha hızlıdır. Sonucu dinle: kesim yerlerinde ses atlaması, yarım kelime var mı?

## 4. Kartlar ve animasyonlar

Videoyu canlı tutan şey ekrana gelen kartlar ve basit animasyonlardır:

- **Vurgu kartı:** kilit cümlede ekranda kısa bir yazı (bir kelime ya da sayı vurgu renginde).
- **Başlık kartı:** her bölümün başında bölüm adı.
- **Anlatım görseli:** anlatılan şey bir ekran, bir süreç ya da bir liste ise bunu sade bir çizimle göster (kutular, oklar, basit arayüz taslağı). Gerçek ekran görüntüsünde şifre, e-posta, telefon gibi özel bilgi varsa bulanıklaştır.
- **Altyazı:** 1. adımdaki seçime göre, kelime zamanlarına tam oturacak şekilde.

Kartları `marka.json`'daki renk ve fontla Pillow ile PNG olarak çiz, ffmpeg ile videonun üstüne yumuşak bir girişle (kısa bir solma ya da kayma) bindir. Örnek: kart 0,5. saniyede gelsin, 0,3 saniyede belirsin, 2 saniye kalsın:
  `ffmpeg -i kesik.mp4 -loop 1 -t 2 -i kart.png -filter_complex "[1:v]format=rgba,fade=in:st=0:d=0.3:alpha=1,setpts=PTS+0.5/TB[k];[0:v][k]overlay=(W-w)/2:(H-h)/2:eof_action=pass[v]" -map "[v]" -map 0:a -c:v libx264 -crf 18 -c:a copy video-v1.mp4`

Hepsi aynı görsel dilde olsun; ucuz duran efekt kullanma.

Dikey videoda yazıları ekranın ortasına yakın tut; en alt ve en üst kısım platformun kendi düğmeleriyle kapanır.

## 5. Birleştir, kontrol et, teslim et

- Videoyu seçilen formatta, 30 fps ve H.264 olarak çıkar (`video-v1.mp4`). Yeni sürümler `v2`, `v3` diye çoğalır, eskisinin üzerine yazılmaz.
- Teslimden önce kendin kontrol et: videodan birkaç saniyede bir kare alıp bak (`ffmpeg -i video-v1.mp4 -vf fps=1/3 kare-%03d.png`). Kesilen yazı, taşan kart, yanlış renk, yüzün üstüne binen yazı var mı?
- Sesin baştan sona duyulduğunu ve kesim yerlerinde atlama olmadığını kontrol et.
- Kullanıcıya videoyu ver ve not iste. Notları tek tek uygula, yeni sürüm çıkar.

## Kurallar

- Ham kayıt hiç değiştirilmez.
- Kullanıcı onaylamadan metni kesinleştirme ve videoyu yayınlama ya da bir yere yükleme.
- Ücretli bir servis (seslendirme, yapay zeka görsel üretimi) kullanmak gerekirse önce kullanıcıya maliyetini söyle ve onay al.
