# Boosted in italiano

**Boosted: un tema di Moodle per dare a ogni sito la propria immagine in pochi minuti**

[English](https://github.com/f-acedo/moodle-theme_boosted/blob/main/readme.md) · [Español](../es/README.md) · [Català](../ca/README.md) · [Français](../fr/README.md) · **Italiano** · [Português (Brasil)](../pt_br/README.md) · [Deutsch](../de/README.md)

Boosted è un tema per Moodle 4.4 e 4.5, basato su Boost.

## Crediti

2022-2025 koditik dev team<br>
2026-2027 Fernando Acedo

## Descrizione

Permette di cambiare facilmente i colori, i font, l'intestazione, il piè di pagina, la pagina di login e la pagina home del sito Moodle dalle impostazioni del tema, senza plugin aggiuntivi.

## Caratteristiche

### Generale

È possibile scegliere tra i due stili inclusi, impostare la larghezza della pagina (dal 50% al 100%) e aggiungere una propria favicon e un'immagine di sfondo per tutto il sito, tranne la pagina di login, che può avere un'immagine propria. Le immagini di sfondo non vengono visualizzate sugli schermi larghi meno di 768 px.

### Intestazione e piè di pagina

È possibile cambiare i colori dell'intestazione e del piè di pagina. Il piè di pagina può contenere fino a quattro blocchi, icone dei social network e una nota.

### Colori

È possibile cambiare il colore primario, il colore di sfondo della pagina e i colori per l'accessibilità: bordo del focus e testo selezionato.

### Font

È possibile scegliere i font e i colori del contenuto e dei titoli, e la dimensione di base del testo. Font inclusi: Lato, Lexend Deca, Montserrat, Noto Sans, Open Sans, Oswald, PT Sans, Poppins, Raleway, Roboto e Source Sans Pro.

### Pagina di login

È possibile aggiungere un'immagine di sfondo e posizionare il riquadro di login a sinistra, al centro o a destra.

### Pagina home

È possibile aggiungere un banner con un testo e un pulsante, e fino a quattro blocchi informativi con qualsiasi contenuto HTML: icone, immagini, video... Gli elenchi dei corsi vengono visualizzati come schede.

### Codice personalizzato

È possibile aggiungere il proprio codice SCSS/CSS nelle impostazioni del tema. La scheda Stili mostra un esempio di titoli, pulsanti e colori con gli stili attuali del tema.

## Cronologia delle versioni

- 1.0.0 Prima versione per Moodle 4.0 e successive.
- 1.1.0 Corretti alcuni problemi minori. Migliorate le descrizioni delle impostazioni. Compatibile con Moodle 4.2.
- 1.2.0 Corretto un problema nella pagina del generatore di report e altri problemi minori. Migliorate le descrizioni delle impostazioni. Aggiunto il pacchetto di lingua spagnolo.
- 1.3.0 Compatibile con Moodle 4.3.
- 1.5.0 Compatibile con Moodle 4.4 e 4.5.

## Requisiti

- Moodle 4.4 o 4.5
- Boost
- PHP da 8.1 a 8.3

## Installazione del tema

1. Andare in *Amministrazione del sito > Plugin > Installazione plugin* e caricare il file zip.
2. Andare in *Amministrazione del sito > Aspetto > Temi* e selezionare Boosted.
3. Aprire le impostazioni di Boosted per personalizzarlo.

Per installarlo manualmente, decomprimere il file nella cartella `theme` di Moodle, in modo che il tema si trovi in `theme/boosted`, e andare in *Amministrazione del sito > Avvisi*.

## Installazione dell'italiano

Boosted include solo l'inglese. Dalla versione 1.5.0, le altre lingue sono distribuite come pacchetti separati in [questo repository](https://github.com/f-acedo/moodle-theme_boosted_langpacks).

1. Installare la lingua in Moodle, se non è già presente: *Amministrazione del sito > Lingua > Language pack*.
2. Copiare la cartella `it` in `theme/boosted/lang/` di Moodle, in modo che il file si trovi in `theme/boosted/lang/it/theme_boosted.php`.
3. Svuotare le cache: *Amministrazione del sito > Sviluppo > Svuota le cache*.

Se l'aggiornamento del tema sostituisce la sua cartella, è necessario copiarla di nuovo.

## Aggiornamento

Le impostazioni vengono mantenute. Dopo l'aggiornamento alla versione 1.5.0:

- I blocchi informativi oltre il numero definito nelle impostazioni non vengono più visualizzati, anche se hanno contenuto.
- Il percorso di navigazione, le intestazioni delle attività e il pulsante di modifica si comportano come in Boost.

## Segnalare errori

Gli errori del tema e della traduzione possono essere segnalati qui:<br>
https://github.com/f-acedo/moodle-theme_boosted/issues

## Novità

Le ultime versioni sono disponibili nel nostro repository:<br>
https://github.com/f-acedo/moodle-theme_boosted

## Personalizzazione

Per modificare gli stili è consigliabile usare i campi SCSS della scheda Avanzate: vengono mantenuti quando si aggiorna il tema. I file del tema non vanno modificati direttamente, perché gli aggiornamenti li sovrascrivono.

## Licenze

### Boosted

GPL v3 (GNU General Public License) - https://www.gnu.org/licenses/gpl-3.0.html

### Font Awesome

Boosted usa la versione di Font Awesome inclusa in Moodle e non ne aggiunge una propria copia.

### Font Google

- Roboto: Apache License 2.0 - https://www.apache.org/licenses/LICENSE-2.0
- Tutti gli altri font: SIL Open Font License 1.1 - https://openfontlicense.org/open-font-license-official-text/
