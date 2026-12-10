# Träningslogg – fristående app

Fungerar helt utan Claude. Passen sparas i telefonens webbläsare (localStorage), appen fungerar offline efter första besöket och kan installeras som en app på Android.

## Filer
- `index.html` – hela appen
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` – gör att den kan installeras som app
- `sw.js` – gör att den fungerar utan nät

## Lägga upp den
Kopiera hela mappen till valfri webbserver. **HTTPS krävs** för att Android ska erbjuda installation och offline-läge.

Exempel med nginx på egen server (med befintligt certifikat):

```nginx
location /traningslogg/ {
    alias /var/www/traningslogg/;
    types { application/manifest+json webmanifest; }
}
```

```bash
sudo mkdir -p /var/www/traningslogg
sudo cp index.html manifest.webmanifest sw.js icon-192.png icon-512.png /var/www/traningslogg/
```

Gratis alternativ: lägg filerna i ett GitHub-repo och slå på GitHub Pages (ger HTTPS automatiskt).

## Installera på telefonen
1. Öppna adressen i Chrome, t.ex. `https://din-domän/traningslogg/`
2. Meny ⋮ → **Installera app** (eller **Lägg till på startskärmen**)

## Backup
Datan ligger bara på telefonen. Under fliken **Utveckling** finns **Exportera backup** (sparar en .json-fil) och **Importera backup** (läser in en sådan fil, t.ex. på en ny telefon). Ta en backup då och då.

Rensar du webbplatsdata i Chrome för adressen försvinner loggen – importera då senaste backupen.

## Uppdatera appen
Byt ut `index.html` på servern. Ändra gärna `CACHE`-namnet i `sw.js` (t.ex. `traningslogg-v2`) så att telefonen hämtar den nya versionen direkt.
