# Journal de la séance 1 : HTML, CSS et Bootstrap

|  |  |
| :---- | :---- |
| **Numéro ETU** | 003777 |
| **Nom et prénoms** | ANJARANANTENAINA Kantonjoary Zava Fifaliana |
| **Date** | 26/12/2026 |
| **Durée réelle** | 2h |
| **Dépôt public** | https\://github.com/Zava07/m1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | 26/12/2026 20:33 |

---

## 1\. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
| :---- | :---- | :---- | :---- | :---- |
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☒ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☒ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☒ | ☐ |
| Tests responsive | ☐ | ☒ | ☐ | ☐ |

---

## 2\. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
| :---- | :---- | :---- | :---- | :---- |
| 17:08 | 1 | Structurer la page liste.html , ajout des 3 equipement avec les 2 états , Validation de la page HTML au validateur |  |  |
| 17:21 | 2 | Reprise de même squelette pour structurer le formulaire.html , ajout des 3 equipement précédente |  |  |
| 18:03 | 3 | habillage avec BootStrap , pour liste.html et formulaire.html | Alignement horizontal du navbar , pour le titre et les liens. Dans footer , alignement centre du texte. | Utilisation de la classe bootstrap dédiée au navbar. Utilisation de text-center et&nbsp; |
| 18:32 | 4 | Capture des differente taille d'écran |  |  |
| 18:45 | 5 | Construction de details.html a partir de la maquette définie |  |  |
| 19:05 | 6 | Ajout du Thème sombre , utilisant data-bs-theme \= “dark” | Compréhension de l’utilisation de data-bs-theme \= “dark”&nbsp; | Guide avec l’IA sur son utilisation et son rôle |

Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : meta viewport sert a indiquer au navigateur comment dimensionner et mettre à l'échelle la page. On sépare thead et tbody pour bien séparer l'entête et les données&nbsp;&nbsp;

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : La différence entre id et name est : id sert à identifier un élément de manière unique dans la page , et name sert à nommer les données envoyées au serveur lors de la soumission. c’est qui servira à PHP

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : la navigation se remplie en dessous de 768px , la classe qui commande ce seuil est navbar-expand-md

---

## 3\. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** : 6 A  
- **Essai seul avant le prompt** : Recherche de son utilisation dans la documentation de BootStrap&nbsp;  
- **Prompt envoyé** : Explique  moi un peu ceci  data-bs-theme="dark" et comment l'utiliser&nbsp;  
- **Réponse retenue** : Bootstrap définit ses couleurs de base dans :root  
- **Réponse rejetée ou modifiée** :  
- **Vérification effectuée** : utilisation du bouton de  
- **Apprentissage** : :L’utilisation de data-bs-theme \= “dark” est plus facile ,rapide et à la fois simple que d'implémenter un nouveau style

---

## 4\. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
| :---- | :---- | :---- | :---- |
|  |  |  |  |

---

## 5\. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) : A  
- **Démarche suivie** : Recherche dans la documentation de Bootstrap , prompt pour demander comment on utilise cela car elle est difficile à trouver dans la documentation  
- **Résultat** (captures dans `journal/seance-01/captures/`) :  
- **Limites constatées** : On ne peut pas maîtriser les couleurs dans dark mode sans utiliser le css personnaliser

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
| :---- | :---- | :---- |
| Nombre de classes sur la page liste |  |  |
| Lisibilité du HTML |  |  |
| Rapidité pour obtenir un premier résultat |  |  |
| Liberté de personnalisation |  |  |

---

## 6\. Auto-évaluation finale (sans IA, de mémoire)

**1\. Quatre balises sémantiques de structure et leur rôle**

header : contient l'entête de la page ou d’une section

nav : regroupe les blocs de liens de navigation

main : encadre le contenue principal et unique de la page

footer : représente le pied de page de la page ou d’une section

**2\. Pourquoi associer `label` et champ avec `for` et `id` ?**

Associer un label à un champ via for et id crée une liaison entre le texte descriptif et l'élément de formulaire

**3\. Effet de `col-md-6` à 500 px, puis à 900 px**

La classe col-md-6 n’agit qu'apparaît de md \>= 768 px , tant que la fenêtre est inferieur a 768px, elle est ignorée

**4\. Différence entre `container` et `container-fluid`**

container : reste centre

container fluide : occupe 100% de la largeur disponible

**5\. Priorité entre `style.css` et Bootstrap pour une même propriété**

Cela depends de son ordre de chargement , CSS gagne si il est chargé après BootStrap

**6\. Intérêt et coût d'un framework CSS**

Rapide , Accessible

---

## 7\. Bilan

- **Une notion maintenant claire** :  
- **Une notion encore floue** :  
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :  
- **Part du travail assistée par l'IA** (estimation en %) :  
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
| :---- | :---- | :---- | :---- | :---- |
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☒ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☒ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☒ |
| Tests responsive | ☐ | ☐ | ☒ | ☐ |

---

## 8\. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur  
- [ ] Numéro ETU renseigné en tête de journal  
- [ ] Journal placé dans `journal/seance-01/` du dépôt public  
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`  
- [ ] Sources placées dans `seance-01/`, commits poussés  
- [ ] Tag `seance-01` créé et poussé