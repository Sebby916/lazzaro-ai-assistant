# LAZZARO A.I. Assistant

**An artificial intelligence assistant that runs inside your PC.**
Questions and answers never leave your computer: no account, no subscription, no cloud.

It's made for **ordinary and inexpensive PCs**: it works **without a graphics card** and with **8 GB of RAM**.
The first time you open it, it looks at your computer, tells you what's needed and suggests only the models that suit it.

**Windows and Mac** (Apple chip or Intel), including the latest macOS 27.

*Versione italiana più sotto · [Italian version below](#italiano)*

## Download

👉 **[Download the latest version](../../releases/latest)**

| Your computer | File |
|---|---|
| Windows 10/11 | `LAZZARO-AI-Assistant-…-Windows.zip` (about 28 MB) |
| Mac with Apple chip (M1 to M6, also Pro, Max and Ultra) | `LAZZARO-AI-Assistant-…-macOS-arm64.dmg` (about 17 MB) |
| Mac with Intel processor | `LAZZARO-AI-Assistant-…-macOS-x64.dmg` (about 17 MB) |

## How to install (Windows)

1. Download the zip and **extract the whole folder** (right-click → *Extract all*).
2. Double-click **"Install LAZZARO A.I. Assistant"**.
3. Press **Install**. No administrator password needed.
4. At the end press **Open**. The first time, the **setup wizard** starts: it analyzes the PC, shows you the suitable models (the recommended one is already selected) and **asks for permission before downloading anything**.

> **Windows says "Windows protected your PC"?** Press *More info* → *Run anyway*.
> This happens with new programs that don't have a paid digital signature.

**Check that the zip is really the published one.** On the [release page](../../releases/latest), next to the zip, GitHub shows its fingerprint (`sha256:…`).
In PowerShell, in the folder where you downloaded it, run `Get-FileHash .\LAZZARO-AI-Assistant-*-Windows.zip`: the *Hash* must be the same (upper or lower case doesn't matter). If it's different, don't open the file.

## How to install (Mac)

1. Open the `.dmg` and drag **LAZZARO A.I. Assistant** onto **Applications**.
2. Open it from Applications. The first time only, macOS may say it cannot verify the developer (the app is free and not registered with Apple): open **System Settings → Privacy & Security**, scroll down and press **Open Anyway**.
3. Check the fingerprint: in Terminal `shasum -a 256 LAZZARO-AI-Assistant-*.dmg` must match the `sha256:…` shown on the release page.

With an Apple chip it uses the chip's graphics (Metal). Data stays in `~/Library/Application Support/LAZZARO A.I. Assistant`; chats and memories are encrypted with a key kept in the Mac's **Keychain**.

The engine that runs the models and the models themselves are **not included**, to keep the package light:
the app downloads them after installation, only with your permission.

## Memory, like the well-known AI assistants

- **Conversations save themselves**: find them in **File → Conversations** (Ctrl+O), with search, projects and a short summary of each.
- **LAZZARO learns by itself** who you are (name, job, preferences) and how your **projects** are going: when a conversation ends, it rereads it with the model on your PC, only while the model is free. Say "**remember that…**" and it learns it right away.
- Choose the **project** of a conversation above the question box: the answers know its notes.
- Everything stays on your PC, **encrypted**. In **Options → Memories** you can see, correct, turn off or delete everything.

## Your PC stays free

- **Dynamic power**: when you use other programs (Chrome, games, office…), LAZZARO gives the model fewer cores and lower priority, and gives them back when you stop. Your PC never freezes.
- **Tuning** (*Model → Tune the engine on this PC*): it measures your PC and keeps the fastest and lightest settings.
- **Graphics cards**: NVIDIA, AMD Radeon (ROCm), Intel Arc / Iris Xe, any brand (Vulkan) and Apple chips (Metal); without a graphics card it runs on the processor.
- **Updates** only when you want: *Help → Check for updates*. Nothing is downloaded without your permission, and every file is checked with its SHA-256 fingerprint.

## Language

The app starts in the **language of your Windows**: **Italian**, **Simplified Chinese** (中文), or **English** for any other language.
You can change it at any time: **ITA · ENG · 中文** at the top right of the installation, or later in the app: **Options → Appearance → Language**.

## Look

A dark theme by default, in the same style as **DSP Audio Player** (raised buttons and cards, warm colors). In **Options → Appearance → Theme** you can choose **Light**, **Automatic** (follows the light or dark mode of Windows), high contrast or midnight blue.

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit · macOS 12 or later, Apple chip or Intel (tested on macOS 15, 26 and 27) |
| Memory (RAM) | at least 8 GB, much better with 16 GB |
| Disk space | about 0.1 GB for the program, plus the models (1 to 20 GB) |
| Internet | only to download the engine and the models you choose (from Hugging Face or, if you choose it, ModelScope), always with your permission |
| Graphics card | not required (used if present) |

## Where it goes

- Program: `%LOCALAPPDATA%\Programs\LAZZARO A.I. Assistant`
- Models, chats and settings: `%LOCALAPPDATA%\LAZZARO A.I. Assistant` (another disk can be chosen)
- Icons: Start menu and, if you want, Desktop

Conversations and memories are saved only on your PC, **encrypted** with your Windows account (DPAPI): copied to another PC or opened by another user, they cannot be read.
Anyone who signs in with *your* Windows account can read them, like your documents: protect the account with a password or Windows Hello. The copies you save yourself (*Save a copy*, *Export*) are normal files, not encrypted.

## How to remove it

*Windows Settings → Apps → Installed apps → LAZZARO A.I. Assistant → Uninstall.*
You can choose whether to keep models and chats, so you can reinstall without downloading anything again.

## The `strumenti` folder

Two optional scripts for the Windows "reserve memory" (page file), useful on PCs with little RAM:

- `imposta-paging.ps1`: sets a larger fixed page file (it stops by itself if drive C: would go over 90%);
- `ripristina-paging.ps1`: restores Windows' automatic management.

They ask for administrator permission and need a restart. They are not needed to use the app.

## Issues and suggestions

Found a problem or have an idea? Open an issue in the **[Issues](../../issues)** section (English, Italian or Chinese).

## License and components

LAZZARO A.I. Assistant is developed by **Sebby916** and is **free**: you can use it and share it unmodified.
It may not be sold, modified or redistributed under another name. The source code is not published at the moment.
Full text: [LICENSE.txt](LICENSE.txt).

The package includes third-party components, each with its own license:
Python (PSF License), OpenSSL (Apache License 2.0), Tcl/Tk (BSD-style), SQLite (public domain),
zlib, bzip2, libffi, expat, mpdecimal, Zstandard, xz (permissive licenses), PyInstaller bootloader in the
installer (GPL 2.0 with the bootloader exception), Nuitka runtime library in the program (AGPL 3.0 with the
Nuitka Runtime Library Exception, which allows programs of any license), Microsoft Visual C++ runtime
(Microsoft redistributable);
Mac version only: psutil (BSD 3-Clause).
The engine, llama.cpp (MIT License), is downloaded separately, only with your permission. The AI models are
chosen by you: each one has its own license, decided by whoever publishes it.
Full texts: `THIRD-PARTY-NOTICES.txt` in the installation folder, and in the app: *Help → About → Full license texts*.

---

<a name="italiano"></a>
## Italiano

**Un assistente di intelligenza artificiale che funziona dentro il tuo PC, Windows o Mac** (chip Apple o Intel, anche l'ultimo macOS 27). Le domande e le risposte non escono dal computer: niente account, niente abbonamenti, niente cloud. Funziona anche **senza scheda video** e con **8 GB di RAM**.

**Come si installa:** scarica lo zip da **[Releases](../../releases/latest)**, estrai tutta la cartella, fai doppio clic su **"Install LAZZARO A.I. Assistant"** e premi **Install**.
L'app parte nella **lingua di Windows**: italiano, cinese semplificato (中文), altrimenti inglese. Si può cambiare quando vuoi: **ITA · ENG · 中文** in alto a destra durante l'installazione, oppure nell'app: *Opzioni → Aspetto → Lingua*.
Aspetto: tema scuro di base, nello stile di **DSP Audio Player**; in *Opzioni → Aspetto → Tema* anche **Chiaro** e **Automatico** (segue Windows).

**Sul Mac:** apri il `.dmg` (`macOS-arm64` per i chip Apple, `macOS-x64` per i Mac Intel) e trascina LAZZARO in **Applicazioni**. Solo la prima volta: *Impostazioni di Sistema → Privacy e sicurezza → Apri comunque*. Impronta: `shasum -a 256 LAZZARO-AI-Assistant-*.dmg`.

**Il PC resta libero:** quando usi altri programmi LAZZARO dà meno core al modello e glieli ridà quando smetti; *Modello → Tara il motore su questo PC* trova le impostazioni più veloci e leggere. Schede video NVIDIA, AMD, Intel e chip Apple. Aggiornamenti solo quando vuoi tu (*Aiuto → Controlla aggiornamenti*).

Se Windows dice "Windows ha protetto il PC": premi *Ulteriori informazioni* → *Esegui comunque*.

**Per controllare che lo zip sia proprio quello pubblicato:** nella pagina della release, accanto al file, GitHub mostra la sua impronta (`sha256:…`). In PowerShell, nella cartella dove l'hai scaricato, `Get-FileHash .\LAZZARO-AI-Assistant-*-Windows.zip` deve dare lo stesso valore. Se è diverso, non aprire il file.

**Memoria come le IA classiche:** le conversazioni si salvano da sole (*File → Conversazioni*, Ctrl+O) e LAZZARO impara da solo chi sei e a che punto sono i tuoi **progetti**, con il modello sul tuo PC e solo quando è libero; con «**ricordati che…**» impara subito. Sopra la casella della domanda scegli il progetto della conversazione. Tutto si vede, si corregge e si cancella in *Opzioni → Ricordi*.

Conversazioni e ricordi restano solo sul tuo PC, in `%LOCALAPPDATA%\LAZZARO A.I. Assistant`, **cifrati** con il tuo account di Windows: copiati su un altro PC o aperti da un altro utente non si leggono. Chi entra con il *tuo* account di Windows può leggerli, come i tuoi documenti: proteggi l'account con una password o Windows Hello. Le copie che salvi tu (*Salva una copia*, *Esporta*) sono file normali, non cifrati.

Requisiti: Windows 10/11 a 64 bit oppure macOS 12 o successivo, almeno 8 GB di RAM; internet solo per scaricare il motore e i modelli che scegli (da Hugging Face o, se lo scegli, da ModelScope), sempre con il tuo permesso.
Per segnalazioni e suggerimenti: **[Issues](../../issues)**, anche in italiano.

LAZZARO A.I. Assistant è sviluppato da **Sebby916** ed è **gratuito**: puoi usarlo e condividerlo senza modificarlo. Non può essere venduto, modificato o ridistribuito con un altro nome. Il codice sorgente per ora non è pubblico. Testo completo: [LICENSE.txt](LICENSE.txt). Le licenze dei componenti inclusi sono in `THIRD-PARTY-NOTICES.txt` e nell'app: *Aiuto → Informazioni → Testi completi delle licenze*.
