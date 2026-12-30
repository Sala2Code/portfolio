This is my <a href="https://sala2code.github.io/portfolio/">portfolio</a>, where I showcase my skills and experiences. 

## Écrire un article

1. Duplique [le modèle](_articles/_modele.md) dans `_articles/` et nomme ta copie, par exemple `marche-aleatoire.md`. Utilise des minuscules sans accents, des chiffres et des tirets. Le nom détermine l’adresse de la page, ici `blog/marche-aleatoire.html`.
2. Indique le titre, la date au format `AAAA-MM-JJ` et la langue (`fr` ou `en`). Tu peux supprimer la ligne `summary` si tu ne veux pas de résumé. Écris ton texte après le second `---`. Le site ajoute déjà le titre.
3. Depuis la racine du projet, lance `npm ci` une première fois avec Node.js 22 ou plus récent. Puis lance `npm run blog` après tes modifications et ouvre [la liste des articles](blog/index.html) pour relire le résultat.
4. Ajoute à ton prochain envoi sur GitHub les fichiers Markdown, les éventuelles images et le dossier `blog/` généré. GitHub Pages sert directement le HTML. La liste se classe par date, du plus récent au plus ancien.

Modifie les fichiers de `_articles/`, y compris [la note d’introduction](_articles/_intro.md). La commande régénère les pages de `blog/` et retire celles dont tu as supprimé la source. Pour garder un brouillon hors du blog, commence son nom par `_`. Un brouillon envoyé dans un dépôt public y reste lisible.

### Images et équations

Place tes images dans `assets/blog/` (à créer au besoin). Le chemin est le même depuis le Markdown et depuis la page générée. Donne une description utile entre crochets.

```md
![Fréquence de pile au fil de 1 000 lancers](../assets/blog/frequence.png)

Après $n$ lancers, la fréquence observée vaut

$$
f_n = \frac{1}{n} \sum_{i=1}^{n} X_i.
$$
```

[Temml](https://temml.org/docs/en/supported.html) convertit les formules LaTeX en MathML lors de la génération. Pour une formule longue, utilise un bloc entre deux lignes `$$`. Le lecteur peut faire défiler la formule horizontalement sur mobile.

### Traduction facultative

Écris d’abord dans la langue de ton choix. Pour proposer ensuite une version anglaise de `marche-aleatoire.md`, crée `_articles/random-walk.md` avec cet en-tête, puis ajoute ta traduction.

```yaml
---
title: "A random walk"
date: 2026-01-01
lang: en
translationOf: marche-aleatoire
---
```

Seule la traduction porte `translationOf`, avec le nom de l’original sans `.md`. Les deux versions partagent une entrée et chaque page renvoie vers l’autre. Le site indique quelle version est traduite. Si tu as utilisé une traduction automatique, tu peux préciser en tête du texte, par exemple, *Translated from French with AI assistance, then reviewed by me.* Garde cette mention si elle décrit ta démarche.
