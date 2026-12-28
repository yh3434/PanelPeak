<p align="center"><a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="../guides/zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="../guides/en.md">English</a> &nbsp;·&nbsp; <a href="../guides/ja.md">日本語</a> &nbsp;·&nbsp; <a href="../guides/ko.md">한국어</a> &nbsp;·&nbsp; <b>Français</b> &nbsp;·&nbsp; <a href="../guides/es.md">Español</a> &nbsp;·&nbsp; <a href="../guides/ru.md">Русский</a></p>

<img width="100%" src="../media/fr/cover.png" alt="PanelPeak · Gestion des écrans sur Mac">

<p align="center"><a href="https://panelpeak.pages.dev/fr/">PanelPeak ↗</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip">↓ Télécharger le ZIP Universal</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1">v0.9.1</a> &nbsp;·&nbsp; <a href="https://panelpeak.pages.dev/fr/download/">Installation</a> &nbsp;·&nbsp; <a href="#license">Achat et activation</a></p>

# PanelPeak · Gestion des écrans sur Mac

Réglez la luminosité, la taille du texte et la fréquence de chaque écran depuis la barre des menus. Sans confirmation, le mode précédent revient après 15 secondes.

**Bêta publique 0.9.1 (91)** · macOS 13.0+ · Puce Apple et Intel · 8 langues

**7 jours d’essai gratuit · 29 CNY en une fois · Un achat par Mac**

