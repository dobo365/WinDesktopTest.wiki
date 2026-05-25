# Titre Principal H1

Voici un paragraphe standard de texte fictif. Il permet de valider l'espacement par défaut entre les blocs de texte et les titres.

Ce paragraphe contient un saut de ligne forcé en insérant deux espaces en fin de ligne  
et continue directement sur cette nouvelle ligne.

## Titre H2 : Styles et Formatage

Vérification de la mise en forme des caractères :
* Ce texte est en **gras** (strong).
* Ce texte est en *italique* (emphase).
* Ce texte combine le ***gras et l'italique***.
* Ce texte est ~~biffé ou rayé~~.

### Titre H3 : Listes

#### Liste à puces (Non ordonnée)
* Premier élément principal
* Deuxième élément avec une sous-liste :
    * Sous-élément imbriqué A
    * Sous-élément imbriqué B
* Troisième élément principal

#### Liste numérotée (Ordonnée)
1. Étape initiale obligatoire
2. Étape intermédiaire de traitement
3. Étape finale de validation

#### Liste de tâches (Spécifique GFM / GitHub)
- [x] Tâche complétée
- [ ] Tâche en attente

### Titre H4 : Citations et Code

> Il s'agit d'une citation imbriquée sur un bloc complet.
> On peut y ajouter plusieurs lignes de texte fictif.

Pour intégrer du code en ligne, utilisez les accents graves comme `let data = 42`. Pour un bloc de code complet avec coloration syntaxique :

```javascript
function testRendu(statut) {
    if (statut === true) {
        return "Rendu OK";
    }
}
```

### Titre H5 : Liens et Images

Vous pouvez insérer un [Lien Externe GitHub Docs](https://github.com) ou ajouter une image avec un texte alternatif :

![Logo Placeholder](https://placeholder.com "Survol")

### Titre H6 : Tableaux (GFM vs BarelyML)

| Identifiant | Nom du Produit | Statut |
| :--- | :---: | ---: |
| #001 | Élément Gauche | En stock |
| #002 | Élément Centré | *Épuisé* |
| #003 | Élément Droite | **Faible** |
| #004 | Élément Centré | ~~Faible~~ |
| #005 | Élément Centré | Go to [Google.com](www.google.com)!  |

### Section : Balises HTML Pures

Cette section utilise du HTML brut pour tester la tolérance et le rendu des deux moteurs.

<p align="center">
  <b>Texte centré en HTML</b> avec du texte en <u>souligné</u> et du texte en <mark>surligné (badge/highlight)</mark>.
</p>

Un saut de ligne horizontal via une balise HTML :
<hr />

Un bloc déroulant (accordéon) natif :
<details>
  <summary>Cliquez pour afficher le texte masqué (Balise details)</summary>
  <p>Ce texte fictif n'apparaît que lorsque l'utilisateur déroule le bloc en cliquant sur le titre ci-dessus.</p>
</details>

<br />

En fin de document, voici une note de bas de page[^1] (généralement exclusive à GitHub).

[^1]: Ceci est le texte de la note de bas de page pour tester la compatibilité du parseur.
