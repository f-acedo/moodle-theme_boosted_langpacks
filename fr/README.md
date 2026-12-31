# Boosted en français

**Boosted : un thème Moodle pour donner à chaque site sa propre image en quelques minutes**

[English](https://github.com/f-acedo/moodle-theme_boosted/blob/main/readme.md) · [Español](../es/README.md) · [Català](../ca/README.md) · **Français** · [Italiano](../it/README.md) · [Português (Brasil)](../pt_br/README.md) · [Deutsch](../de/README.md)

Boosted est un thème pour Moodle 4.4 et 4.5, basé sur Boost.

## Crédits

2022-2025 koditik dev team<br>
2026-2027 Fernando Acedo

## Description

Permet de modifier facilement les couleurs, les polices, l’en-tête, le pied de page, la page de connexion et la page d’accueil du site Moodle depuis les réglages du thème, sans plugin supplémentaire.

## Fonctionnalités

### Général

Il est possible de choisir entre les deux styles inclus, de définir la largeur de page (de 50 % à 100 %) et d’ajouter un favicon et une image de fond pour tout le site, sauf la page de connexion, qui peut avoir sa propre image. Les images de fond ne sont pas affichées sur les écrans de moins de 768 px de large.

### En-tête et pied de page

Il est possible de modifier les couleurs de l’en-tête et du pied de page. Le pied de page accepte jusqu’à quatre blocs, des icônes de réseaux sociaux et une note de bas de page.

### Couleurs

Il est possible de modifier la couleur principale, la couleur de fond de la page et les couleurs d’accessibilité : bordure de focus et texte sélectionné.

### Polices

Il est possible de choisir les polices et les couleurs du contenu et des titres, ainsi que la taille de base du texte. Polices incluses : Lato, Lexend Deca, Montserrat, Noto Sans, Open Sans, Oswald, PT Sans, Poppins, Raleway, Roboto et Source Sans Pro.

### Page de connexion

Il est possible d’ajouter une image de fond et de placer le cadre de connexion à gauche, au centre ou à droite.

### Page d’accueil

Il est possible d’ajouter une bannière avec un texte et un bouton, et jusqu’à quatre blocs d’information avec n’importe quel contenu HTML : icônes, images, vidéo... Les listes de cours sont affichées sous forme de cartes.

### Code personnalisé

Il est possible d’ajouter du code SCSS/CSS dans les réglages du thème. L’onglet Styles montre un exemple de titres, de boutons et de couleurs avec les styles actuels du thème.

## Historique des versions

- 1.0.0 Première version pour Moodle 4.0 et versions ultérieures.
- 1.1.0 Correction de problèmes mineurs. Amélioration des descriptions des réglages. Compatible avec Moodle 4.2.
- 1.2.0 Correction d’un problème sur la page du générateur de rapports et d’autres problèmes mineurs. Amélioration des descriptions des réglages. Ajout du paquetage de langue espagnol.
- 1.3.0 Compatible avec Moodle 4.3.
- 1.5.0 Compatible avec Moodle 4.4 et 4.5.

## Prérequis

- Moodle 4.4 ou 4.5
- Boost
- PHP 8.1 à 8.3

## Installation du thème

1. Aller à *Administration du site > Plugins > Installeur de plugin* et déposer le fichier zip.
2. Aller à *Administration du site > Présentation > Thèmes* et sélectionner Boosted.
3. Ouvrir les réglages de Boosted pour le personnaliser.

Pour l’installer manuellement, décompresser le fichier dans le dossier `theme` de Moodle, afin que le thème se trouve dans `theme/boosted`, puis aller à *Administration du site > Notifications*.

## Installation du français

Boosted n’inclut que l’anglais. Depuis la version 1.5.0, les autres langues sont distribuées sous forme de paquetages séparés dans [ce dépôt](https://github.com/f-acedo/moodle-theme_boosted_langpacks).

1. Installer la langue dans Moodle, si elle n’y est pas encore : *Administration du site > Langue > Paquetages de langue*.
2. Copier le dossier `fr` dans `theme/boosted/lang/` de Moodle, afin que le fichier se trouve à l’emplacement `theme/boosted/lang/fr/theme_boosted.php`.
3. Purger tous les caches : *Administration du site > Développement > Purger tous les caches*.

Si la mise à jour du thème remplace son dossier, il faut le copier à nouveau.

## Mise à jour

Les réglages sont conservés. Après la mise à jour vers la version 1.5.0 :

- Les blocs d’information au-delà du nombre défini dans les réglages ne sont plus affichés, même s’ils ont du contenu.
- Le fil d’Ariane, les en-têtes des activités et le bouton d’édition se comportent comme dans Boost.

## Signaler une erreur

Les erreurs du thème et de la traduction peuvent être signalées ici :<br>
https://github.com/f-acedo/moodle-theme_boosted/issues

## Nouveautés

Les dernières versions sont disponibles dans notre dépôt :<br>
https://github.com/f-acedo/moodle-theme_boosted

## Personnalisation

Pour modifier les styles, il est recommandé d’utiliser les champs SCSS de l’onglet Réglages avancés : ils sont conservés lors de la mise à jour du thème. Ne pas modifier directement les fichiers du thème, car les mises à jour les remplacent.

## Licences

### Boosted

GPL v3 (GNU General Public License) - https://www.gnu.org/licenses/gpl-3.0.html

### Font Awesome

Boosted utilise la version de Font Awesome incluse dans Moodle et n’ajoute pas sa propre copie.

### Polices Google

- Roboto : Apache License 2.0 - https://www.apache.org/licenses/LICENSE-2.0
- Toutes les autres polices : SIL Open Font License 1.1 - https://openfontlicense.org/open-font-license-official-text/
