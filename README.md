# La Dictée Magique

Recréation web du jouet électronique **La Dictée Magique** de Texas Instruments (1981), connu sous le nom *Speak & Spell* en version anglaise.

![La Dictée Magique](https://img.shields.io/badge/Texas%20Instruments-1981-red?style=flat-square)
![HTML](https://img.shields.io/badge/HTML-CSS-JS-yellow?style=flat-square)
![Aucune dépendance](https://img.shields.io/badge/d%C3%A9pendances-aucune-green?style=flat-square)

---

## Aperçu

L'interface reproduit fidèlement le jouet original : boîtier rouge, afficheur VFD vert phosphore, clavier alphabétique jaune-ambre et synthèse vocale en français.

---

## Comment jouer

Le jeu propose **4 modes** et **4 niveaux de difficulté**.

### Modes de jeu

| Mode | Description |
|------|-------------|
| **ÉPELER** | La voix prononce un mot. Tape-le lettre par lettre. |
| **MOT MYSTÈRE** | Le mot s'affiche avec des lettres cachées. Complète les blancs. |
| **DIS-LE** | Mémorise le mot affiché pendant 3 secondes, puis épelle-le de mémoire. |
| **LETTRE** | La voix dit une lettre. Appuie sur la bonne touche. |

### Niveaux

| Niveau | Longueur des mots | Exemples |
|--------|-------------------|---------|
| 1 | 2–3 lettres | EAU, JEU, AMI |
| 2 | 4 lettres | LUNE, VENT, PAIN |
| 3 | 5 lettres | FLEUR, TRAIN, NUAGE |
| 4 | 6–7 lettres | SOLEIL, DRAGON, MAISON |

### Boutons

- **♪ RÉPÉTER** — rejoue la prononciation du mot ou de la lettre
- **⌫ EFFACER** — efface la dernière lettre saisie
- **✓ ENTRER** — valide la réponse

### Raccourcis clavier

| Touche | Action |
|--------|--------|
| `A` – `Z` | Saisir une lettre |
| `Entrée` | Valider la réponse |
| `Backspace` | Effacer la dernière lettre |
| `Espace` | Répéter le mot |

---

## Lancer le jeu

Le jeu est un **fichier HTML autonome**, aucun serveur ni installation nécessaire.

```bash
# Ouvrir directement dans le navigateur
open DicteeMagique/index.html
```

Ou glisse-dépose le fichier `index.html` dans n'importe quel navigateur moderne.

---

## Fonctionnalités

- Synthèse vocale française (Web Speech API) — fonctionne sur Chrome, Safari, Firefox
- Chaque lettre est prononcée à la frappe
- Feedback visuel sur l'afficheur VFD (flash vert = correct, flash rouge = erreur)
- Score et compteur de mots en temps réel
- 100+ mots français répartis en 4 niveaux
- Compatible mobile (tactile) et desktop (clavier physique)

---

## Technique

Fichier unique `index.html` — HTML, CSS et JavaScript vanilla, sans dépendance externe.

| Élément | Détail |
|---------|--------|
| Afficheur | Simulation VFD via `text-shadow` CSS |
| Voix | Web Speech API (`SpeechSynthesisUtterance`, `lang: fr-FR`) |
| Clavier | Événements `click` (souris/tactile) + `keydown` (clavier physique) |

---

## Inspiration

> *"La Dictée Magique est l'un des premiers produits grand public à utiliser la synthèse vocale à bas coût."*
> — Texas Instruments, 1981

Le jouet original comportait 142 mots en 4 niveaux de difficulté, élaborés avec le linguiste **Jacques Capelovici** (Maître Capello). Il a notamment été utilisé par E.T. dans le film de Steven Spielberg (1982).
