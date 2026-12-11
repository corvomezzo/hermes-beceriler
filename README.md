# hermes-beceriler

**Yapay zeka asistanına üç iş öğret: plan yapmak, web sitesi kurmak, video kurgulamak.**

YouTube videosunda gösterdiğim, kendi işimde kullandığım üç beceri. Hermes Agent, Claude Code ve
Claude uygulamasında çalışır. Her beceri bir klasör, içinde tek bir `SKILL.md` dosyası var: düz
Türkçe talimatlar, gizli parça yok.

Hazırlayan: Fatih Bellisoy · [curve.](https://www.instagram.com/fatihbellissoy/) · ücretsiz ve açık kaynak (MIT).

## Beceriler

| Beceri | Ne yapar | Nasıl çağırılır |
|---|---|---|
| **plan-yap** | Bir işe başlamadan önce sana soru sorar, 2-3 yol ve bir öneri sunar, kısa tasarımı onaylatır, kontrol edilebilir adımlarla planı yazar, sonra uygular ve doğrular. | "plan yap", "bunu nasıl kurarız" |
| **web-sitesi** | Siteyi baştan sona tasarlar ve yapar, ikinci bir denetçi gözle tarayıp hataları düzeltir, yayına alır ve domain bağlamayı adım adım anlatır. | "bana bir web sitesi yap", "domain bağla" |
| **video-kurgu** | Ham konuşma videosunu yazıya döker, tekrarları ve yarım cümleleri keser, senin renk ve fontlarınla kartları çizip videoya bindirir. YouTube (16:9) ya da Reels/Shorts (9:16). | "bu videoyu kurgula", "tekrarları kes" |

## Kurulum

**Önce taratın.** Kurmadan önce dosyaları yapay zeka asistanınıza okutun ve güvenli olup olmadığını
sorun. Güvenli derse sizin onayınızla kursun. Beceri yüklemeyi asla otomatikleştirmeyin; bu kural
buradaki beceriler için de geçerli.

- **Hermes:** beceri klasörünü (ya da `SKILL.md` dosyasını) Hermes'in sohbetine ekleyin ve "bu beceriyi kur" yazın. Sonra becerinin listede göründüğünü Hermes'e sorarak kontrol edin.
- **Claude Code:** klasörü `~/.claude/skills/` altına kopyalayın (örneğin `~/.claude/skills/plan-yap/SKILL.md`) ve Claude Code'u yeniden açın.
- **Claude (uygulama):** klasörü zip yapın, Ayarlar > Yetenekler (Capabilities) > Beceriler (Skills) bölümünden yükleyin.

Kullanmak için asistana işi söylemeniz yeter: "plan yap", "bana bir web sitesi yap", "bu videoyu kurgula".

## Gerekenler

- **video-kurgu:** bilgisayarınızda ya da sunucunuzda ffmpeg, Python 3, Whisper ve Pillow. Eksik olanı beceri size söyler.
- **web-sitesi:** Node.js ve ücretsiz bir Vercel, Netlify ya da Cloudflare Pages hesabı. Domain isteğe bağlı.
- **plan-yap:** hiçbir şey.

## Sık sorulanlar

**Ücretli mi?** Hayır. Beceriler ücretsiz. Ücretli bir servis gerekirse (seslendirme, görsel üretimi,
ücretli plan) beceri önce maliyeti söyler ve onayınızı alır.

**Beğenmediğim bir yer var.** Asistanınıza söyleyin, beceriyi sizin için düzenlesin. Beceri sizin
dosyanız; istediğiniz gibi değiştirebilirsiniz.

**Takıldım.** Telegram grubunda sorun: [t.me/curveajans](https://t.me/curveajans)

## Atıf

`plan-yap`, [obra/superpowers](https://github.com/obra/superpowers) deposundaki `brainstorming`
ve `writing-plans` becerilerinden (MIT, Jesse Vincent) uyarlanıp Türkçe ve sade kullanım için
yeniden yazıldı.

## Lisans

MIT. Ayrıntı [LICENSE](LICENSE) dosyasında.
