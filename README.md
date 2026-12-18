# DCSSF — Distributed Cooperative Systems Security Framework

**Codice sorgente, Makefile e moduli Guile**

DCSSF è un framework per applicare policy alle richieste applicative e correlare eventi osservati in servizi che partecipano a workflow distribuiti. Il runtime combina un percorso inline, che valuta la richiesta prima dell’inoltro, con elaborazioni asincrone degli eventi osservati.

Questo repository raccoglie i sorgenti dei componenti DCSSF e MTFA necessari allo sviluppo e alla compilazione. Non è il pacchetto dei laboratori per studenti: manuali, fixture didattiche e servizi sintetici sono distribuiti separatamente.

## Componenti

```text
.
├── va/                 Runtime DCSSF, parser, scanner e motore
├── mtfa_libraries/     Librerie C++ condivise
├── guile-development/  Estensioni native e integrazione Guile/C++
└── mtfa_scm/mtfa/      Moduli Scheme/Guile
```

I Makefile usano percorsi relativi per i componenti interni. I sorgenti Flex e Bison (`.l` e `.y`) sono versionati; gli output generati vengono ricreati durante la compilazione e sono esclusi da Git.

## Dipendenze

Le dipendenze dipendono dai componenti e dai target compilati. Il sistema richiede una toolchain C/C++ con `make`; per il parser servono Flex e Bison. I Makefile e i sorgenti fanno inoltre riferimento a librerie quali Guile, MySQL client, Hyperscan, curl, PCRE2 e libevent.

Alcuni moduli nativi richiedono dipendenze aggiuntive, tra cui PHTree, ONVIF/GSOAP, LibInterpolate e, per le funzioni grafiche o di visione, OpenCV, CUDA e ZED. Installa gli header e le librerie di sviluppo corrispondenti ai target che intendi compilare. Le dipendenze non sono vendorizzate in questo repository.

I Makefile prevedono percorsi configurabili, tra cui:

- `MTFA_GUILE_ROOT`
- `MTFA_GUILE_SITE_DIR`
- `DCSSF_DEPLOYED_GUILE_DIR`
- `MTFA_DETECTOR_DIR`
- `MTFA_DRAWING_LIBRARY`

Imposta questi valori in base all’installazione locale e alle funzionalità abilitate. Esamina i Makefile dei singoli componenti per i dettagli e gli eventuali override supportati.

## Compilazione

Dalla radice del repository, la sequenza coerente con le dipendenze interne è:

```sh
make -C mtfa_libraries
make -C va
make -C guile-development
make -C mtfa_scm/mtfa
```

I singoli componenti hanno Makefile autonomi. La compilazione di `va` usa `mtfa_libraries`; `guile-development` usa le librerie MTFA e gli header del runtime. L’ultimo Makefile prepara i moduli Scheme/Guile.

Verifica prima di ogni build che le dipendenze siano installate e che i percorsi configurabili corrispondano al tuo ambiente. La sequenza descrive le relazioni statiche tra i Makefile: non costituisce una dichiarazione di build qualificata su ogni distribuzione o configurazione.

## File generati e pulizia del repository

`.gitignore` esclude gli output di compilazione previsti dai Makefile, fra cui file oggetto e dipendenze, librerie ed eseguibili generati, output Flex/Bison e bytecode Guile. I file sorgente e i Makefile restano versionati. Il bytecode `.go` è ignorato solo nella cartella dei moduli Guile, non globalmente.

Non versionare configurazioni locali, credenziali, log o output di build. Prima di aggiungere nuovi artefatti, controlla se sono sorgenti necessari o prodotti rigenerabili.

## Licenze

Il codice del progetto è distribuito secondo la licenza MIT presente in [`LICENSE`](LICENSE), salvo i file che riportano una licenza o un avviso diverso. Il repository contiene componenti con licenze e condizioni proprie: consulta [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) e conserva gli avvisi presenti nei singoli file.

La licenza MIT alla radice non sostituisce né modifica i termini dei componenti di terze parti. In particolare, `mtfa_libraries/hashmap.hpp` mantiene il proprio avviso e le condizioni aggiuntive documentate nel file delle note.

## Autore

Franco Arcieri — DCSSF, Distributed Cooperative Systems Security Framework.
