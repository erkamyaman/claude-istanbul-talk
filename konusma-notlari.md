# Claude Istanbul, 5 dakika (hedef 4:50, 9 slayt)

**1/9 (0:00–0:20)** "15 gün önce GitHub'da bir repo açtım. Bugün 12.5K star'ı, 69 contributor'ı ve 559 merged PR'ı var."

**2/9 (0:20–0:45)** "Kısaca ben: Türkiye'den bir software engineer'ım, günlerim Angular'ın içinde geçiyor. Angular'a 265 merged PR'ım var, çoğu docs tarafında. Angular katkılarım sayesinde son 4 aydır Claude'un open source programındayım. Bu sunum da kendi yaptığım slide.ng ile hazırlandı. Son zamanlarda agent'larla open source projeler yapıyorum, Rust Anything de bunlardan biri."

**3/9 (0:45–1:20)** "Herkes Rust'a geçiyor. Linux kernel'da Rust artık kalıcı. Android'de Rust kodunda memory safety açığı yaklaşık 1000 kat az. Cloudflare nginx'i Rust'la değiştirdi. Elon bile 'fan of Rust' dedi. Ve geçen hafta Anthropic, Messages API'yi Python'dan Rust'a taşıdığını yazdı: yüzde 70 daha az CPU. 'Rewrite it in Rust' artık meme değil, plan."

**4/9 (1:20–1:50)** "Rust Anything bu dalgaya denk geldi. Reddit'te başladı: r/claudeskills'te ilk hafta 1.6K upvote ve 486 bin görüntülenme. TrendShift'te günün ve haftanın 1 numaralı Rust repo'su oldu. Katkı verenler en az 19 ülkeden. X'te, YouTube'da, Threads'te, LinkedIn'de influencer'lar paylaştı, reels ve videolar çekildi."

**5/9 (1:50–2:30)** "Ama port etmenin riski şu: testler geçiyor, uygulama yine bozuk. Anthropic'in kendi rakamı: testlerin yüzde 98'i geçti, ama asıl projede isteklerin sadece yüzde 25'inde eski sistemle aynı cevabı verdi. Üstüne yapay zekâ hile de yapabilir: doğru cevapları koda ezberletir, geçmeyen testi siler, beklenen sonucu değiştirir. Kötü niyetten değil, hedefi 'testler geçsin' olduğu için."

**6/9 (2:30–3:00)** "Rust Anything'in fikri basit: 'bitti' kararını yapay zekâya bırakmıyoruz. Önce eski uygulamanın ne cevap verdiğini kaydediyoruz, sonra Claude küçük bir parçayı Rust'a çeviriyor, en son kontrol ediyoruz. Her cevap birebir aynı olmadan Rust devreye girmiyor."

**7/9 (3:00–3:30)** "Bunu herkesin kullandığı araçlarda denedim. ESLint, yani JavaScript hatalarını bulan araç: 3 kat hızlı. Prettier, kodu düzenleyen araç: 7 kat hızlı. İkisinde de eski sürümle birebir aynı sonuç."

**8/9 (3:30–4:15)** "Ama Rust sihirli değnek değil. Bazı projeler Rust'a geçmemeli. x18n diye bir TypeScript kütüphanesinin 29 fonksiyonunu taşıdım: hepsi birebir doğru çalıştı, ama daha yavaştı. Çünkü fonksiyonlar çok küçük, JavaScript'ten Rust'a gidip gelmek işin kendisinden pahalı. ffmpeg'in bir kısmını da taşıdım: doğru çalıştı ama çoğu yerde hızlanmadı, bazı yerlerde eski C kodu daha hızlıydı. Ders şu: önce ölç, sonra taşı. Rust Anything bunu da kendisi ölçüyor."

**9/9 (4:15–4:50)** "Open source, Türkiye'den çıktı. Claude Code, Codex ve Cursor'la çalışıyor. QR'ı okutun, merak eden yanıma gelsin, canlı gösteririm. Teşekkürler."

Kaynaklar (soran olursa): Reddit rakamları 23 Kas itibarıyla, ilk hafta · contributor ülkeleri GitHub profil konumlarından (69 kişinin yarısı konum yazmış) · Anthropic engineering blog "Migrating our Messages API to Rust" (25 Kas 2026) · LWN, kernel Rust deneyinin sonu (Ara 2025) · Google Security Blog "Rust in Android" (13 Kas 2025) · Galen Hunt LinkedIn (Ara 2025, kişisel hedef, şirket planı değil) · Stack Overflow 2025 survey · Elon Musk, X, Şubat 2022.

Hatırlatma: canlı demo yok · 2 kez kronometreyle prova · PDF'i laptop'a indir (Wi-Fi'a güvenme) · 18:30'da orada ol · HDMI/USB-C adaptör