> Signature ad hoc, sans notarisation Apple. Lisez les consignes avant la première ouverture. [Conseils de sécurité Apple](https://support.apple.com/fr-fr/102445)
>
> La version Universal vise macOS 13 ou ultérieur. Le changement et la restauration des modes virtuels ont été testés sur puce Apple. Seule la compilation a été vérifiée pour Intel. Rétroéclairage, DDC/CI, HDR et adaptateurs restent à tester sur matériel réel.

## 0.9.1 · Reprendre en mode normal sans redémarrer

Nous avons corrigé le passage intempestif en « Mode sans échec » après une fermeture normale. En cas de fermeture imprévue, les automatisations et les commandes matérielles restent suspendues.

Si l’avertissement apparaît après la mise à jour, ouvrez « Accès rapide » dans la barre des menus et cliquez sur « Revenir au mode normal ». Ce bouton figure aussi en haut de la fenêtre principale. Les écrans virtuels et les résolutions restent en place. Les règles suspendues manuellement le restent.

> Vous utilisez un Mac mini à distance ? Quitter l’ancienne version ferme ses écrans virtuels. Prévoyez une autre connexion ou un accès direct au Mac avant de quitter et de remplacer l’app.

## Dans PanelPeak

Captures de l’app Mac avec des écrans et des valeurs d’exemple.

<p align="center"><img width="45%" src="../media/fr/home.png" alt="Accès rapide"> &nbsp; <img width="45%" src="../media/fr/dark.png" alt="Accès rapide ◐"></p>

**Accès rapide** · Faites glisser depuis la barre des menus pour essayer une luminosité. Relâchez pour l’appliquer ou cliquez sur le nombre pour saisir une valeur précise.

**Règle de texte** · Comparez une même ligne dans deux tailles. Ajoutez deux modes aux favoris pour passer de l’un à l’autre.

<img width="100%" src="../media/fr/modes.gif" alt="Accès rapide · Règle de texte · Garder ce changement ?">

### Disposition et recopie

Déplacez les écrans pour voir où le pointeur peut passer. Essayez la disposition ou la recopie avant de la conserver.

<img width="100%" src="../media/fr/layout.png" alt="Disposition et recopie">

### Espaces et règles

Gardez des réglages distincts pour la maison et le bureau. À la reconnexion, vérifiez les écrans reconnus et les changements proposés.

<img width="100%" src="../media/fr/desks.png" alt="Espaces et règles">

### Écrans virtuels

Créez un bureau distinct pour vos présentations. Sur un écran secondaire compatible, essayez la recopie depuis un écran HiDPI virtuel.

<img width="100%" src="../media/fr/virtual.png" alt="Écrans virtuels">

## Guides

[Régler un écran externe](https://panelpeak.pages.dev/fr/guides/brightness/) · [Agrandir le texte sans flou](https://panelpeak.pages.dev/fr/guides/hidpi/) · [Créer un écran virtuel](https://panelpeak.pages.dev/fr/guides/virtual/) · [Revenir au mode précédent](https://panelpeak.pages.dev/fr/guides/recovery/)

**Revenir au mode précédent** · Pendant l’essai, appuyez sur Échap ou cliquez sur « Rétablir ». Si l’écran devient noir, laissez les câbles branchés et attendez la fin des 15 secondes. Si la barre des menus reste visible, faites un clic droit sur l’icône et choisissez « Récupérer ». Vérifiez les écrans et l’historique dans « Diagnostic et restauration » avant de restaurer. Lancez l’app en maintenant Maj pour suspendre automatisation et commandes matérielles. Le délai ne couvre que certains réglages d’affichage. Vérifiez l’alimentation, l’entrée et les câbles sur le moniteur. Une fois l’affichage vérifié, cliquez sur « Revenir au mode normal » dans « Accès rapide ». Si les réglages sont illisibles, restaurez d’abord une sauvegarde ou importez un fichier de réglages valide.

## Télécharger et installer PanelPeak

[PanelPeak-0.9.1-Universal.zip](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip) · 6880967 bytes · [SHA256SUMS.txt](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/SHA256SUMS.txt) · [Notes de version](https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1)

SHA-256  `0b14060f6fc4f84976f61826c8f3c03f504535e1543b7f17b702d19e6a32d5d8`

Enregistrez le ZIP et le fichier de contrôle ensemble. Ouvrez Terminal dans ce dossier et exécutez la commande. Vérifiez la mention OK à côté du nom. En cas d’échec, arrêtez l’installation.

```sh
shasum -a 256 -c SHA256SUMS.txt
```

1. Vérifiez la source et le SHA-256. Avant la mise à jour, exportez les réglages, quittez la version précédente et conservez-en une copie.
2. Décompressez et glissez PanelPeak dans Applications. Faute de signature Developer ID et de notarisation Apple, macOS peut bloquer l’ouverture. Consultez les conseils d’Apple et ne lancez pas l’app si la provenance est incertaine. [Conseils de sécurité Apple](https://support.apple.com/fr-fr/102445)
3. Cliquez sur l’icône d’écran dans la barre des menus. Vérifiez les écrans et les modes proposés avant de commencer l’essai.

Accordez les autorisations selon vos besoins. L’incrustation et la diffusion peuvent demander l’enregistrement de l’écran, certaines touches l’accessibilité. Le traitement audio nécessite macOS 14.2 et une sortie compatible. L’extension du Centre de contrôle requiert macOS 26.

Les modes physiques dépendent de macOS et de la connexion. Le HiDPI virtuel complète certains écrans secondaires. Cette version ne modifie ni l’EDID ni le micrologiciel, ne force ni RGB ni VRR et ne dépasse pas les limites XDR du système.

<a id="license"></a>

## Achat et activation

**29 CNY en une fois · Un achat par Mac**

Les 168 heures commencent quand vous cliquez sur « Essayer 7 jours gratuitement » dans « Achat et activation ». Aucun renouvellement automatique.

1. Essayez d’abord votre écran, votre câble et votre station d’accueil. Pour acheter, cliquez sur « Écrire pour acheter », vérifiez l’identifiant puis envoyez l’e-mail.
2. Attendez les instructions de paiement par e-mail. Après vérification manuelle du règlement, le code arrive à la même adresse. Ne payez qu’une fois.
3. Collez le code complet dans l’app et cliquez sur « Activer ». La vérification se fait hors ligne sur le Mac. Conservez l’e-mail et le numéro de commande.

Les réglages restent après l’essai. Vous pouvez restaurer les écrans et arrêter les tâches. Pour un code perdu ou un transfert, utilisez « Récupérer ou transférer » avec le numéro de commande. Désactivez d’abord l’ancien Mac. Le transfert est manuel.

## Confidentialité

Les réglages, espaces de travail et données d’essai et d’activation restent sur le Mac. L’identifiant est une empreinte propre au produit. Le modèle d’e-mail d’achat exclut le numéro de série d’origine.

Le vendeur reçoit votre adresse et votre message quand vous envoyez l’e-mail. Les données de commande et d’appareil servent au contrôle des paiements, aux rééditions et aux transferts. Répondez à l’e-mail initial pour toute question.

[Confidentialité](https://panelpeak.pages.dev/fr/privacy/)

## Signaler un problème

Les tickets GitHub sont publics. Retirez adresses e-mail, identifiants, commandes, codes et toute capture ou tout journal non anonymisé.

[Signaler un problème](https://github.com/yh3434/PanelPeak/issues/new/choose)
