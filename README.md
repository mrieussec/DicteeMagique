<div align="center">

# La Dictée Magique

**Recréation web fidèle du jouet électronique culte de Texas Instruments (1981)**

*Speak & Spell · en français · dans ton navigateur*

[**▶ Jouer maintenant**](https://dicteemagique-de010.web.app)

[![Live Demo](https://img.shields.io/badge/demo-en%20ligne-brightgreen?style=for-the-badge)](https://dicteemagique-de010.web.app)
[![Texas Instruments](https://img.shields.io/badge/Texas%20Instruments-1981-D4001C?style=for-the-badge)](https://en.wikipedia.org/wiki/Speak_%26_Spell_(toy))
[![No Build](https://img.shields.io/badge/build-aucun-FFD700?style=for-the-badge)]()
[![Vanilla JS](https://img.shields.io/badge/vanilla-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-yellow?style=for-the-badge)]()

</div>

---

## Aperçu

Une recréation pixel-près du jouet original : boîtier rouge moulé, **afficheur VFD vert phosphore**, clavier alphabétique jaune-ambre et **synthèse vocale française** native. Un seul fichier HTML, zéro dépendance, jouable hors-ligne.

> *« La Dictée Magique est l'un des premiers produits grand public à utiliser la synthèse vocale à bas coût. »*
> — Texas Instruments, 1981

---

## Comment jouer

Choisis un **mode**, un **niveau**, et c'est parti.

### Modes de jeu

| Mode | Description |
|------|-------------|
| **ÉPELER** | La voix prononce un mot. Tape-le lettre par lettre. |
| **MOT MYSTÈRE** | Le mot s'affiche avec des lettres cachées. Complète les blancs. |
| **DIS-LE** | Mémorise le mot affiché pendant 3 secondes, puis épelle-le de mémoire. |
| **LETTRE** | La voix dit une lettre. Appuie sur la bonne touche. |

### Niveaux de difficulté

| Niveau | Longueur des mots | Exemples |
|:------:|:-----------------:|----------|
| **1** | 2–3 lettres | EAU · JEU · AMI |
| **2** | 4 lettres | LUNE · VENT · PAIN |
| **3** | 5 lettres | FLEUR · TRAIN · NUAGE |
| **4** | 6–7 lettres | SOLEIL · DRAGON · MAISON |

### Commandes

| Bouton | Raccourci clavier | Action |
|--------|-------------------|--------|
| **♪ RÉPÉTER** | `Espace` | Rejoue la prononciation |
| **⌫ EFFACER** | `Backspace` | Efface la dernière lettre |
| **✓ ENTRER** | `Entrée` | Valide la réponse |
| Lettres | `A` – `Z` | Saisir une lettre |

---

## Lancer le jeu

### En ligne

> **[dicteemagique-de010.web.app](https://dicteemagique-de010.web.app)** — rien à installer.

### En local

Le jeu tient dans un **fichier HTML autonome**. Pas de serveur, pas de `npm install`, pas de build.

```bash
open index.html
```

Ou glisse-dépose le fichier dans n'importe quel navigateur moderne.

---

## Fonctionnalités

- **Synthèse vocale française** native (Web Speech API) — Chrome, Safari, Firefox
- **Feedback temps réel** : flash vert sur réussite, flash rouge sur erreur
- Chaque lettre est **prononcée à la frappe**
- **Score et compteur de mots** affichés en continu
- **100+ mots français** soigneusement sélectionnés sur 4 niveaux
- **Tactile et clavier** : compatible mobile et desktop
- **Hors-ligne** : un seul fichier, ouvrable depuis le disque

---

## Sous le capot

Un seul fichier `index.html`. HTML, CSS et JavaScript vanilla. Aucune dépendance externe.

| Composant | Implémentation |
|-----------|---------------|
| Afficheur VFD | Effet phosphore vert via `text-shadow` CSS |
| Voix | `SpeechSynthesisUtterance` (`lang: fr-FR`) |
| Clavier | `keydown` (physique) + `click` (souris/tactile) |
| Boîtier | Dégradés CSS, pas d'images |

---

## Inspiration

Le jouet original comportait **142 mots** répartis en 4 niveaux de difficulté, élaborés avec le linguiste **Jacques Capelovici** (Maître Capello).

Il a notamment été utilisé par **E.T.** dans le film de Steven Spielberg (1982) pour appeler sa planète.

---

<div align="center">

Fait avec ♥ — un seul fichier HTML, comme à l'ancienne.

</div>
