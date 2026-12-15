# Passation — rPdf

Écrit le 15 décembre 2026, après avoir sorti le dépôt de PdfCraft. Vérifié sur
`C:\Users\Romain\Documents\GitHub\rpdf` (Windows 11, Rust 1.100.1 stable MSVC, Git Bash).

## 1. Où en est le projet

rPdf est un lecteur/éditeur PDF **Windows**, dont toute l'interface est dessinée sur le CPU avec
`cpui` 0.3 (pas de GPU, pas de webview), en français. C'est une reprise de PdfCraft
(`storytold/pdfcraft`) : le moteur (`crates/engine`), le rendu (`crates/render`) et les crates
sous-jacentes sont inchangés ; `crates/ui-cpui` + `apps/rpdf` sont l'interface et son binaire ;
`crates/ui-egui` reste l'implémentation egui d'origine, gardée comme référence et hors du build par
défaut.

- Dépôt : https://github.com/r0mish/rpdf — **plus un fork** : il a quitté le réseau de forks de
  PdfCraft (`Settings ▸ Danger Zone ▸ Leave fork network`), donc plus rien de sa CI, de ses releases
  ni de son identité ne dépend de `storytold/*`.
- Version : **0.1.0** (`cargo xtask version`), la sienne ; 0.23.1 était celle de l'amont.
- Release : https://github.com/r0mish/rpdf/releases/tag/v0.1.0, publiée par
  `.github/workflows/release.yml` avec `rpdf-0.1.0-windows-x64.msi`,
  `rpdf-0.1.0-windows-x64-portable.zip` et `SHA256SUMS.txt`.
- Tout est dit « rPdf » à l'écran (titre de fenêtre, en-tête, À propos, installeur, éditeur,
  raccourcis, menus contextuels) ; les noms techniques restent en minuscules (`rpdf.exe`,
  `rpdf-*` pour les 41 crates, clés de registre, `%APPDATA%\rpdf`).
- Documentation : `README.md` (anglais) et `README.fr.md` (français), qui se lient l'un l'autre.

## 2. Ce qui a changé le 15 décembre

