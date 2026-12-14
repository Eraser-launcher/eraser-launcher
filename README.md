<p align="center"><img src="immagini/titolo.png" alt="Eraser Launcher" width="820"></p>

**Eraser Launcher** installa e tiene aggiornate le app di Eraser con un clic: una finestra con tutte le app,
la versione che hai e l'ultima uscita, e i pulsanti **Installa**, **Aggiorna** e **Rimuovi**.

<p align="center">
  <a href="https://github.com/eraser-launcher/eraser-launcher/releases/latest/download/Eraser-Launcher-x86_64.AppImage">
    <img src="immagini/scarica-linux.png" alt="Scarica Eraser Launcher per Linux" width="420">
  </a>
  <br><sub>Windows: in arrivo.</sub>
</p>

## Come si installa

1. **Scarica** il file con il pulsante qui sopra.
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
4. **Installa** quelle che vuoi. Se un'app ha bisogno di pacchetti del sistema, il launcher ti chiede la
   password del computer.

Gli aggiornamenti li vedi nel launcher (pulsante *Aggiorna*, o *Aggiorna tutto*); si aggiorna da solo anche
il launcher.

## Domande

- **Su che sistemi funziona?** Linux a 64 bit recente: Ubuntu 22.04 o successivo, Linux Mint 21+, Debian 12+,
  Fedora, Bazzite, Arch/CachyOS. Alcune app funzionano solo su certi sistemi: il launcher lo indica.
- **La richiesta di accesso è pubblica?** Compare nella pagina *Issues* di questo repository con il tuo nome
  GitHub (che è già pubblico) e si chiude quando Eraser risponde. Nient'altro.
- **I miei dati?** Il launcher non salva password. L'accesso a GitHub resta sul tuo computer (lo gestisce il
  programma ufficiale di GitHub, *gh*, incluso nel launcher). Quando togli un'app, i tuoi file restano.
- **Come lo tolgo?** Cancella `~/.local/share/eraser-launcher` e la voce *Eraser Launcher* dal menu
  (`~/.local/share/applications/eraser-launcher.desktop`).

<sub>Dentro il launcher: Python, Qt/PyQt6 (GPL) e GitHub CLI (MIT). Caratteri Orbitron e Rajdhani (SIL OFL).</sub>
