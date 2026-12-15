# RGB R4 BLE Studio

App Android per controllare via **Bluetooth Low Energy** una striscia di **6 LED RGB** collegata a una scheda **Arduino UNO R4 WiFi**.

L'interfaccia è una web app impacchettata in un APK con [Capacitor](https://capacitorjs.com/). Il Bluetooth usa il plugin nativo [`@capacitor-community/bluetooth-le`](https://github.com/capacitor-community/bluetooth-le), perché Web Bluetooth non funziona nella WebView di Android. L'APK viene compilato da GitHub Actions.

## Funzioni

- Connessione BLE al dispositivo `RGB-R4-BLE`
- Anteprima in tempo reale dei 6 LED nell'app
- Modalità: Fisso, Fade, Strobo, Police 3+3, Pulse, Off
- 8 colori preset, selettore colore e slider R/G/B
- Velocità animazione regolabile (15 - 500 ms)
- Strobo a colore singolo o multicolore

## Scaricare l'APK

1. Apri la scheda **Actions** e clicca l'ultima esecuzione con la spunta verde.
2. In fondo, in **Artifacts**, scarica `RGB-R4-BLE-Studio-apk`.
3. Scompatta lo zip: dentro c'è `app-debug.apk`.

## Uso

1. Accendi l'Arduino con lo sketch BLE caricato.
2. Apri l'app e premi **Connetti BLE**.
3. Concedi il permesso **Dispositivi nelle vicinanze** (Android 12+). Su Android 11 o precedente servono il permesso Posizione e la Posizione attiva.
4. Scegli il dispositivo `RGB-R4-BLE` dall'elenco.

## Protocollo BLE

| Elemento | Valore |
|----------|--------|
| Nome dispositivo | `RGB-R4-BLE` (l'app cerca i nomi che iniziano con `RGB-R4`) |
| Service UUID | `19b10000-e8f2-537e-4f6c-d104768a1214` |
| Characteristic UUID | `19b10001-e8f2-537e-4f6c-d104768a1214` (scrittura) |

L'app scrive stringhe di testo UTF-8 nella characteristic:

| Comando | Significato |
|---------|-------------|
| `RGB:255,40,120` | Colore fisso |
| `MODE:STATIC` / `FADE` / `STROBE` / `POLICE` / `PULSE` | Modalità luce |
| `OFF` | Spegni |
| `SPD:70` | Velocità in millisecondi |
| `MULTI:0` / `MULTI:1` | Strobo a colore singolo o multicolore |

## Struttura

```
├── .github/workflows/apk.yml   # compilazione APK
├── scripts/patch-manifest.js   # aggiunge i permessi Bluetooth
├── src/ble.js                  # carica il plugin BLE
├── www/index.html              # interfaccia
├── capacitor.config.json
└── package.json
```
