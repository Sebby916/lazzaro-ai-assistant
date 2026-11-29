# LAZZARO A.I. Assistant

**Un assistente di intelligenza artificiale che funziona dentro il tuo PC.**
Le domande e le risposte non escono dal computer: niente account, niente abbonamenti, niente cloud.

È pensato per chi ha un **PC normale o economico**: funziona anche **senza scheda video** e con **8 GB di RAM**.
Alla prima apertura guarda il tuo computer, ti dice cosa serve e ti propone solo i modelli adatti.

## Scarica

👉 **[Scarica l'ultima versione](../../releases/latest)** (file `.zip`, circa 28 MB)

## Come si installa

1. Scarica lo zip ed **estrai tutta la cartella** (clic destro → *Estrai tutto*).
2. Fai doppio clic su **"Installa LAZZARO A.I. Assistant"**.
3. Premi **Installa**. Non serve la password di amministratore.
4. Alla fine premi **Apri**. La prima volta parte la **configurazione guidata**: analizza il PC, ti mostra i modelli adatti (il consigliato è già scelto) e **chiede il permesso prima di scaricare qualsiasi cosa**.

> **Windows dice "Windows ha protetto il PC"?** Premi *Ulteriori informazioni* → *Esegui comunque*.
> Succede con i programmi nuovi che non hanno una firma digitale a pagamento.

Il motore che fa funzionare i modelli e i modelli stessi **non sono inclusi**, per tenere il pacchetto leggero:
l'app li scarica dopo l'installazione, solo con il tuo permesso.

## Requisiti

| | |
|---|---|
| Sistema | Windows 10 o 11 a 64 bit |
| Memoria (RAM) | almeno 8 GB, con 16 GB va molto meglio |
| Spazio | circa 0,1 GB per il programma, più i modelli (da 1 a 20 GB) |
| Internet | solo la prima volta, per scaricare motore e modello |
| Scheda video | non necessaria (se c'è, viene usata) |

## Dove va a finire

- Programma: `%LOCALAPPDATA%\Programs\LAZZARO A.I. Assistant`
- Modelli, chat e impostazioni: `%LOCALAPPDATA%\LAZZARO A.I. Assistant` (si può scegliere un altro disco)
- Icone: menu Start e, se vuoi, Desktop

## Come si toglie

*Impostazioni di Windows → App → App installate → LAZZARO A.I. Assistant → Disinstalla.*
Puoi scegliere se tenere modelli e chat, per reinstallare senza riscaricare nulla.

## Cartella `strumenti`

Contiene due script facoltativi per la "memoria di riserva" di Windows (file di paging), utili sui PC con poca RAM:

- `imposta-paging.ps1`: imposta un file di paging fisso più grande (si ferma da solo se il disco C: supererebbe il 90%);
- `ripristina-paging.ps1`: rimette la gestione automatica di Windows.

Chiedono i permessi di amministratore e richiedono un riavvio. Non sono necessari per usare l'app.

## Segnalazioni e suggerimenti

Hai trovato un problema o hai un'idea? Apri una segnalazione nella sezione **[Issues](../../issues)**.

## Licenza e componenti

LAZZARO A.I. Assistant è **gratuito**: puoi usarlo e condividerlo liberamente.
Il codice sorgente al momento non è pubblicato.

Il pacchetto include componenti di terze parti, ciascuno con la propria licenza:
Python (PSF License), OpenSSL (Apache License 2.0), Tcl/Tk (licenza BSD), SQLite (pubblico dominio),
zlib (zlib License), libffi (MIT), runtime Microsoft Visual C++ (ridistribuibile Microsoft).
