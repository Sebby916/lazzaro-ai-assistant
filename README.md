# LAZZARO A.I. Assistant

**An artificial intelligence assistant that runs inside your PC.**
Questions and answers never leave your computer: no account, no subscription, no cloud.

It's made for **ordinary and inexpensive PCs**: it works **without a graphics card** and with **8 GB of RAM**.
The first time you open it, it looks at your computer, tells you what's needed and suggests only the models that suit it.

*Versione italiana più sotto · [Italian version below](#italiano)*

## Download

👉 **[Download the latest version](../../releases/latest)** (`.zip` file, about 28 MB)

## How to install

1. Download the zip and **extract the whole folder** (right-click → *Extract all*).
2. Double-click **"Install LAZZARO A.I. Assistant"**.
3. Press **Install**. No administrator password needed.
4. At the end press **Open**. The first time, the **setup wizard** starts: it analyzes the PC, shows you the suitable models (the recommended one is already selected) and **asks for permission before downloading anything**.

> **Windows says "Windows protected your PC"?** Press *More info* → *Run anyway*.
> This happens with new programs that don't have a paid digital signature.

The engine that runs the models and the models themselves are **not included**, to keep the package light:
the app downloads them after installation, only with your permission.

## Language

The app starts in the **language of your Windows**: **Italian** if Windows is in Italian, **English** for any other language.
You can change it at any time: the **"Italiano" / "English"** button at the top right of the installation, or later in the app: **Options → Appearance → Language**.

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Memory (RAM) | at least 8 GB, much better with 16 GB |
| Disk space | about 0.1 GB for the program, plus the models (1 to 20 GB) |
| Internet | only the first time, to download the engine and the model |
| Graphics card | not required (used if present) |

## Where it goes

- Program: `%LOCALAPPDATA%\Programs\LAZZARO A.I. Assistant`
- Models, chats and settings: `%LOCALAPPDATA%\LAZZARO A.I. Assistant` (another disk can be chosen)
- Icons: Start menu and, if you want, Desktop

## How to remove it

*Windows Settings → Apps → Installed apps → LAZZARO A.I. Assistant → Uninstall.*
You can choose whether to keep models and chats, so you can reinstall without downloading anything again.

## The `strumenti` folder

Two optional scripts for the Windows "reserve memory" (page file), useful on PCs with little RAM:

- `imposta-paging.ps1`: sets a larger fixed page file (it stops by itself if drive C: would go over 90%);
- `ripristina-paging.ps1`: restores Windows' automatic management.

They ask for administrator permission and need a restart. They are not needed to use the app.

## Issues and suggestions

Found a problem or have an idea? Open an issue in the **[Issues](../../issues)** section (English or Italian).

## License and components

LAZZARO A.I. Assistant is **free**: you can use and share it freely. The source code is not published at the moment.

The package includes third-party components, each with its own license:
Python (PSF License), OpenSSL (Apache License 2.0), Tcl/Tk (BSD license), SQLite (public domain),
zlib (zlib License), libffi (MIT), Microsoft Visual C++ runtime (Microsoft redistributable).

---

<a name="italiano"></a>
## Italiano

**Un assistente di intelligenza artificiale che funziona dentro il tuo PC.** Le domande e le risposte non escono dal computer: niente account, niente abbonamenti, niente cloud. Funziona anche **senza scheda video** e con **8 GB di RAM**.

**Come si installa:** scarica lo zip da **[Releases](../../releases/latest)**, estrai tutta la cartella, fai doppio clic su **"Install LAZZARO A.I. Assistant"** e premi **Install**.
L'app parte nella **lingua di Windows**: in italiano se Windows è in italiano, in inglese con qualsiasi altra lingua. Si può cambiare quando vuoi: pulsante **"Italiano" / "English"** durante l'installazione, oppure nell'app: **Options → Appearance → Language** (o *Opzioni → Aspetto → Lingua*).

Se Windows dice "Windows ha protetto il PC": premi *Ulteriori informazioni* → *Esegui comunque*.

Requisiti: Windows 10/11 a 64 bit, almeno 8 GB di RAM; internet solo la prima volta per scaricare motore e modello, e sempre con il tuo permesso.
Per segnalazioni e suggerimenti: **[Issues](../../issues)**, anche in italiano.
