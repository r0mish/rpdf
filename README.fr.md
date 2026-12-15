Français | [English](README.md)

# rPdf

Un lecteur et éditeur PDF dessiné entièrement sur le CPU : pas de GPU, pas de vue web. La fenêtre,
les menus, les panneaux et l'affichage des pages sont peints par [`cpui`](https://crates.io/crates/cpui)
0.3, et les pages sont rastérisées par le pool de rendu CPU du document lui-même.

rpdf est une version modifiée de la base de code PdfCraft (storytold/pdfcraft). Ce qu'elle garde, et
ce qu'elle remplace :

- `crates/engine`, `crates/render` et toutes les crates sous-jacentes sont inchangés : ouvrir,
  modifier, rendre, exporter et vérifier un document, c'est le travail du moteur.
- `crates/ui-cpui` et `apps/rpdf` sont nouveaux : l'application est écrite contre le registre de
  commandes du moteur (`rpdf_engine::commands`), donc une modification faite depuis un panneau est
  la même modification que celle faite par la CLI et par l'interface d'automatisation.
- `crates/ui-egui` reste dans l'arborescence comme référence de comportement, celle contre laquelle
  cette interface est vérifiée. Elle ne fait pas partie de la construction par défaut.

Windows seulement, pour l'instant : l'interface CPU n'a été construite et vérifiée que sur Windows.

## Lancer

Rust 1.95 ou plus récent.

```sh
cargo run -p rpdf -- chemin/vers/document.pdf
cargo run -p rpdf                      # fenêtre vide ; puis « + Ouvrir »
```

Une construction de publication est liée comme une application fenêtrée : double-cliquer sur
`target/release/rpdf.exe` ouvre la fenêtre, sans console. Une construction de débogage garde la
console, où le journal et une erreur de démarrage restent lisibles ; la construction de publication
signale une telle erreur dans une boîte de dialogue native. Construisez-la avec
`cargo build --release -p rpdf`.

Les polices latines de l'interface, dans `assets/fonts/`, sont utilisées telles quelles. Le jeu de
polices supplémentaire est facultatif : pointez `CRAFT_FONTS_DIR` vers une copie de
`storytold/craft-fonts` pour construire avec, et tout fonctionne sans.

## Langue

La fenêtre parle français. L'anglais reste la clé dans le code : un libellé est écrit une fois, en
anglais, à travers `text::tr`, et son français vient d'une table générée par `cargo xtask french` à
partir du catalogue de traduction, plus `crates/ui-cpui/fr-extra.tsv` pour les phrases que le
catalogue n'a pas. La commande écrit `crates/ui-cpui/src/text/fr.rs` ; avec `--check`, elle n'écrit
rien et signale les phrases sans français, qui s'affichent alors en anglais.

## Ce qu'il fait

La fenêtre suit la disposition de référence de l'interface qu'elle remplace : une rangée d'onglets de
documents au-dessus d'une rangée de navigation avec un bouton de menu, les catégories d'outils, un
champ qui trouve un outil et les actions de la vue ; un volet « Tous les outils » à gauche ; une
bande d'outils flottant au-dessus des pages ; une colonne d'icônes le long du bord droit, qui porte
les panneaux et les commandes de la vue ; et un avis au-dessus des pages quand le document a des
champs de formulaire. La palette (`crates/ui-cpui/src/theme.rs`) est un habillage gris clair avec des
surfaces blanches et un accent bleu, doublé d'une version sombre.

Lecture : rendu des pages sur le CPU avec un cache de rasters, dispositions continue et page par page,
zoom, vue pivotée, barre de défilement verticale sur la vue des pages, sélection et copie de texte,
recherche avec surlignage des occurrences, onglets, panneaux latéraux (Pages, Signets, Commentaires,
Champs, Pièces jointes, Signatures, Calques, Propriétés, Recherche), thème sombre et fichier de
réglages.

Édition, à travers les modules d'outils dans `crates/ui-cpui/src/` : notes, zones de texte,
surlignages, soulignements, barrés, soulignements ondulés, encre, lignes, flèches, carrés et cercles ;
annotation et caviardage ; organisation des pages, copie, collage, rotation, suppression, duplication,
inversion, insertion, extraction, séparation, numérotation, recadrage, zones, combinaison, et création
d'un document à partir de fichiers, d'images ou de plusieurs fichiers à la fois ; signets, liens,
pièces jointes, en-têtes et pieds de page, filigranes, fonds, repères de tirage, filets, conversion de
couleurs ; champs de formulaire (remplissage, ajout, aplatissement, ordre de tabulation, import et
export de données) ; import, export et synthèse des commentaires ; mots de passe, permissions,
suppression des informations cachées, conversion PDF/A, validation des signatures ; impression, export
image, texte, Office, HTML et RTF, optimisation et audit de l'espace, et comptage des mots.

