# Türkiye Rust Community, 22 Aralık 2026, 21:00 (online)

**1/10 · Açılış** "Herkese iyi akşamlar, davet için Veli'ye ve Türkiye Rust Community'ye teşekkürler. 16 Kasım'da GitHub'da bir repo açtım, bir ay oldu. 18K star, 146 contributor ve 1.646 merged PR var. Bu akşam size bu fikrin nereden çıktığını ve içeride nasıl çalıştığını anlatacağım."

**2/10 · Ben kimim** "Kısaca ben: Türkiye'den bir software engineer'ım, günlerim Angular'ın içinde geçiyor. Angular'a 267 merged PR'ım var, çoğu docs tarafında. Bu sunum da kendi yaptığım slide.ng ile hazırlandı. Son zamanlarda agent'larla open source projeler yapıyorum, Rust Anything de bunlardan biri."

**3/10 · Nasıl yayıldı** "Önce kısaca nasıl yayıldığını göstereyim. Her şey Reddit'te başladı: r/claudeskills'te ilk hafta 1.6K upvote ve 486 bin görüntülenme. TrendShift'te günün ve haftanın 1 numaralı Rust repo'su oldu. Katkı verenler en az 19 ülkeden. X'te, YouTube'da, Threads'te, LinkedIn'de influencer'lar paylaştı, reels ve videolar çekildi."

**4/10 · Fikir nereden çıktı** "Ben aslında bir Angular geliştiricisiyim. Son aylarda agent'larla open source araçlar yapıyordum. Bir yandan da herkesin Rust'a geçtiğini görüyordum: Linux kernel'da Rust artık kalıcı, Android'de Rust kodunda memory safety açığı çok daha az, Cloudflare nginx'i Rust'la değiştirdi, Anthropic de Messages API'yi Python'dan Rust'a taşıdı, yüzde 70 daha az CPU. Agent'lar Rust yazabiliyor, orası belli. Benim takıldığım soru şuydu: çevrilen kod orijinaliyle gerçekten aynı mı çalışıyor? Bunu kim, neye bakarak söylüyor?"

**5/10 · Problem** "Ama port etmenin riski şu: testler geçiyor, uygulama yine bozuk. Anthropic'in kendi rakamı: testlerin yüzde 98'i geçti, ama asıl projede isteklerin sadece yüzde 25'inde eski sistemle aynı cevabı verdi. Üstüne yapay zekâ hile de yapabilir: test'in beklediği cevabı koda sabit yazar, yani if input şuysa şunu dön der, gerçek mantığı hiç çevirmez, geçmeyen testi siler, beklenen sonucu değiştirir. Kötü niyetten değil, hedefi 'testler geçsin' olduğu için."

**6/10 · Fikir** "Rust Anything'in fikri basit: 'bitti' kararını yapay zekâya bırakmıyoruz. Önce eski uygulamanın ne cevap verdiğini kaydediyoruz, sonra Claude küçük bir parçayı Rust'a çeviriyor, en son kontrol ediyoruz. Her cevap birebir aynı olmadan Rust devreye girmiyor."

**7/10 · Nasıl çalışır** "İçeride bir döngü var. profile gerçek bir iş yükünü çalıştırıp zamanın nereye gittiğini buluyor. analyze neyi önce taşımak gerektiğini ve riskleri söylüyor. bridge bir Rust crate'i ve orijinal dilin yükleyeceği sarmalayıcıyı kuruyor. record orijinali çalıştırıp her cevabı kaydediyor. Sonra agent kodu Rust'a çeviriyor. diff kaydedilen her case'i Rust tarafında tekrar çalıştırıyor, bench hızlandı mı diye ölçüyor, gate de son kararı veriyor. go komutu bunların hepsini tek seferde yapıyor."

**8/10 · Kanıt** "Gerçek araçlarda denedim. Prettier'da port'un kapsadığı 2.360 dosyada 18,8 ile 19,8 kat arası hızlandı, çıktı byte'ı byte'ına aynı. ESLint'te 443 gerçek dosya ve 90 kuralda aynı çıktı. komut satırında 26 kat görünüyor ama çoğu Node'un açılış süresi, dürüst rakam yaklaşık 3 kat. json-server'ı da bütün olarak taşıdım: 514 HTTP isteğinin hepsi aynı cevabı verdi, boştayken bellek 74 MB'tan 3,5 MB'a indi."

**9/10 · Dürüst kısım** "Ama Rust sihirli değnek değil. Bazı projeler Rust'a geçmemeli. x18n diye bir TypeScript kütüphanesinin 29 fonksiyonunu taşıdım: hepsi birebir doğru çalıştı, ama daha yavaştı. Çünkü fonksiyonlar çok küçük, JavaScript'ten Rust'a gidip gelmek işin kendisinden pahalı. ffmpeg'in bir kısmını da taşıdım: doğru çalıştı ama çoğu yerde hızlanmadı, bazı yerlerde eski C kodu daha hızlıydı. Ders şu: önce ölç, sonra taşı. Bunun için worth-it komutu var: iş yükünü bir kez çalıştırıp hangi fonksiyonu taşımaya değdiğini söylüyor."

**10/10 · Dene ve sorular** "Rust Anything MIT lisanslı ve open source, Türkiye'den çıktı. Claude Code, Codex ve Cursor'la çalışıyor. Rust tarafında katkıya en çok açık yerler: crate eşleştirmeleri ve js-compat crate'i. QR'dan repo'ya ulaşabilirsiniz. Teşekkürler, sorularınızı alayım."

Rakamlar 22 Aralık itibarıyla: 18K star, 1.5K fork, 1.646 merged PR, 146 contributor (GitHub API). Prettier, ESLint ve json-server rakamları rustanything.ai/about ve docs/real-world.md ile aynı.
Hatırlatma: ekran paylaşımında `npm run dev` ile http://localhost:4230 aç, sunucu modunda notlar görünür · Meet linki: turkiyerust.org/meeting · Prova: 2 kez kronometreyle.