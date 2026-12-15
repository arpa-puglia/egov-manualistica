# CET – Catasto delle Emissioni Territoriali

Manuali utente del servizio pubblico CET.

## Manuale utente – Profilo Azienda

| Voce | Valore |
|---|---|
| File | `ARPA Puglia-CET-Manuale utente-Profilo Azienda_v1.0_20261006.pdf` |
| Versione | 1.0 |
| Data del documento | 06/10/2026 |
| Destinatari | Utenti con profilo Azienda |
| Formato e dimensione | PDF, 10.316.588 byte |
| Impronta SHA-256 | `ac8b131e43bb6980802eda3ab14c4529b25a9c412067328c926abb832c965ffd` |
| Licenza | CC BY-NC 4.0 |
| Titolarità dei diritti | **DA VERIFICARE** (vedi [Informazioni legali](../../INFORMAZIONI_LEGALI.md)) |
| Accessibilità del PDF | **Non conforme** (verifica tecnica del 15/12/2026, vedi sotto) |
| Nulla osta alla pubblicazione | **In attesa** |

L'impronta SHA-256 permette di verificare che il file scaricato coincida con quello pubblicato:

```powershell
Get-FileHash -Algorithm SHA256 "ARPA Puglia-CET-Manuale utente-Profilo Azienda_v1.0_20261006.pdf"
```

## Verifica di accessibilità del PDF (15/12/2026)

Verifica **tecnica automatica** sulla struttura del file, non un collaudo completo secondo PDF/UA o WCAG: non sono stati valutati contrasto dei colori, leggibilità e ordine di lettura effettivo.

| Controllo | Esito | Note |
|---|---|---|
| Documento «con tag» (struttura logica: `StructTreeRoot`, `MarkInfo`) | **Non superato** | Il file è privo di tag: i lettori di schermo non ricevono titoli, elenchi, tabelle né ordine di lettura |
| Lingua del documento (`/Lang`) | **Non superato** | Non dichiarata: la sintesi vocale può leggere l'italiano con la pronuncia sbagliata |
| Titolo nei metadati | Superato in parte | Presente, ma non impostato per essere mostrato nella barra del titolo (`DisplayDocTitle`) |
| Segnalibri (`Outlines`) | **Non superato** | Assenti, in un documento di 39 pagine |
| Collegamenti interattivi | **Non superato** | Nessun collegamento: indice e indirizzi web non sono cliccabili |
| Testo alternativo delle immagini | **Non superato** | Il documento contiene molte schermate (numerosi oggetti immagine) e non risulta testo alternativo |
| Testo selezionabile (non scansione) | Superato | Il testo è presente come testo, con font incorporati |
| Cifratura che impedisce la lettura assistita | Superato | Nessuna cifratura |

**Causa probabile:** il PDF risulta generato da Word con l'esportazione di macOS (il campo Producer indica macOS), che di norma non produce un PDF con tag.

**Interventi richiesti sul documento sorgente (Word):**
1. Applicare gli stili di titolo (Titolo 1, 2, 3) e usare elenchi e tabelle reali con riga di intestazione.
2. Impostare la lingua del documento su italiano.
3. Aggiungere il testo alternativo alle schermate, o contrassegnarle come decorative.
4. Generare l'indice con collegamenti.
5. Esportare in PDF con l'opzione «Tag di struttura del documento per l'accessibilità» (Word per Windows: *Salva con nome → PDF → Opzioni*) e con il titolo mostrato nella barra del titolo.
6. Ricontrollare il PDF con un verificatore (Controllo accessibilità di Acrobat o PAC) e riportare qui l'esito.

**Conseguenza per la pubblicazione:** fino alla correzione il manuale non va indicato come accessibile; chi ne ha bisogno può richiedere una versione accessibile ai contatti del README.
