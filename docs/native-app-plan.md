# Da PWA ad app Android nativa — piano di lavoro

## Stato attuale
L'app è una single-page HTML statica (`index.html`) che usa Chart.js e la libreria `xlsx` via CDN. L'utente carica un file `.xlsx`, i dati vengono parsati ed elaborati in memoria. Non c'è backend e non c'è persistenza dei dati tra sessioni (nessun localStorage/IndexedDB). È registrata come PWA (manifest + service worker) e pubblicata via GitHub Pages.

## Requisiti raccolti
- Solo Android come target (Play Store o APK diretto, niente iOS/Apple)
- Funzionalità native desiderate: accesso a camera/sensori, notifiche push native, integrazione di sistema (widget, share)

## Approccio scelto: Capacitor (wrapper nativo) invece di React Native/Flutter
L'app è una dashboard statica, non un'app con interazioni complesse: non ha senso riscrivere la UI in un framework cross-platform. Capacitor consente di riusare ~95% del codice attuale mantenendo accesso pieno ai plugin nativi (camera, notifiche, share, filesystem).

## Piano di lavoro

1. **Setup progetto nativo (0.5-1 giorno)**
   - Installare Capacitor, inizializzare progetto Android (richiede Android Studio + SDK)
   - Wrappare `index.html` come WebView nativa

2. **Persistenza dati reale (1-2 giorni) — necessaria**
   - Oggi non c'è storage persistente: serve passare da "carica xlsx ogni volta" a SQLite/IndexedDB locale
   - Plugin: `@capacitor-community/sqlite` o IndexedDB nativo nella WebView

3. **Scansione scontrini via camera (2-4 giorni)**
   - Plugin `@capacitor/camera` per acquisizione foto
   - OCR per estrarre importo/data (es. Tesseract.js o ML Kit) — parte più incerta in termini di tempo
   - Se basta "scatta e allega foto" senza estrazione automatica: ~0.5 giorno

4. **Notifiche push (1-2 giorni)**
   - Plugin `@capacitor/push-notifications` + Firebase Cloud Messaging (gratuito)
   - Da decidere: notifiche locali (promemoria programmati, no backend) vs push da server (richiederebbe un backend che oggi non esiste)

5. **Widget home screen / share (1-3 giorni)**
   - Widget Android = codice Kotlin nativo separato dalla WebView, non gestito automaticamente da Capacitor
   - Share sheet (es. condividi export xlsx) è semplice via `@capacitor/share`

6. **Build, firma, distribuzione (0.5-1 giorno)**
   - Generare keystore, build APK firmato, oppure pubblicazione su Play Store (account dev $25 one-time + privacy policy se richiede permessi camera/notifiche)

## Stima totale
6-13 giorni di lavoro, in base a quanto "smart" deve essere l'OCR scontrini e al canale di distribuzione (APK diretto vs Play Store review).

## Prossimo passo
Punto critico da chiarire: scope dell'OCR scontrini (variabilità più alta nella stima). Le fondamenta indispensabili in ogni caso sono i punti 1-2 (setup Capacitor + storage locale).
