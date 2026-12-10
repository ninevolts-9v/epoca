# Epoca — rullini d'epoca

Web app che scatta e sviluppa le foto in tredici rullini d'epoca: Leica 1936, Album di famiglia 1938, Kodachrome 1941, Cronaca nera 1945, Stampa sbiadita 1948, Ferraniacolor 1952, Bicromia 1960, Quadricromia 1974, Quotidiano 1975, Compatta 1985, Vacanze 1995, ColorPlus 200, Digicam 2004.
I rullini Bicromia e Vacanze riconoscono le persone con MediaPipe Selfie Segmentation, scaricato al primo uso da cdn.jsdelivr.net (circa 6 MB) e poi eseguito sul telefono.
Le foto vengono elaborate sul telefono e non vengono caricate da nessuna parte.

## Pubblicarla su GitHub Pages

1. Crea un account gratuito su github.com (se non ce l'hai).
2. In alto a destra: **+ → New repository**. Nome: `epoca`. Visibilità: **Public**. Poi **Create repository**.
3. Nella pagina del repository vuoto clicca il link **uploading an existing file**.
4. Trascina dentro **tutti i file di questa cartella** (non lo zip): `index.html`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `LEGGIMI.md`. Poi **Commit changes**.
5. Vai in **Settings → Pages**. In **Build and deployment → Source** scegli **Deploy from a branch**, poi branch **main** e cartella **/(root)**. **Save**.
6. Dopo uno o due minuti, in cima alla stessa pagina compare l'indirizzo: `https://TUONOME.github.io/epoca/`.

## Usarla sul telefono

- Apri l'indirizzo con Safari (iPhone) o Chrome (Android) e consenti l'accesso alla fotocamera.
- iPhone: **Condividi → Aggiungi alla schermata Home**. Android: menu **⋮ → Aggiungi a schermata Home** (o **Installa app**).
- Nel mirino vedi già lo stile. Dopo lo scatto puoi cambiare pellicola e la stessa foto si risviluppa.
- **Salva** apre il menu di condivisione: scegli **Salva immagine** per metterla nel Rullino.
- Per la massima qualità: scatta con la fotocamera del telefono e apri la foto da **Galleria**.

## Aggiornarla

Per caricare una nuova versione ripeti il punto 3–4 con il file modificato: GitHub sostituisce quello vecchio e il sito si aggiorna da solo in un paio di minuti.
