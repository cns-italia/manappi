# Manappi

Sito di Manappi, software su misura per piccole attività. È una pagina statica: non c'è nulla da compilare.

- `public/`: il sito. La pagina è `public/index.html`.
- `logo/`: il logo in PNG e SVG.
- `netlify.toml`: dice a Netlify di pubblicare la cartella `public`.

Per provarlo in locale:

    npx serve public

Il numero WhatsApp si trova in `public/index.html` in due punti: la costante `WHATSAPP` e il link nella sezione contatti.

Le modifiche caricate su `main` vanno online da sole su https://manappi.netlify.app.
