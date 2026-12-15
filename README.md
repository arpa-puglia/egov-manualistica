<div align="center">

<table>
<tr>
<td align="center" valign="middle"><img src="assets/logo-arpa-puglia.png" alt="ARPA Puglia" height="110"></td>
<td align="center" valign="middle"><img src="assets/logo-snpa.png" alt="SNPA - Sistema Nazionale per la Protezione dell'Ambiente" height="90"></td>
</tr>
</table>

# egov-manualistica

**Manuali utente dei servizi pubblici digitali di ARPA Puglia**

![Licenza](https://img.shields.io/badge/licenza-CC%20BY%204.0-1d5fa6)
![Servizi](https://img.shields.io/badge/servizi-1-2e8b57)
![Formato](https://img.shields.io/badge/formato-PDF-8c1c3a)
![Stato](https://img.shields.io/badge/stato-in%20approvazione-c98a00)

[Servizi](#indice-dei-servizi) · [Licenza](#licenza-e-riuso) · [Informazioni legali](INFORMAZIONI_LEGALI.md) · [Segnalazioni](#segnalazioni) · [Contatti](#contatti)

</div>

---

> **Stato della pubblicazione: in approvazione.** Il repository è in fase di verifica interna: prima della pubblicazione sono richiesti il nulla osta dell'Agenzia, la verifica dei diritti sui documenti e il controllo di accessibilità. Le voci ancora aperte sono indicate come «DA VERIFICARE» in [INFORMAZIONI_LEGALI.md](INFORMAZIONI_LEGALI.md).

## Di cosa si tratta

ARPA Puglia mette a disposizione di cittadini, imprese ed enti diversi **servizi pubblici digitali**. Questo repository raccoglie in un unico punto i **manuali utente** di ciascun servizio, sempre nella **versione aggiornata** e facili da condividere.

Ogni servizio ha la propria scheda e i propri manuali. L'elenco cresce man mano che nuovi servizi vengono pubblicati.

## Indice dei servizi

| Servizio | Per chi | Manuali |
|---|---|---|
| [**CET** – Catasto delle Emissioni Territoriali](#cet--catasto-delle-emissioni-territoriali) | Aziende con emissioni in atmosfera | 1 |

> Altri servizi pubblici verranno aggiunti di seguito.

---

## Servizi

### CET – Catasto delle Emissioni Territoriali

Servizio pubblico di ARPA Puglia per la **comunicazione e la consultazione delle emissioni in atmosfera** sul territorio regionale. Le aziende con emissioni autorizzate vi registrano i propri dati attraverso un portale web dedicato.

| Manuale | Destinatari | Versione | Data | Scarica |
|---|---|---|---|---|
| Manuale utente – Profilo Azienda | Utenti con profilo Azienda | 1.0 | 06/10/2026 | [PDF](manuali/cet/ARPA%20Puglia-CET-Manuale%20utente-Profilo%20Azienda_v1.0_20261006.pdf) |

Scheda completa del documento, con impronta SHA-256 per verificarne l'integrità: [manuali/cet](manuali/cet/README.md).

<sub>[Torna all'indice](#indice-dei-servizi)</sub>

---

## Licenza e riuso

I documenti sono rilasciati con licenza **[Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.it)**.

| Puoi | A condizione di |
|---|---|
| Riusare, adattare e ridistribuire i manuali, anche per fini commerciali | Citare **ARPA Puglia** come fonte, indicare le eventuali modifiche e fornire il collegamento alla licenza |

- Il testo completo è nel file [LICENSE](LICENSE); la citazione suggerita è in [CITATION.cff](CITATION.cff).
- **Restano esclusi** i marchi e i loghi di ARPA Puglia, di SNPA e di terzi.
- I manuali hanno **valore informativo** e non sostituiscono la normativa né i provvedimenti ufficiali. Vedi le [informazioni legali](INFORMAZIONI_LEGALI.md).

## Protezione dei dati e accessibilità

- I documenti non contengono dati personali né credenziali: le schermate usano **dati di prova**.
- Il repository non raccoglie dati dei visitatori oltre a quanto registrato dalla piattaforma che lo ospita.
- I PDF sono pubblicati nel rispetto degli obblighi di accessibilità; è possibile richiedere una versione accessibile. Dettagli in [INFORMAZIONI_LEGALI.md](INFORMAZIONI_LEGALI.md#5-accessibilità).

## Segnalazioni

- **Errori nei contenuti o richieste di aggiornamento:** apri una segnalazione (*Issue*) in questo repository.
- **Dati riservati, personali o credenziali trovati in un documento:** **non usare le segnalazioni pubbliche**, segui le istruzioni in [SECURITY.md](SECURITY.md).

## Come è organizzato

```text
egov-manualistica/
├── manuali/
│   └── cet/                 manuali del servizio CET, con scheda e impronte
│   └── …                    una cartella per ogni servizio
├── assets/                  loghi usati in questa pagina
├── CHANGELOG.md             registro delle modifiche ai documenti
├── CITATION.cff             come citare i documenti
├── INFORMAZIONI_LEGALI.md   titolarità, licenza, privacy, accessibilità, riferimenti normativi
├── LICENSE                  testo completo della licenza CC BY 4.0
├── SECURITY.md              come segnalare dati riservati
└── README.md                questa pagina
```

## Per chi aggiorna i manuali

1. Verificare la **titolarità dei diritti** sul documento e ottenere il **nulla osta** alla pubblicazione.
2. Controllare che il manuale **non contenga** credenziali, dati personali reali o indirizzi interni, e che il PDF sia **accessibile**.
3. Aggiungere il PDF in `manuali/<servizio>/`, con nome `ARPA Puglia-<servizio>-<titolo>_v<versione>_<AAAAMMGG>.pdf`, e aggiornare la scheda del servizio con la sua **impronta SHA-256**.
4. Per un nuovo servizio: creare la cartella e aggiungere una sezione in «Servizi» e una riga nell'«Indice dei servizi».
5. Registrare la modifica in [CHANGELOG.md](CHANGELOG.md) e salvare con un commit descrittivo: le versioni precedenti restano consultabili nella cronologia di Git.

## Contatti

**ARPA Puglia** – Agenzia Regionale per la Prevenzione e la Protezione dell'Ambiente<br>
UOS Sviluppo Informatico e Sistemi Informativi – Transizione Digitale, Open Data e I.A.<br>
Corso Trieste, 27 · 70126 Bari · [www.arpa.puglia.it](https://www.arpa.puglia.it)