- **CI et release autonomes.** `ci.yml` et `release.yml` ne font plus appel aux workflows
  réutilisables de `storytold/craft-common-actions` ni à aucun autre dépôt : tout passe par
  `actions/*`, rustup et les scripts du dépôt.
  - `ci.yml` : Windows seulement — la construction avec ses ressources Windows, les tests et les
    doctests (les mêmes crates qu'avant), les contrôles du dépôt (fmt, assets, layers, parity) et
    une tâche « installateur » (contrats WiX et notices de polices).
  - `release.yml` : un tag `v*` refuse de construire si le tag ne correspond pas à
    `[workspace.package] version`, teste `rpdf-ui-cpui`, lance
    `packaging/windows/package.ps1 -Arch x64`, publie MSI + zip + `SHA256SUMS.txt`. Lancé à la main,
    il produit les mêmes fichiers en artefact, sans publier.
- **Quatorze workflows amont supprimés** : `release.yml` multi-OS, `rpdf-release.yml`, `freebsd`,
  `nix`, `sonarcloud`, `nightly*`, `nightly-dispatch`, `nightly-sign`, `nightly-macos`,
  `cache-prune`, `house-rules`, `packaging-lint`, `windows-arm64`. `fuzz.yml` reste : il n'appelle
  rien de la suite.
- `Cargo.toml` : `repository = https://github.com/r0mish/rpdf`.
- `docs/releasing.md` réécrit pour le pipeline Windows ; `docs/contributors.md` et
  `docs/development.md` corrigés là où ils décrivaient l'ancien pipeline.
- **Six outils retirés de la fenêtre**, à la demande du propriétaire : mesure d'objets,
  préparation à l'accessibilité, prépresse, actions guidées, JavaScript, index de recherche
  (`crates/ui-cpui/src/chrome.rs`, `HIDDEN_GROUPS`). Leurs commandes restent dans le registre du
  moteur, donc la CLI et l'automatisation les atteignent toujours ; seule cette interface cesse de
  les proposer. La catégorie « Customize & Automate », qui ne contenait qu'eux et `ai`, n'a plus
  d'onglet.

## 3. Ce qui est vérifié sur cette machine

- `packaging/windows/package.ps1 -Arch x64` de bout en bout, sans `CRAFT_FONTS_DIR` :
  binaires en CRT statique, en-têtes PE contrôlés, `test-msi.ps1` (24 cas de portée, contrat de
  registre, dialogues), `check-install-policy.ps1`, MSI 53,9 Mo, zip portable 66,4 Mo,
  `rpdf-cli --version` → `rpdf-cli 0.1.0`, `Source: https://github.com/r0mish/rpdf`.
- `cargo xtask assets` (137 assets), `cargo xtask layers` (41 crates), `cargo xtask parity`,
  `cargo fmt --all -- --check` : verts.
- `actionlint` 1.7.12 sur les deux workflows : aucune erreur.
- **Rouge ou non lancé, à savoir avant de conclure quoi que ce soit :**
  - `cargo xtask license-check` échoue sur `docs/brand/LICENSE-brand.txt`, absent du dépôt depuis
    `3798e8f17` : c'est antérieur à ces changements, pas une régression.
  - `cargo xtask french --check` n'a pas tourné : il exige `CRAFT_I18N_DIR` (catalogue craft-i18n).
  - `cargo xtask ci` complet, `cargo clippy --workspace` et `cargo test -p rpdf-ui-cpui` n'ont pas
    tourné ici. `cargo test -p rpdf-ui-cpui` fait partie du workflow Release ; le reste n'est lancé
    par personne : la CI GitHub est Windows seulement et ne lance pas `cargo xtask ci`.

## 4. Outillage installé sur cette machine (sans admin)

- `~/.dotnet` : SDK .NET 8.0.428 (script `dotnet-install.ps1`), et `~/.dotnet/tools/wix.exe` :
  WiX 5.0.2 (`dotnet tool install --global wix --version 5.0.2`).
- `~/tools/pwsh` : PowerShell 7.7.1 (archive officielle), puisque `pwsh` n'était pas installé.
- `~/tools/actionlint.exe` : 1.7.12.

## 5. Reconstruire et republier

```sh
# binaires + MSI + zip, avec les contrôles de l'installeur
export PATH="$HOME/.dotnet:$HOME/.dotnet/tools:$HOME/tools/pwsh:$PATH"
export DOTNET_ROOT="$HOME/.dotnet"
pwsh -NoProfile -ExecutionPolicy Bypass -File packaging/windows/package.ps1 -Arch x64

# contrôle de l'installeur seul, sans reconstruire
pwsh ... -File packaging/windows/package.ps1 -Arch x64 -SkipBuild -BuiltWithoutCraftFonts
```

Les sorties vont dans `dist/release/` (ignoré par git). Pour publier : monter la version
(`cargo xtask version set X.Y.Z`), commiter, puis `git tag vX.Y.Z && git push origin vX.Y.Z` — le
workflow construit et publie. Rien à téléverser à la main.

Repères : `CRAFT_I18N_DIR` (catalogue de traduction, sinon `target/craft-i18n`), `CRAFT_FONTS_DIR`
(facultatif, `../craft-fonts`), `RPDF_CPU_NO_SETTINGS=1` pour photographier l'interface sans toucher
aux réglages, `WINDOWS_CERTIFICATE`/`AZURE_*` pour signer (rien n'est signé aujourd'hui).

## 6. Ce qui reste à faire

Par ordre d'importance pour un usage réel, y compris sur RDS.

### 6.1 La désinstallation laisse l'enregistrement derrière elle

Constat vérifié le 15 décembre : après `msiexec /x`, les clés `HKCU\Software\Classes\.pdf`,
`…\Classes\rpdf.Document`, `…\Classes\Applications\rpdf.exe`, `HKCU\Software\rpdf` et
`…\App Paths\rpdf.exe` restent en place (les fichiers, eux, partent). Conséquence : après une
désinstallation, `.pdf` pointe encore vers un ProgID dont l'exécutable a disparu (Windows affiche
alors le sélecteur d'application). Défaut antérieur aux changements récents.

À faire : comprendre pourquoi les lignes `Registry` des composants ne sont pas supprimées
(probablement la résolution `HKMU` à la désinstallation), corriger, et ajouter au contrôle un cas
« après suppression, plus aucune clé » dans `packaging/windows/test-msi.ps1` ou un test PowerShell
d'installation réelle.

### 6.2 Signature du code

Le MSI et l'exe ne sont pas signés : SmartScreen avertit à chaque téléchargement, et certains
serveurs RDS bloquent les installeurs non signés par stratégie. `packaging/windows/sign.ps1` attend
`WINDOWS_CERTIFICATE` (ou les variables `AZURE_*`) ; `release.yml` les lit dans les secrets du
dépôt et laisse les fichiers non signés en affichant un avertissement. À faire : obtenir un
certificat, poser les secrets, vérifier la signature sur un poste.

### 6.3 Identifiants encore hérités de l'amont

Ni l'icône ni l'éditeur ne sont plus ceux de l'amont, mais plusieurs **identifiants techniques**
portent encore l'organisation d'origine : `ai.storyteller.rpdf` (icônes hicolor, `.desktop`,
metainfo, AppImage/Flatpak), `com.rpdf.app` (`app_id` de la fenêtre dans
`crates/ui-cpui/src/app.rs`), et `packaging/nightly-*` qui teste des sujets de certificat
« Learning Machines Inc ». À renommer si tu publies hors Windows (le renommage touche les noms de
fichiers d'icônes et `ATTRIBUTION.toml`, donc à faire d'un bloc).

### 6.4 Vérifications jamais lancées sur cette machine

`cargo xtask ci` complet, `cargo clippy --workspace --all-targets -- -D warnings`,
`cargo xtask wasm`, `cargo xtask i18n-report`, `cargo xtask license-check` (cassé, §3). La CI GitHub
ne les lance pas non plus : elle construit, teste et vérifie le dépôt sous Windows, mais clippy, wasm
et `cargo xtask ci` restent à lancer à la main.

Deux défauts connus, antérieurs, que la CI évite plutôt que de les afficher :

- `cargo test --workspace` échoue sur `apps/rpdf-egui` : ses trois tests (`tests/help.rs`,
  `startup_log.rs`, `winit_startup_token.rs`) demandent `CARGO_BIN_EXE_rpdf`, un binaire qui a quitté
  ce paquet pour `apps/rpdf` lors du renommage. À corriger en les pointant sur le vrai binaire (ou en
  les déplaçant dans `apps/rpdf/tests/`). La CI exclut `rpdf-egui`, hors construction par défaut.
- Trois tests de `crates/ui-egui` échouent sur un exécutant Windows, les 1707 autres passent :
  `stamps::first_custom_stamp_uses_the_current_language_then_keeps_the_saved_category` (le catalogue
  de traduction n'est pas fourni à la CI), `ui::tabs_shrink_to_fit_then_arrows_step_through_them_and_open_stays_in_sight`
  et `viewer::the_space_audit_never_shows_another_documents_figures`. La CI exclut `rpdf-ui-egui`
  jusqu'à ce qu'ils soient corrigés ou que `CRAFT_I18N_DIR` soit fourni par un job dédié.
- `cargo clippy --workspace -- -D warnings` échoue sur `rpdf-ui-cpui` : `the loop variable 'level' is
  used to index 'draft.levels'` (lint `needless_range_loop`). À corriger dans le code, pas par un
  `allow` (AGENTS.md règle 13).

### 6.5 Test d'installation réelle

Tous les contrôles de l'installeur lisent la base MSI sans installer. Il reste à faire, une fois,
sur une machine propre **élevée** puis sur un vrai hôte RDS : installation par machine, ouverture
d'un PDF par double-clic pour un compte neuf, deux utilisateurs en session simultanée, mise à jour
par-dessus une version précédente, puis désinstallation.

### 6.6 Menus et détails d'intégration

- `%APPDATA%\rpdf\settings.json` par utilisateur : bon pour RDS, à documenter côté déploiement.
- Installation silencieuse : passer `ALLUSERS=1` (`msiexec /i … ALLUSERS=1 /qn`), l'assistant ne
  sert à rien en déploiement.
- Vérifier le rendu de l'icône dans la barre des tâches et dans l'Explorateur après installation
  (l'exe a bien la ressource ; à confirmer sur un poste installé).

### 6.7 Nettoyages divers

- L'ancien dépôt `r0mish/pdfcraft-snapshot` existe toujours : à supprimer depuis l'interface
  GitHub.
- Documentation encore écrite pour l'application egui de l'amont, ou pour un pipeline multi-OS :
  `ROADMAP.md`, `docs/gaps.md`, `docs/roadmap.md`, `docs/egui-037-migration-plan.md`,
  `docs/hardware-parity.md`, `docs/target-app-parity.md`. À réécrire ou à déplacer dans
  `docs/legacy/`.
- `packaging/linux`, `packaging/macos`, `packaging/freebsd`, `packaging/web` et les scripts
  `packaging/nightly-*` ne sont plus appelés par aucun workflow : les garder comme référence, ou
  les retirer.
- Le générateur d'icônes n'est pas commité (`target/make-icon.py` dans l'ancienne session) alors
  que `packaging/icons.sh` (qui rend les PNG depuis le SVG) demande `resvg`. Commite le générateur
  ou installe `resvg`, sinon icônes et SVG peuvent diverger.
- Le catalogue `docs/` de l'amont cite encore 102 fonctionnalités « shipped » sans outil
  d'automatisation (`cargo xtask parity`), et le README liste ce qui n'est pas implémenté
  (signatures numériques, OCR, accessibilité, mesure, comparaison, console JS, édition de texte
  existant). C'est le vrai backlog produit, indépendant de l'empaquetage.
- Les dépendances de code viennent toujours de `storytold/*` via git (`craft-libs`, `egui`, `hayro`,
  `krilla`) : c'est voulu (AGENTS.md règle 10), mais c'est la seule dépendance qui reste à
  l'organisation d'origine.

## 7. Ce que la fenêtre ne fait pas encore, et où le brancher

Le moteur et l'automatisation savent déjà faire bien plus que `crates/ui-cpui`. Ce qui manque est
donc surtout du câblage d'interface ; les commandes, elles, existent et sont testées.

- **Signature numérique** : `crates/sign` fait le PKCS#12 (`pkcs12.rs`), le CMS/PKCS#7 (`cms.rs`),
  l'horodatage et la validation, et `sign.digital`, `sign.certify`, `sign.certify_invisible`,
  `sign.validate` sont dans le registre. `crates/ui-egui` les exécute (son `sign_ui`, ses tests
  `crates/ui-egui/tests/it/signing.rs`). `crates/ui-cpui` ne traite que `sign.validate`
  (`protect.rs`) : il manque la boîte de dialogue (choix du `.p12`, empreinte du certificat,
  apparence de la signature, raison et lieu) et le dessin de l'apparence dans la page.
- **Remplissage** : les formulaires sont faits (`form.*`, `crates/ui-cpui/src/forms.rs` : ajout,
  valeur, aplatissement, ordre de tabulation, import/export). Le « Fill & Sign » d'Acrobat
  (`sign.fill.text`, `.check`, `.cross`, `.dot`, `.line`, `.date`, `.signature`, `.initials` et les
  variantes `change`/`remove`) n'a pas d'outil de canevas ici : il faut un placement au clic, une
  capture de signature (tracé ou image enregistrée) et la commande correspondante.
- **OCR** : `crates/ocr` reconnaît le texte (ocrs, tesseract), produit la couche de texte et
  `ocr.recognize`, `ocr.recognize_batch`, `ocr.enhance`, `ocr.enhance_camera`, `ocr.correct` sont
  dans le registre et dans `crates/ui-egui/src/workflows/ocr_ui.rs`. Rien de tout cela n'est branché
  dans `crates/ui-cpui` : il manque les dialogues (choix de la langue, pages, progression sur le
  fil de travail) et la correction du texte reconnu.
- **Numérisation** : il n'existe **aucune** prise en charge d'un scanner (ni WIA, ni TWAIN) dans le
  dépôt ; `crates/engine/src/scan_clean.rs` et `camera_clean.rs` nettoient des images déjà obtenues.
  C'est la seule des quatre demandes qui exige du code neuf côté moteur, avec une dépendance à
  choisir et à faire valider (AGENTS.md règle 26 : la licence doit être dans
  `standards/licences.md` avant d'ajouter la dépendance). Les chemins praticables : un exécutable
  externe (scanimage sous Linux) invoqué par le processus, ou une petite crate Windows WIA.

## 8. À ne pas casser

- Les mentions de l'amont exigées par les licences : `LICENSE-MIT`, `LICENSE-APACHE`,
  `ATTRIBUTION.toml`/`.md`, `NOTICE`, `AGENTS.md`, les URL `storytold/*`, et la phrase du README qui
  dit que le code descend de PdfCraft. **Ne pas** les renommer.
- `UpgradeCode` du MSI (`EA00C367-…`) : le changer casse les mises à jour par-dessus une version
  existante.
- `ATTRIBUTION.toml` : toute modification d'asset exige de rafraîchir son `sha256` puis
  `cargo xtask assets --write` (le contrôle refuse un hash périmé).
- `Cargo.lock` doit rester à jour (`--locked` dans les workflows et les scripts d'empaquetage).
- Le tag doit correspondre à `[workspace.package] version` : `release.yml` refuse de construire
  sinon.
