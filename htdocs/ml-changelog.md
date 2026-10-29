# CHANGELOG FOR ML-DOLIBARR [DOLIBARR ERP CRM](https://www.dolibarr.org)

## [ml 4.0.0] - 2026-10-29

### Changed

- Aggiornamento base Dolibarr da versione 20.0.4 a 22.0.5
- Portate le personalizzazioni core MainLab alla versione 22.0.5 (base: diff update20 vs 20.0.4, 5 file PHP:
  accountancy/bookkeeping/listbyaccount.php, comm/propal/card.php, compta/facture/card.php, expedition/list.php,
  product/ajax/products.php), con i marker `BEGIN/END INJECTED CODE` e `/* **** INJECTED: … */`
- Verifica delle modifiche core documentate in `core_updates.md` contro la 22.0.5 (righe del tree 22.0.5 con patch):

| Voce | Esito | Evidenza (22.0.5) |
|---|---|---|
| Limite ricerca prodotti | applicata | `product/ajax/products.php:339` `select_produits_list(0, $htmlname, $type, 100 /* **** INJECTED: limit 100 */, …)`; la 22 ha introdotto `getDolGlobalInt('PRODUIT_LIMIT_SIZE', 1000)`, che limita a 1000 e non a 100 |
| MARLT-123 eliminazione sconto globale (`core/class/discount.class.php`) | risolta upstream | `core/class/discount.class.php:454` e `:469` `$sql .= " WHERE type IN (".$this->db->sanitize(…).") AND rowid = …` (parentesi spaiata assente) |
| Ridenominazione riferimenti spedizioni (`c8d3b3b`) | risolta upstream | `expedition/class/expedition.class.php:992-993` `} elseif (!empty($this->ref)) { $numref = $this->ref;` |
| Estensione Bookkeeping (`648c813`) | applicata | `accountancy/bookkeeping/listbyaccount.php:162-172` `$object = new MlBookKeeping($db);` e `:1628-1632` `$parameters['index'] = $i;` |
| Hook post importazione (`73fb8a6`): inizializzazione hook manager | risolta upstream | `imports/import.php:50` `$hookmanager->initHooks(array('imports'));` |
| Hook post importazione (`73fb8a6`): hook `doAfterImport` | non più necessaria | assente in 22.0.5 (in `imports/import.php` solo `ImportInsert`/`AfterImportInsert`, righe 1927-1949 e 2350-2373) e già assente in update19/update20; unico implementatore `mlimportproduct` (`class/actions_mlimportproduct.class.php:410`), il cui corpo non ha effetti (`return 0;`, resto commentato) |
| Hook e filtri lista spedizioni | applicata | `expedition/list.php:68-88` (ripristino filtri da sessione), `:114-116`, `:255-257`, `:747-751` `executeHooks('printFieldListJoin', …)`, `:1057-1059` |
| Modifica termini di pagamento su note di credito (`5a50759`) | applicata | `compta/facture/card.php:5382` `if (/* $object->type != Facture::TYPE_CREDIT_NOTE && --INJECTED-- */ $action != 'editconditions' && $usercancreate) {` e `:5388-5399` |
| Hook card creazione preventivi (`00a731c`) | applicata | `comm/propal/card.php:2548-2560` `executeHooks('addExtraDataToCard', $parameters, $object, $action)` |
| Carattere `/` nei codici prodotto | risolta upstream | `product/class/product.class.php:929`, `:965`, `:1389` `if (getDolGlobalInt('MAIN_SECURITY_ALLOW_UNSECURED_REF_LABELS')) { $this->ref = trim($this->ref);` (richiede la costante a 1) |

- Modulo fattureelettronicheita aggiornato a 23.0.19
- Registrato il submodulo mlsupplierproductsearch
- Inclusi mlcrmaddon LDLD-11 e mlpropaleaddon MARLT-203
- Branch develop avanzato in fast-forward a upstream 22.0.5 in locale (push su origin ancora da eseguire)
- Richiede PHP 8.4

## [ml 3.0.0] - 2026-05-27

### Changed

- Aggiornamento base Dolibarr da versione 19.0.4 a 20.0.4
- Portate le personalizzazioni core MainLab alla versione 20.0.4
- Submoduli personalizzati mantenuti alle stesse versioni di ml-develop-update19
- Branch develop resettato a upstream 20.0.4

## [ml 2.0.0] - 2026-05-22

### Changed

- Aggiornamento base Dolibarr da versione 18.0.3 a 19.0.4
- Portate le personalizzazioni core MainLab alla versione 19.0.4
- Submoduli personalizzati mantenuti alle stesse versioni di ml-develop
- Branch develop resettato a upstream 19.0.4

## [ml 1.6.0] - 2023-11-03

