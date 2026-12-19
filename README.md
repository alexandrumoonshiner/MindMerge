# MindMerge 1.0 (desktop-first)
Versiune candidată pentru validare — 18.12.2026

## Instalare pe PC
1. Creează un repository **MindMerge**, separat de MindCapture.
2. Extrage arhiva. Încarcă în rădăcina repository-ului fișierele index.html, app.js, style.css, transfer.js, manifest.webmanifest, sw.js și cele două iconuri PNG. Fișierele nu sunt în subfoldere.
3. Settings → Pages → Deploy from a branch → main → / (root). După deployment, deschide URL-ul Pages. Nu deschide direct index.html de pe disc; folosește HTTPS sau localhost.
4. Commit sugerat: `MindMerge 1.0 - local encrypted consolidation`.

## Flux
- Din fiecare dispozitiv MindCapture 5.0: Data → Export pentru MindMerge. Aceeași parolă, pentru toate fișierele .mcbak.
- Transferă fișierele pe PC. Drag & drop sau Alege fișiere, introdu parola, Verifică fișierele.
- Verifică rezultatul. Duplicatele identice după ID se elimină. Dacă același ID are valori diferite, alege explicit varianta. Detaliile se afișează numai în conflict. Un fișier invalid blochează consolidarea până la eliminarea explicită sau verificarea reușită.
- Confirmă aceeași parolă de ieșire și Generează fișierul consolidat. În fiecare MindCapture: Data → Import consolidat. Importul este reuniune, nu înlocuire. La runda următoare poți adăuga consolidatul anterior.
- Sesiune nouă curăță datele din interfață și parolele din memorie. Fișierele-sursă nu sunt modificate. Fișierele criptate și parolele nu sunt trimise către server.
- Limite: 50 MB/fișier și 250 MB cumulat; rezultatul criptat trebuie să respecte și limita de fișier.
- Nu publica exporturi .mcbak sau parole în GitHub. Fără recuperarea parolei. Fără propagarea ștergerilor. Nu păstrează schițele din device-backup, ci doar proiecția înregistrărilor închise.

## Compatibilitate
MindCapture 5.0 și MindMerge 1.0 utilizează exact același transfer.js. AES-256-GCM, derivare PBKDF2-SHA256 (600.000 iterații) și salt/IV aleatoare la fiecare fișier. Formatul v4.1 JSON necriptat se migrează mai întâi în MindCapture 5.0; nu este intrare pentru MindMerge.
Testele JavaScript/Node includ fixture exclusiv sintetică și verificarea interoperațională. Browserul real, instalarea PWA/offline și deploymentul GitHub Pages trebuie validate înainte de utilizarea pe date unice.
