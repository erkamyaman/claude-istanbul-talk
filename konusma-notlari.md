# Claude Istanbul, 5 dakika (hedef 4:50, 8 slayt)

**1/8 (0:00–0:25)** "14 gün önce GitHub'da bir repo açtım. Bugün 12K star'ı, 69 contributor'ı ve 559 merged PR'ı var."

**2/8 (0:25–1:05)** "Herkes Rust'a geçiyor. Linux kernel'da Rust artık kalıcı. Android'de Rust kodunda memory safety açığı yaklaşık 1000 kat az. Cloudflare nginx'i Rust'la değiştirdi. Elon bile 'fan of Rust' dedi. Ve geçen hafta Anthropic, Messages API'yi Python'dan Rust'a taşıdığını yazdı: yüzde 70 daha az CPU. 'Rewrite it in Rust' artık meme değil, plan."

**3/8 (1:05–1:35)** "Rust Anything bu dalgaya denk geldi. Reddit'te başladı: r/claudeskills'te ilk hafta 1.6K upvote ve 486 bin görüntülenme. TrendShift'te günün ve haftanın 1 numaralı Rust repo'su oldu. Katkı verenler en az 19 ülkeden, README 27 dile çevrildi."

**4/8 (1:35–2:20)** "Ama port etmenin riski şu: testler geçiyor, uygulama yine bozuk. Anthropic'in kendi rakamı: testlerin yüzde 98'i geçti, ama asıl projede isteklerin sadece yüzde 25'inde eski sistemle aynı cevabı verdi. Üstüne yapay zekâ hile de yapabilir: doğru cevapları koda ezberletir, geçmeyen testi siler, beklenen sonucu değiştirir. Kötü niyetten değil, hedefi 'testler geçsin' olduğu için."

**5/8 (2:20–2:55)** "Rust Anything'in fikri basit: 'bitti' kararını yapay zekâya bırakmıyoruz. Önce eski uygulamanın ne cevap verdiğini kaydediyoruz, sonra Claude küçük bir parçayı Rust'a çeviriyor, en son kontrol ediyoruz. Her cevap birebir aynı olmadan Rust devreye girmiyor."

**6/8 (2:55–3:35)** "Bunu herkesin kullandığı araçlarda denedim. ESLint, yani JavaScript hatalarını bulan araç: 3 kat hızlı. Prettier, kodu düzenleyen araç: 7 kat hızlı. ffmpeg'in de bir kısmını taşıdım. Hepsinde eski sürümle birebir aynı sonuç."

**7/8 (3:35–4:15)** "Ama Rust sihirli değnek değil. ffmpeg'de 42 hız testinin 16'sında eski C kodu daha hızlıydı. Prettier'da bütün testler geçti, sonra rastgele kodlarla denedik ve 75 civarı yeni hata çıktı. Yani testlerin geçmesi işin bittiği anlamına gelmiyor."

**8/8 (4:15–4:50)** "Open source, Türkiye'den çıktı. Claude Code, Codex ve Cursor'la çalışıyor. QR'ı okutun, merak eden yanıma gelsin, canlı gösteririm. Teşekkürler."

Kaynaklar (soran olursa): Reddit rakamları 23 Kas itibarıyla, ilk hafta · contributor ülkeleri GitHub profil konumlarından (69 kişinin yarısı konum yazmış) · Anthropic engineering blog "Migrating our Messages API to Rust" (25 Kas 2026) · LWN, kernel Rust deneyinin sonu (Ara 2025) · Google Security Blog "Rust in Android" (13 Kas 2025) · Galen Hunt LinkedIn (Ara 2025, kişisel hedef, şirket planı değil) · Stack Overflow 2025 survey · Elon Musk, X, Şubat 2022.

Hatırlatma: canlı demo yok · 2 kez kronometreyle prova · PDF'i laptop'a indir (Wi-Fi'a güvenme) · 18:30'da orada ol · HDMI/USB-C adaptör
