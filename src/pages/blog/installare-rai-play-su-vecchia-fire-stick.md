---
layout: ../../layouts/MarkdownPostLayout.astro
title: Installare RaiPlay su una vecchia Fire Stick
description: Lo so che anche voi avete un parente che vi chiederà di farlo
date: 2026-12-11
tags: ["tech"]
---

La prima e seconda generazione di **Amazon Fire Stick** si basano su una versione troppo vecchia di Android per far funzionare l'applicazione di Rai Play. La cosa incredibile è che è l'unica tra le app di streaming più comuni ad avere questo limite, mi chiedo il motivo.

In ogni caso se avete una vecchia Fire Stick e, come me, non avete intenzione di cambiarla, qui i passi per installare l'ultima versione dell'app compatibile con il nostro modello di chiavetta smart:

- Recuperare l'apk della versione 4.3.4 di [Rai Play da ApkMirror](https://www.apkmirror.com/apk/rai-radiotelevisione-italiana-s-p-a/raiplay-fire-tv/raiplay-fire-tv-android-tv-4-3-4-release/raiplay-fire-tv-android-tv-4-3-4-android-apk-download/)
- Scaricare, se non lo avete già, [ADB dal sito di Android Developers](https://developer.android.com/tools/releases/platform-tools/) e scompattateli: nel mio caso mi sono trovato ad avere la cartella `platform-tools` in Download
- Attivare le **Opzioni sviluppatore** continuando a premere per 7 volte il pulsante al centro della croce direzionale alla voce **Impostazioni → La mia Fire TV**
- Abilitare **ADB sulla chiavetta**: **Impostazioni → La mia Fire TV → Opzioni sviluppatore → Debug ADB**
- Collegare tramite usb la Stick sul vostro computer (nel mio caso un Mac Mini, lo specifico visto che daremo comandi da terminale nei prossimi passaggi), ma lasciandola comunque attaccata via HDMI ad un televisore
- Aprite un terminale dentro alla cartella `platform-tools` che abbiamo creato prima e lanciate il comando `./adb devices`
- Sulla TV dovreste vedere un messaggio che dice "**Consenti debug USB?**", scegliete si
- Ora dallo stesso terminale usate il comando `./adb -d install "$HOME/Downloads/RaiPlay-4.3.4.apk"` (nel mio caso anche l'apk di RaiPlay è sempre dentro la cartella Downloads)
- Ora dovreste trovare l'**app installata** sulla Fire Stick
- Disattivare gli aggiornamenti automatici: **Impostazioni → Applicazioni → Appstore → Aggiornamenti automatici**
