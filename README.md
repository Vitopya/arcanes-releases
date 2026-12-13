<p align="center">
  <img src="screenshots/home-dark.png" alt="Arcanes · Ecran d'accueil en mode sombre" width="880" />
</p>

<h1 align="center">ARCANES</h1>

<p align="center">
  <strong>Logiciel PDF professionnel, local et 100 % hors ligne pour Windows et macOS.</strong><br/>
  Sans compte · Sans cloud · Sans abonnement · Conçu par Joseph Deffayet.
</p>

<p align="center">
  <a href="#téléchargement--installation">Télécharger</a> ·
  <a href="#aperçu-de-linterface">Aperçu</a> ·
  <a href="#ce-que-vous-pouvez-tester">Guide de test</a> ·
  <a href="#signaler-un-bug-ou-donner-votre-avis">Retours &amp; Bugs</a> ·
  <a href="#vérification-dintégrité-sha-256">Empreintes SHA-256</a>
</p>

---

## Bienvenue dans l'espace de test bêta

Ce dépôt rassemble les versions distribuables officielles d'**Arcanes** pour Windows (`.exe`) et macOS (`.dmg`), destinées aux testeurs invités avant le lancement public.

**Promesse produit** : tous vos fichiers PDF restent strictement sur votre ordinateur. Aucune connexion réseau n'est ouverte au lancement, aucune télémétrie n'est collectée et vos documents originaux ainsi que vos signatures numériques sont préservés.

---

## Aperçu de l'interface

<table>
  <tr>
    <td width="50%">
      <img src="screenshots/reader-light.png" alt="Mode clair avec vignettes et barre flottante" />
      <br/><sub><strong>Lecture &amp; vignettes (mode clair)</strong> · Barre flottante ORBIS, volets redimensionnables.</sub>
    </td>
    <td width="50%">
      <img src="screenshots/reader-dark.png" alt="Mode sombre avec barre supérieure fixe et outils de protection" />
      <br/><sub><strong>Protection &amp; mode sombre</strong> · Barre supérieure classique, caviardage irréversible et chiffrement.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="screenshots/annotate-light.png" alt="Espace Commenter et annotations PDF" />
      <br/><sub><strong>Annotations complètes</strong> · Surlignage, notes, formes, tampons et volet Commentaires.</sub>
    </td>
    <td width="50%">
      <img src="screenshots/ocr-light.png" alt="Reconnaissance de texte OCR hors ligne" />
      <br/><sub><strong>OCR hors ligne (FR / EN)</strong> · Reconnaissance du document complet ou d'une zone tracée à la souris.</sub>
    </td>
  </tr>
</table>

---

## Fonctionnalités incluses

| Domaine | Ce que vous pouvez faire |
| :--- | :--- |
| **Lire &amp; Comparer** | Multi-onglets, signets, vignettes redimensionnables, recherche instantanée, mode pages sombres, plein écran, comparaison visuelle page à page. |
| **Annoter &amp; Relire** | Surligner, souligner, barrer, notes ancrées, texte libre, formes, dessin libre, mesure, tampons personnalisés, import/export de commentaires. |
| **Remplir &amp; Signer** | Formulaires interactifs, machine à écrire sur PDF scannés, coches rapides, signatures locales réutilisables. |
| **Organiser les pages** | Assembler, scinder, insérer, extraire, déplacer, pivoter, recadrer, en-têtes/pieds de page, numérotation Bates, pièces jointes. |
| **Numériser (OCR)** | Détection automatique de scan, OCR français et anglais hors ligne, OCR par zone tracée à la souris, amélioration de scan, réduction de poids. |
| **Protéger &amp; Lots** | Caviardage irréversible (supprime le texte sous-jacent), chiffrement par mot de passe, nettoyage des métadonnées, contrôle d'intégrité, traitement par lots. |
| **Confort** | Interface bilingue Français / Anglais, thème Système / Clair / Sombre, barre flottante ou barre fixe classique, mémorisation de la taille de fenêtre. |

---

## Téléchargement &amp; Installation

Rendez-vous dans l'onglet **[Releases](../../releases)** de ce dépôt pour récupérer l'installateur adapté à votre système.

### Windows 10 / 11 (64 bits)

