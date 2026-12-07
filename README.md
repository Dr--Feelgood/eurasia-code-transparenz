# Eurasia Code – Şeffaflık / Transparenz

**TR:** Bu depo, Eurasia Code dijital hasta asistanının hasta verilerini nasıl işlediğini ve sildiğini açıkça gösterir. Klinikler, avukatlar ve herkes kodu inceleyebilir.

**DE:** Dieses Repository zeigt offen, wie der digitale Patientenassistent von Eurasia Code Patientendaten verarbeitet und löscht. Kliniken, Anwälte und alle Interessierten können den Code prüfen.

---

## Türkçe

### Hangi veriler, ne kadar süre?

| Veri | Amaç | Silme süresi |
| --- | --- | --- |
| Telefon numarası | Hastaya cevap vermek | İlk temastan 30 gün sonra, her gece otomatik |
| Mesaj metni | Cevap oluşturmak | Saklanmaz (kayıtlara yazılmaz) |
| Fotoğraf, röntgen | Kliniğe iletmek | Sunucuda saklanmaz |
| Hata kayıtları | Arıza tespiti | 14 gün |
| Ticari ileti ret listesi (RET) | Tekrar ileti göndermemek | Süresiz (yasal zorunluluk) |

### Nasıl çalışır?

1. WhatsApp mesajı Meta'nın resmî WhatsApp Business Platformu üzerinden gelir.
2. **Gatekeeper** (`workflows/whatsapp-gatekeeper.json`) önce karar verir: grup sohbetleri, özel kişiler ve izinsiz numaralar asla yapay zekâya gönderilmez.
3. Cevabı, kendi sunucumuzda çalışan açık kaynak bir yapay zekâ modeli (Ollama + Qwen) oluşturur. Mesajlar Amerikan bulut yapay zekâ hizmetlerine gönderilmez.
4. **Otomatik silme** (`workflows/datenschutz-loeschung.json`) her gece 03:17'de 30 günden eski kişileri siler.

### Kullanılan açık kaynak yazılımlar

n8n (iş akışları), Ollama (yerel yapay zekâ), Qwen (dil modeli), Whisper (sesli mesajlar).

---

## Deutsch

### Welche Daten, wie lange?

| Daten | Zweck | Löschfrist |
| --- | --- | --- |
| Telefonnummer | Antwort an den Patienten | 30 Tage nach Erstkontakt, jede Nacht automatisch |
| Nachrichtentext | Antwort erstellen | nicht gespeichert (keine Protokolle mit Inhalt) |
| Fotos, Röntgenbilder | Weiterleitung an die Klinik | nicht auf dem Server gespeichert |
| Fehlerprotokolle | Fehlersuche | 14 Tage |
| Widerspruchsliste (RET) | keine weiteren Nachrichten | dauerhaft (gesetzlich nötig) |

### So funktioniert es

1. Die WhatsApp-Nachricht kommt über die offizielle WhatsApp Business Platform von Meta.
2. Der **Gatekeeper** (`workflows/whatsapp-gatekeeper.json`) entscheidet zuerst: Gruppenchats, private Kontakte und nicht freigegebene Nummern gehen nie an die KI.
3. Die Antwort erstellt ein Open-Source-KI-Modell auf unserem eigenen Server (Ollama + Qwen). Nachrichten gehen nicht an amerikanische Cloud-KI-Dienste.
4. Die **automatische Löschung** (`workflows/datenschutz-loeschung.json`) entfernt jede Nacht um 03:17 Uhr Kontakte, die älter als 30 Tage sind.

### Eingesetzte Open-Source-Software

n8n (Workflows), Ollama (lokale KI), Qwen (Sprachmodell), Whisper (Sprachnachrichten).

---

**Hinweis / Not:** Zugangsdaten, Telefonnummern, Server-Adressen und interne IDs wurden entfernt und durch `XXXX` bzw. `DEINE_ID` ersetzt. / Erişim bilgileri, telefon numaraları, sunucu adresleri ve dahili kimlikler kaldırılmış, `XXXX` veya `DEINE_ID` ile değiştirilmiştir.

**Kontakt / İletişim:** Eurasia Code – Cüneyt Kayain, Manavgat/Antalya · eurasia.code@gmail.com
