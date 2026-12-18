# Licenze e attribuzioni di terze parti

La licenza MIT in `LICENSE` è la licenza scelta per il progetto DCSSF. Si applica ai contenuti originali del progetto nella misura in cui siano licenziabili e non abbiano un avviso diverso. Non sostituisce né modifica gli avvisi incorporati nei componenti di terze parti: per quei file valgono gli avvisi e le licenze specifici elencati qui e conservati nei sorgenti. I testi di licenza disponibili sono raccolti in `LICENSES/`.

## Componenti con licenza MIT

- `mtfa_libraries/QrCode.cpp`, `QrCode.hpp`, `QrSegment.cpp`, `QrSegment.hpp`, `BitBuffer.cpp`, `BitBuffer.hpp`: Project Nayuki; licenza MIT e copyright conservati negli stessi file.
- `mtfa_libraries/json.hpp`: Niels Lohmann, MIT; il file incorpora anche codice e avvisi CC0-1.0 e MIT di componenti interni, conservati nel file.
- `mtfa_libraries/http_parser.c`, `http_parser.h`: Joyent, Inc. e altri contributori Node; licenza MIT completa incorporata nei file.
- `mtfa_libraries/easylogging++.h`: muflihun.com, Easylogging++ v9.84; l’intestazione dichiara MIT e conserva autore e URL del progetto. Il testo MIT generico è in `LICENSES/MIT.txt`.
- `mtfa_libraries/mtfa_threadpool.h`: Barak Shoshany; MIT. L’intestazione richiede inoltre un collegamento al repository `https://github.com/bshoshany/thread-pool` nel codice e nella documentazione; il collegamento è conservato nell’intestazione e questa nota soddisfa il riferimento documentale.
- `mtfa_scm/mtfa/base64.scm`, `sha-1.scm`: Göran Weinholt; MIT, avvisi completi conservati nei file.

## Altre licenze e avvisi

- `mtfa_scm/mtfa/compress.scm`: Daniel Hartwig; GNU GPL versione 3 o successiva. Avviso nel file; testo GPL-3.0 in `LICENSES/GPL-3.0.txt`.
- `mtfa_libraries/ULL_Rng.cpp`: commento contenente codice xorgens v3.05 di R. P. Brent sotto GNU GPL versione 2. Il blocco è commentato ma viene distribuito nel sorgente; avviso conservato e testo in `LICENSES/GPL-2.0.txt`. Va chiarito prima della pubblicazione se il blocco sia necessario o debba essere rimosso dal candidato.
- `mtfa_libraries/InfInt.h`: Sercan Tutar; Mozilla Public License 2.0. Avviso conservato; testo in `LICENSES/MPL-2.0.txt`.
- `mtfa_libraries/pstream.h`, `mtfa_shared_mutex.h`, `mtfa_shared_mutex.cpp`: Jonathan Wakely e Howard Hinnant; Boost Software License 1.0. Avvisi conservati; testo in `LICENSES/BSL-1.0.txt`.
- `guile-development/mtfa_gfx.cpp`: codice didattico di Douglas Thain, Creative Commons Attribution 4.0 International. L’intestazione conserva attribuzione e URL del corso; testo in `LICENSES/CC-BY-4.0.txt`.
- `mtfa_libraries/pool.hpp`: Vivien Oddou; intestazione dichiara WTFPL e include una concessione permissiva e una clausola di esclusione garanzie. Avviso conservato; testo WTFPL in `LICENSES/WTFPL-2.0.txt`.

## Blocco di revisione licenza

`mtfa_libraries/hashmap.hpp` attribuisce il codice a Lightness1024!/V. Oddou e riporta il testo della licenza zlib, ma aggiunge anche restrizioni che vietano di cambiare licenza e di redistribuire varianti sotto MIT, BSD, GPL o qualunque altra licenza. Queste condizioni sono atipiche e non coincidono con il testo standard zlib. Il file è stato mantenuto invariato per preservare il candidato, ma la sua redistribuzione e il rapporto con la licenza MIT scelta per la radice richiedono una decisione esplicita prima di una pubblicazione. Non considerare `LICENSE` una rimozione o una sostituzione delle restrizioni in questo file.