1. Téléchargez **`Arcanes-1.0.0-Setup-x64.exe`**.
2. Double-cliquez sur le fichier et choisissez votre langue d'installation (modifiable ensuite dans les réglages).
3. **Note bêta (Windows SmartScreen)** : cette version de test n'est pas encore signée par un certificat commercial. Si Windows affiche l'écran bleu *« Windows a protégé votre ordinateur »*, cliquez sur **Informations complémentaires** puis sur **Exécuter quand même**.
4. Vous pouvez vérifier l'authenticité du fichier avant installation grâce à son empreinte SHA-256 ci-dessous.

### macOS (Apple Silicon &amp; Intel · macOS 13+)

1. Téléchargez **`Arcanes-1.0.0-mac-arm64.dmg`** (puces M1/M2/M3/M4) ou **`Arcanes-1.0.0-mac-x64.dmg`** (Intel).
2. Ouvrez le `.dmg` et glissez **Arcanes** dans le dossier **Applications**.
3. **Note bêta (Gatekeeper)** : cette version de test n'est pas encore notarisée par Apple, donc macOS refuse le premier lancement. Fermez le message, ouvrez *Réglages Système → Confidentialité et sécurité*, descendez jusqu'à la ligne qui cite Arcanes, cliquez sur **Ouvrir quand même** et confirmez. Sur macOS 13 et 14, un **clic droit** sur Arcanes dans *Applications* → **Ouvrir** suffit aussi.
4. Si macOS affiche que l'app « est endommagée », ouvrez le Terminal, lancez `xattr -dr com.apple.quarantine /Applications/Arcanes.app`, puis rouvrez Arcanes.

---

## Vérification d'intégrité (SHA-256)

| Fichier | Plateforme | Empreinte SHA-256 |
| :--- | :--- | :--- |
| `Arcanes-1.0.0-Setup-x64.exe` | Windows 10/11 (x64) | `e116f41237cba15adbc89aecd1f0e89d0104d7805a0c56c7c788e60875fc9ea7` |
| `Arcanes-1.0.0-mac-arm64.dmg` | macOS Apple Silicon | `7ca0a2058960324a5e93e3f6be76c0fb11533209bfabae0105e7f92cd5151de3` |
| `Arcanes-1.0.0-mac-x64.dmg` | macOS Intel | `960adb3eeaade15fe3a4853306e80922fefb0803b8b4599a56019895f38bd105` |

Vérifier sur Windows (PowerShell) :

```powershell
Get-FileHash .\Arcanes-1.0.0-Setup-x64.exe -Algorithm SHA256
```

Vérifier sur macOS (Terminal) :

```bash
shasum -a 256 Arcanes-1.0.0-mac-arm64.dmg
```

---

## Ce que vous pouvez tester

Votre regard d'utilisateur réel est précieux. Voici un parcours de 10 minutes pour éprouver l'essentiel :

- [ ] **Installation &amp; démarrage** : clarté des écrans d'installation, icône bureau, ouverture d'un premier PDF par glisser-déposer.
- [ ] **Lecture &amp; confort** : basculer en mode sombre / clair, tester la barre flottante puis la barre fixe en haut dans les Réglages, passer en Anglais puis revenir en Français.
- [ ] **Annotations** : surligner un passage, poser une note, ajouter un tampon, vérifier le volet Commentaires et enregistrer.
- [ ] **Pages &amp; OCR** : fusionner 2 PDF, tester l'OCR complet ou par zone tracée à la souris sur un document scanné.
- [ ] **Sécurité** : tester le caviardage irréversible (vérifiez qu'il est impossible de copier le texte masqué dans le PDF enregistré) et le chiffrement par mot de passe.
- [ ] **Usage quotidien** : redimensionner la fenêtre et les volets latéraux, fermer puis rouvrir l'app pour confirmer que vos préférences sont mémorisées.

---

## Signaler un bug ou donner votre avis

Ouvrez un ticket directement dans l'onglet **[Issues](../../issues/new/choose)** :

- **Signaler un bug** : décrivez les étapes, votre système (Windows/macOS) et joignez une capture d'écran si possible.
- **Retour produit / suggestion** : dites ce qui vous a semblé fluide, confus ou manquant.

*Ne joignez jamais de document PDF confidentiel dans un ticket public.*

---

## Propriété intellectuelle &amp; confidentialité

**Arcanes** est un logiciel propriétaire créé et édité par **Joseph Deffayet**.  
Toute reproduction, redistribution, décompilation ou rétro-ingénierie sans autorisation écrite préalable est interdite. Les versions publiées dans ce dépôt sont mises à disposition exclusivement pour les besoins de test.

© 2026 Joseph Deffayet · Tous droits réservés.
