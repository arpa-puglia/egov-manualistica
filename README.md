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

</div>

---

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

<sub>[Torna all'indice](#indice-dei-servizi)</sub>

---

## Come è organizzato

```text
egov-manualistica/
├── manuali/
│   └── cet/       manuali del servizio CET
│   └── …          una cartella per ogni servizio
├── assets/        loghi usati in questa pagina
├── LICENSE        testo completo della licenza CC BY 4.0
└── README.md      questa pagina
```

## Per chi aggiorna i manuali

1. Aggiungere il PDF nella cartella del servizio, `manuali/<servizio>/`, con nome `ARPA Puglia-<servizio>-<titolo>_v<versione>_<AAAAMMGG>.pdf`.
2. Per un nuovo servizio: creare la cartella e aggiungere una sezione in «Servizi» e una riga nell'«Indice dei servizi».
3. Salvare con un commit descrittivo: le versioni precedenti restano consultabili nella cronologia di Git.
4. Prima della pubblicazione, controllare che il manuale **non contenga** credenziali, dati personali reali o indirizzi interni.

## Licenza

I documenti sono rilasciati con licenza **[Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.it)**.

Puoi **riusare, adattare e ridistribuire** i manuali, anche per fini commerciali, a condizione di **citare ARPA Puglia come fonte** e di **indicare le eventuali modifiche**. Il testo completo è nel file [LICENSE](LICENSE). Restano esclusi dalla licenza i marchi e i loghi di ARPA Puglia e di terzi.

## Contatti

**ARPA Puglia** – Agenzia Regionale per la Prevenzione e la Protezione dell'Ambiente<br>
UOS Sviluppo Informatico e Sistemi Informativi – Transizione Digitale, Open Data e I.A.<br>
Corso Trieste, 27 · 70126 Bari · [www.arpa.puglia.it](https://www.arpa.puglia.it)