Le travail long quitte le thread de l'interface : ouvrir un fichier, optimiser ou réduire un document,
l'audit de l'espace et le comptage des mots tournent sur un thread de travail et rendent la main par le
waker de la coque.

## Ce qui n'y est pas encore

- Les signatures numériques (`sign.digital`, `sign.certify`, `sign.certify_invisible`) et Remplir et
  signer (`sign.fill.*`).
- Les annotations : polygone, polyligne, nuage, bulle, caret, tampon, gomme, surlignage à main levée.
- L'OCR (`ocr.*`), les vérifications d'accessibilité (`a11y.*`), la mesure (`measure.*`), la
  comparaison de documents (`doc.compare`), la console JavaScript (`tools.js_console`,
  `tools.document_js`).
- Toutes les images du document en fichiers (`export.all_images`), parce que le type d'export
  d'images du moteur n'est pas ré-exporté par `rpdf_engine`.
- La modification d'un texte existant (`edit.edit_text`), Créer depuis le presse-papiers
  (`create.clipboard`), la fusion de données de formulaire (`form.merge_data`), `actions.*`,
  `app.preferences` et `view.palette`.
- L'impression construit son PDF prêt à imprimer sur le thread de l'interface : le moteur n'offre pas de
  thread de travail pour cela.
- Les boîtes de dialogue et les menus sont encore jeunes : une commande absente de cette
  construction le dit dans la barre d'état au lieu de faire silencieusement autre chose.

## Versions publiées

Un tag poussé en `v*` (par exemple `git tag v0.1.0 && git push origin v0.1.0`) lance
[`.github/workflows/release.yml`](.github/workflows/release.yml) sur un runner Windows.
Le workflow refuse un tag qui ne correspond pas à `[workspace.package] version`, teste l'interface
CPU, puis lance `packaging/windows/package.ps1`, qui construit les deux binaires avec le CRT statique,
vérifie le contrat de l'installeur et publie une version contenant
`rpdf-<version>-windows-x64.msi` (installation par machine par défaut) et
`rpdf-<version>-windows-x64-portable.zip`. Lancé à la main, le workflow construit les deux mêmes
fichiers et les garde comme artefact de workflow, sans rien publier.

La CI (`.github/workflows/ci.yml`) n'a besoin de rien venant d'un autre dépôt, et tourne sous Windows
seulement : la construction avec ses ressources Windows, les tests et les doctests, les contrôles du
dépôt (fmt, assets, layers, parity) et les contrats de l'installeur.

## Contrôles

```sh
cargo fmt --check
cargo clippy -p rpdf-ui-cpui --all-targets -- -D warnings
cargo test -p rpdf-ui-cpui
cargo build -p rpdf
cargo xtask french --check   # chaque libellé a son français
cargo xtask ci          # tous les contrôles du dépôt : fmt, clippy, tests, assets, layers, wasm, parity, i18n
```

L'interface peut aussi être photographiée sans fenêtre, ce qui est la façon dont les captures d'une
modification sont faites. `RPDF_CPU_NO_SETTINGS` est obligatoire, pour qu'une capture ne touche jamais
vos réglages :

```sh
RPDF_CPU_NO_SETTINGS=1 cargo run -q -p rpdf-ui-cpui --example capture -- --sample target/captures/sample.png
RPDF_CPU_NO_SETTINGS=1 cargo run -q -p rpdf-ui-cpui --example capture -- --sample target/captures/organize.png --command page.organize
```

`--help` sur cet exemple liste les options : taille, échelle, page, panneau, recherche, thème, vue,
zoom, disposition, outil, glisser, commandes, clics et saisie.

## Arborescence

| Chemin | Ce que c'est |
|---|---|
| `crates/` | Une crate par sujet, en couches ; rien sous la couche d'interface ne dépend de cpui, egui, winit, eframe ou rfd. |
| `crates/ui-cpui` | L'interface : coque, vue des pages, habillage, colonne d'icônes, thème, panneaux, boîtes de dialogue et les modules d'outils. |
| `apps/rpdf` | Le binaire de bureau : une fenêtre autour de `crates/ui-cpui`. |
| `apps/rpdf-cli` | La CLI et le serveur MCP au-dessus des mêmes commandes, inchangés. |
| `crates/ui-egui` | L'interface egui, gardée comme référence de comportement ; hors de la construction par défaut. |
| `parity/`, `docs/`, `xtask/` | Les entrées de parité des fonctionnalités, la documentation et les contrôles du dépôt. |

## Licence

MIT OR Apache-2.0, au choix : voir [LICENSE-MIT](LICENSE-MIT) et
[LICENSE-APACHE](LICENSE-APACHE). Les mentions de copyright des auteurs de la base de code PdfCraft
dont cette construction dérive sont conservées dans ces fichiers, comme les licences l'exigent.
