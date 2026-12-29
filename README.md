<p align="center"><img src="immagini/titolo.png" alt="Eraser Launcher" width="820"></p>

**Eraser Launcher** installa e tiene aggiornate le app di Eraser con un clic: una finestra con tutte le app,
la versione che hai e l'ultima uscita, e i pulsanti **Installa**, **Aggiorna** e **Rimuovi**.

<p align="center">
  <a href="https://github.com/eraser-launcher/eraser-launcher/releases/latest/download/Eraser-Launcher-x86_64.AppImage">
    <img src="immagini/scarica-linux.png" alt="Scarica Eraser Launcher per Linux" width="420">
  </a>
  <a href="https://github.com/eraser-launcher/eraser-launcher/releases/download/v1.23.2/Eraser-Launcher-Setup.exe">
    <img src="immagini/scarica-windows.png" alt="Scarica Eraser Launcher per Windows" width="420">
  </a>
</p>

## Come si installa

### Windows

1. **Scarica** `Eraser-Launcher-Setup.exe` con il pulsante azzurro qui sopra e **aprilo**.
2. Se compare *«Windows ha protetto il PC»*: premi **Ulteriori informazioni** → **Esegui comunque**
   (succede con i programmi nuovi non ancora «conosciuti» da Microsoft).
3. **Avanti → Installa**: non servono permessi da amministratore. Il launcher si apre da solo e lo ritrovi
   nel menu Start come *Eraser Launcher*.

La versione per Windows è ferma alla 1.23.2. Su Windows, per ora, ci sono **Soul Spark**, **Tidy My Cloud** e **Transcriber** (che usa
VoiceStudio per Windows); le altre app sono solo per Linux.

### Linux

1. **Scarica** il file con il pulsante giallo qui sopra.
2. **Aprilo con un doppio clic.**
   - Se il sistema chiede se renderlo eseguibile, rispondi di sì.
   - Su Ubuntu/Mint, se non parte: tasto destro sul file → *Proprietà* → *Permessi* → spunta
     *Consenti l'esecuzione come programma*, poi di nuovo doppio clic.
3. Fatto: il launcher **si installa da solo** e da ora lo trovi nel menu delle applicazioni come
   *Eraser Launcher*. Il file scaricato puoi cancellarlo.

## La prima volta

Le app non sono pubbliche: le vede solo chi è stato invitato. Il launcher ti guida passo passo.

1. **Accedi con GitHub**: se hai già un account GitHub usa quello; se no, *Crea un account* (è gratis).
   Si apre il browser: incolla il codice che vedi nel launcher e autorizza.
2. **Chiedi l'accesso**: un clic su *Chiedi l'accesso* ed Eraser riceve la richiesta nel suo launcher.
3. **Accetta l'invito**: appena Eraser ti invita, nel launcher compare *Accetta invito*. Un clic e vedi le app.
4. **Installa** quelle che vuoi. Su Linux, se un'app ha bisogno di pacchetti del sistema, il launcher ti chiede
   la password del computer.

Gli aggiornamenti li vedi nel launcher (pulsante *Aggiorna*, o *Aggiorna tutto*); si aggiorna da solo anche
il launcher.

## Domande

- **Su che sistemi funziona?** Windows 10 e 11 (64 bit) e Linux a 64 bit recente: Ubuntu 22.04 o successivo, Linux Mint 21+, Debian 12+,
  Fedora, Bazzite, Arch/CachyOS. Alcune app funzionano solo su certi sistemi: il launcher lo indica.
- **La richiesta di accesso è pubblica?** Compare nella pagina *Issues* di questo repository con il tuo nome
  GitHub (che è già pubblico) e si chiude quando Eraser risponde. Nient'altro.
- **I miei dati?** Il launcher non salva password. L'accesso a GitHub resta sul tuo computer (lo gestisce il
  programma ufficiale di GitHub, *gh*, incluso nel launcher). Quando togli un'app, i tuoi file restano.
- **Come lo tolgo?** Windows: *Impostazioni → App → Eraser Launcher → Disinstalla* (lo stesso per ogni app).
  Linux: cancella `~/.local/share/eraser-launcher` e la voce *Eraser Launcher* dal menu
  (`~/.local/share/applications/eraser-launcher.desktop`).

## Sostienimi

Se le app ti sono utili, puoi offrirmi un caffè ☕

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/eraser117)

<sub>Windows SmartScreen può avvisare perché l'installatore non è firmato con un certificato a pagamento: è normale
per i programmi piccoli. Dentro il launcher: Python, Qt/PyQt6 (GPL) e GitHub CLI (MIT). Caratteri Orbitron e Rajdhani (SIL OFL).</sub>