- Aggiornamento submodules
- Sync alla versione Dolibarr 18.0.3

## [ml 1.5.0] - 2023-02-07

### Fixed

- Blocchi contrassegnati come nascosti ora non appaiono nel PDF assieme alle righe figlie
- Creazione ordini fornitore da ordini cliente, per fonitori esteri ora l'iva indicata è a zero

### Modified

- Revisione indicazioni di pagamento con bonifico, ripristinata l'indicazione della banca nel piè pagina in PDF
- Sui soggetti esteri bypassato controllo sulla congruenza della p.iva e/o cf

### Added

- Aggiunta codice CUC nei flussi RIBA solo per una banca specifica (Valsabbina)
- NUova gestione delle eccezioni ai termini di pagamento per posticipare pagamenti per dati clienti e mesi specifici
- Nuovo modulo FE con blocco modifica fatture già inviate a SDI
- Nuovi report ad uso amministrativo valorizzazione righe ordini evadibili e valorizzazione righe DDT evase
- Gestioni dichiarazioni di intento
- Inserimento dati dichiarazioni di intento nel flusso XML della fattura e e nella stampa PDF

## [ml 1.4.0] - 2022-12-24

### Fixed

- Ricalcolo totale preventivo alle variazioni dei blocchi o righe di dettaglio quando si forzano i totlai blocco
- Impedire la rigenerazione di scadenze per pagamenti RIBA già inviati nei flussi bancari
- Prezzi errati in ordine fornitore per prodotti con più fornitori o fornitori con più listini. Rivisto metodo di 
  estrazione fornitore dal prodotto non più usando il prefisso
- Errore in vista fattura fornitore
- Impostato um a pezzi nell'inserimento prodotti al volo, prima era kg
- Corretta larghezza colonna su ordine e preventivi, con descrizioni aggiuntive molto lunghe per lasciare abbastanza 
  spazio alle altre colonne
- Controllo validità data nell'inserimento manuale delle scadenze

### Modified

- Traduzione dicitura DEPOSIT nei PDF e negli XML delle fatture
- Calcolo scadenze senza iva per clienti che applicano lo split payment

### Added

- Cancellazione blocchi vuoti negli ordini
- Possibilità di forzare la quantità da spedire in un ordine cliente indipendentemente dalla disponibilità
- Controllo validità IBAN
- Controllo formale su CF e P.IVA in inserimento anagrafica cliente
- In fattura pdf, in caso di esenzione iva, riportata il campo “note” del dizionario aliquote iva

## [ml1.3.2] - 2022-10-24

### Modified

- Tutti i submodules puntano ora al loro master branch

## [ml1.3.1] - 2022-10-21

### Modified

- Aggiornamento submodules e url su mainlab-srl

## [ml1.3] - 2022-09-21

### Fixed
- Import prodotti: importi decimali, iva, dir. temp upload
- Causali scadenze aggregate, dim. campi, cig/cup caratteri speciali in file riba
- Eliminazione fattura cancella scadenze collegate
- Preventivi: ricalcolo con tot. forzati di blocco (parz.)
- Vis. pagamenti in lista sped.

### Modified
- CORE: Abilitata mod. termini di pag. su ndc
- Controllo dip. da mlpofromco in vis. ordine
- Uniformato rif. DDT singolo in fattura al caso DDT multiplo
- Rimosso rif. DDT in pdf fattura cliente

### Added
- Submodule mlibancheck
- Propagazione note DDT -> fattura

## [ml1.2] - 2022-05-30

### Modified
- Custom code in shipment list to add some filters
- Submodules updated

## [ml1.1] - 2022-04-29

### Modified
- Custom code in shipment list to restore sorting and some filters
- Submodules updated except mlpofromco

## [ml1.0] - 2022-04-01

### Modified
- First production release
- Submodules updated

## [20220130] - 2022-01-30

### Modified
- Custom code in shipment list to add columns and filters
- Submodules updated

### Added
- Submodules mlshowsdierrors, mlautosalesrep

## [20220130] - 2022-01-30

### Modified
- Submodules updated

## [20211226] - 2021-12-26

### Modified
- Submodules updated

## [20220112] - 2022-01-12

### Modified
- Submodules updated
- Added vscode config files to ignore

## [20211221] - 2021-12-21

### Modified
- Submodules updated

## [ml1.0rc2] - 2021-12-15

### Added
- Hook doAfterImport to imports/import.php

### Modified
- Submodules updated

## [ml1.0rc] - 2021-12-06

### Modified
- Injected code in accountancy/bookkeeping/listbyaccount.php to show initial balance in accounting
- Various submodules updated

### Added
- Submodules mlmassinvoicefromshipments, mlcustomprints
