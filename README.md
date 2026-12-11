# Simulatore ICDL – Computer Essentials

Simulatore d'esame per esercitarsi sul modulo **Computer Essentials** dell'ICDL:
domande teoriche a scelta multipla e domande pratiche in un ambiente che riproduce Windows 10.

**Apri il simulatore:** https://ostcorp.github.io/EinaudiCDL-web/

Funziona direttamente nel browser del PC, senza installare nulla e senza registrazione.
Nessun risultato viene salvato o inviato: a fine prova il simulatore mostra dove si è sbagliato.

## Cosa contiene questa repository

- `index.html`: pagina iniziale con i 7 moduli ICDL (per ora è attivo solo Computer Essentials).
- `computer-essentials.html`: il simulatore di Computer Essentials.

Sorgenti e banca domande sono tenuti in una repository privata separata.

## Come si abilita un nuovo modulo

Si aggiunge il file HTML del simulatore del modulo e, in `index.html`, si scrive il suo nome
nel campo `pagina` del modulo nell'elenco `MODULI`.

## Come si aggiorna

Quando il simulatore cambia, si sostituisce `computer-essentials.html` con la nuova versione di
`Simulatore Computer Essentials.html`: GitHub Pages pubblica la modifica in un paio di minuti.
