# Boosted en català

**Boosted: un tema de Moodle per donar a cada lloc la seva pròpia imatge en pocs minuts**

[English](https://github.com/f-acedo/moodle-theme_boosted/blob/main/readme.md) · [Español](../es/README.md) · **Català** · [Français](../fr/README.md) · [Italiano](../it/README.md) · [Português (Brasil)](../pt_br/README.md) · [Deutsch](../de/README.md)

Boosted és un tema per a Moodle 4.4 i 4.5, basat en Boost.

## Crèdits

2022-2025 koditik dev team<br>
2026-2027 Fernando Acedo

## Descripció

Permet canviar fàcilment els colors, els tipus de lletra, la capçalera, el peu de pàgina, la pàgina d'inici de sessió i la pàgina d'inici del lloc Moodle des de la configuració del tema, sense connectors addicionals.

## Característiques

### General

Es pot triar entre els dos estils inclosos, definir l'amplada de pàgina (del 50% al 100%) i afegir un favicon propi i una imatge de fons per a tot el lloc, excepte la pàgina d'inici de sessió, que pot tenir la seva pròpia imatge. Les imatges de fons no es mostren en pantalles de menys de 768 px d'amplada.

### Capçalera i peu de pàgina

Es poden canviar els colors de la capçalera i del peu de pàgina. El peu admet fins a quatre blocs, icones de xarxes socials i una nota al peu.

### Colors

Es poden canviar el color principal, el color de fons de la pàgina i els colors d'accessibilitat: vora del focus i text seleccionat.

### Tipus de lletra

Es poden triar els tipus de lletra i els colors del contingut i dels encapçalaments, i la mida base del text. Tipus de lletra inclosos: Lato, Lexend Deca, Montserrat, Noto Sans, Open Sans, Oswald, PT Sans, Poppins, Raleway, Roboto i Source Sans Pro.

### Pàgina d'inici de sessió

Es pot afegir una imatge de fons i situar el quadre d'inici de sessió a l'esquerra, al centre o a la dreta.

### Pàgina d'inici

Es pot afegir una imatge de bàner amb un text i un botó, i fins a quatre blocs d'informació amb qualsevol contingut HTML: icones, imatges, vídeo... Les llistes de cursos es mostren com a targetes.

### Codi personalitzat

Es pot afegir codi SCSS/CSS propi a la configuració del tema. La pestanya Estils mostra un exemple d'encapçalaments, botons i colors amb els estils actuals del tema.

## Historial de canvis

- 1.0.0 Primera versió per a Moodle 4.0 i posteriors.
- 1.1.0 Corregits alguns problemes menors. Millorades les descripcions dels paràmetres. Compatible amb Moodle 4.2.
- 1.2.0 Corregit un problema a la pàgina del generador d'informes i altres problemes menors. Millorades les descripcions dels paràmetres. Afegit el paquet d'idioma espanyol.
- 1.3.0 Compatible amb Moodle 4.3.
- 1.5.0 Compatible amb Moodle 4.4 i 4.5.

## Requisits

- Moodle 4.4 o 4.5
- Boost
- PHP 8.1 a 8.3

## Instal·lació del tema

1. Anar a *Administració del lloc > Connectors > Instal·la complements* i penjar el fitxer zip.
2. Anar a *Administració del lloc > Aparença > Temes* i seleccionar Boosted.
3. Obrir la configuració de Boosted per personalitzar-lo.

Per instal·lar-lo manualment, descomprimir el fitxer a la carpeta `theme` de Moodle, de manera que el tema quedi a `theme/boosted`, i anar a *Administració del lloc > Notificacions*.

## Instal·lació del català

Boosted només inclou l'anglès. Des de la versió 1.5.0, els altres idiomes es distribueixen com a paquets independents en [aquest repositori](https://github.com/f-acedo/moodle-theme_boosted_langpacks).

1. Instal·lar l'idioma a Moodle, si encara no hi és: *Administració del lloc > Idioma > Paquets d'idioma*.
2. Copiar la carpeta `ca` a `theme/boosted/lang/` de Moodle, de manera que el fitxer quedi a `theme/boosted/lang/ca/theme_boosted.php`.
3. Purgar totes les memòries cau: *Administració del lloc > Desenvolupament > Purga les memòries cau*.

Si en actualitzar el tema se substitueix la seva carpeta, cal copiar-la de nou.

## Actualització

La configuració es conserva. Després d'actualitzar a la versió 1.5.0:

- Els blocs d'informació que superen el nombre definit a la configuració ja no es mostren, encara que tinguin contingut.
- La ruta de navegació, les capçaleres de les activitats i el botó d'edició es comporten com a Boost.

## Informar d'errors

Els errors del tema i de la traducció es poden comunicar a:<br>
https://github.com/f-acedo/moodle-theme_boosted/issues

## Novetats

Les últimes versions estan disponibles al nostre repositori:<br>
https://github.com/f-acedo/moodle-theme_boosted

## Personalització

Per canviar els estils, és recomanable utilitzar els camps d'SCSS de la pestanya Avançat: es conserven en actualitzar el tema. No s'han d'editar directament els fitxers del tema, perquè les actualitzacions els sobreescriuen.

## Llicències

### Boosted

GPL v3 (GNU General Public License) - https://www.gnu.org/licenses/gpl-3.0.html

### Font Awesome

Boosted utilitza la versió de Font Awesome inclosa a Moodle i no n'afegeix cap còpia pròpia.

### Tipus de lletra de Google

- Roboto: Apache License 2.0 - https://www.apache.org/licenses/LICENSE-2.0
- Resta dels tipus de lletra: SIL Open Font License 1.1 - https://openfontlicense.org/open-font-license-official-text/
