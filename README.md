# Frekans üreteci

Tarayıcıda çalışan ton / frekans üreteci (iPhone Safari dahil). Tek dosya: `index.html`, kurulum gerektirmez.

- 1 Hz – 22 kHz arası istenen frekans (logaritmik kaydırıcı, ±0,1 / ±1 / ±10 Hz, oktav, tam değer girişi)
- Sinüs, kare, testere, üçgen dalga
- Ses düzeyi, sol / stereo / sağ kanal
- Hazır frekanslar ve 20 Hz → 20 kHz tarama
- Nota adı ve sent sapması, canlı dalga biçimi ekranı
- Ayarlar tarayıcıda hatırlanır; çalarken ekran kararmaz (destekleniyorsa)

iPhone'da kullanmak için sayfayı Safari'de açıp **Paylaş → Ana Ekrana Ekle** deyin.
Yerelde denemek için: `python3 -m http.server` ve `http://localhost:8000`.
