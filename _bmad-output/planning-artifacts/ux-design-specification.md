---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
inputDocuments: [index.html, README.md]
workflow: bmad-create-ux-design (BMAD 6.2.2)
mode: rédigé d'une traite, sans validation intermédiaire à chaque étape
---

# Spécification UX : Canaillou Pro comparé

**Date :** 25 décembre 2026

## 1. Compréhension du projet

- **But :** aider à choisir entre deux pâtées presque identiques, sans argument publicitaire.
- **Public supposé :** une personne qui nourrit un chat stérilisé, souvent sur téléphone. Aucun test utilisateur n'a été mené.
- **Difficulté :** montrer que l'écart est petit et incertain sans rendre la page inutile.
- **Demande :** un design futuriste.

## 2. Expérience centrale

- **Action clé :** choisir un nutriment et voir aussitôt les deux produits face à face.
- **Modèle mental :** « stérilisé » serait plus léger. La première interaction contredit cette idée.
- **Réussite :** la conclusion est lisible sans toucher à rien ; l'interaction apporte la preuve.
- **Mécanique :** bouton, fibres éclairées, valeurs mises à jour de part et d'autre.

## 3. Réponse émotionnelle

Curiosité, puis confiance. À éviter : l'alarme, le jargon et la fausse précision.

## 4. Inspiration

Instruments d'optique, imagerie de l'iris, tableaux de bord de véhicules. À éviter : néons sur noir, faux terminaux, chiffres décoratifs, effets de verre.

## 5. Système de design

HTML, CSS et SVG sans bibliothèque. Motif unique : la **fibre**, un trait fin répété dans l'iris, les barres et les jauges.

## 6. Fondations visuelles

| Rôle | Valeur |
|---|---|
| Fond | pétrole `#062a30`, zones `#0b363d` |
| Texte | `#eefaf6`, secondaire `#a9c9c6` |
| Pro Stérilisé | corail `#ee6352` |
| Pro Adulte | bleu `#3f97e6` |
| Commandes | citron `#e9ff70` |

Titres en Unbounded, texte en Instrument Sans. Une seule ambiance sombre pour les deux thèmes. Le citron signale ce qui se manipule, jamais une donnée.

## 7. Directions étudiées

| Direction | Force | Faiblesse |
|---|---|---|
| Console de vaisseau | futuriste au premier regard | cliché, chiffres noyés |
| Hologramme 3D | spectaculaire | lent, longueurs difficiles à comparer |
| **Iris félin** | lié au sujet, porte les données | forme à expliquer en une phrase |

**Choix : iris félin.** Moitié gauche Stérilisé, moitié droite Adulte, 100 fibres par moitié, 1 % de l'énergie chacune.

## 8. Parcours

1. **Lecture rapide :** titre, œil, recommandation.
2. **Vérification :** critères, détail du calcul au toucher.
3. **Mon chat :** poids, besoin, sachets et coût.
4. **Mes priorités :** pondération, scores, marge d'incertitude.

## 9. Composants

- **Œil :** trois boutons ; valeurs écrites à côté de l'iris.
- **Barre à fibres :** longueur proportionnelle depuis zéro, valeur toujours écrite.
- **Marge d'incertitude :** intervalle autour de zéro, point pour l'écart calculé.
- **Donnée absente :** écrite en toutes lettres, jamais remplacée par une estimation.

## 10. Règles de cohérence

- La couleur suit le produit, jamais le rang.
- Une couleur est toujours accompagnée d'un nom.
- Toute modification met à jour le résultat immédiatement.
- Pas de double axe, pas de jauge sans échelle.

## 11. Responsive et accessibilité

- Une colonne sous 760 px, aucun défilement horizontal à 360 px.
- Cibles tactiles de 44 px, focus visible, clavier complet.
- Animations coupées si le système le demande.
- Contraste visé : WCAG AA. Tableau de données complet en fin de page.

## 12. Critères d'acceptation

- [x] Les chiffres sont identiques à la version précédente.
- [x] Chaque moitié d'iris compte 100 fibres.
- [x] Aucune erreur de script, aucun débordement à 360 px.
- [x] Palette validée pour le daltonisme sur le fond choisi.

## 13. Révision après audit (25 décembre 2026)

**Retour :** page trop verbeuse, visualisation pas assez futuriste.

**Nouvelle direction :** une scène unique où des particules se réorganisent selon la question. Elle remplace l'œil fixe, les barres à fibres et les longs paragraphes des sections 7 à 9.

| Vue | Ce que vaut une particule |
|---|---|
| Gras | 1 % de l'énergie |
| Protéines | 1 g pour 1 000 kcal |
| Calcium | rien : donnée non publiée |
| Coût | 5 centimes pour 1 000 kcal |
| Mon chat | 2 g de pâtée par jour |
| Verdict | 1 comparaison simulée |

**Corrections de l'audit :** détail affiché au point touché, tolérance du gras incluse, protéines nommées sans promesse d'absorption, cibles de 44 px, contours et traits plus contrastés, contenu principal balisé, textes longs repliés.

**Règles ajoutées :** une phrase d'explication par vue ; les données simulées sont toujours annoncées comme telles.

## 14. Révision « instrument » (25 décembre 2026)

**Retour :** fond vert refusé, rendu pas assez net, texte encore trop long. La technicité doit rester, portée par les graphes.

- **Fond noir pur**, tracés d'un pixel, particules carrées, police Geist. Remplace la palette et les polices de la section 6.
- **Un titre et une légende par vue.** Unités, axes et seuils sont dans le graphe.
- **Six graphes :** énergie, plan protéines × gras, lipides et régimes testés, plan Ca × P, coût selon le poids, verdict simulé.
- **Particule persistante :** 1 carré = 1 lot simulé, suivi d'un graphe à l'autre.
- **Correction :** les compositions simulées au-delà de 100 % sont écartées.

## 15. Approfondissement Ca/P (25 décembre 2026)

Trois lectures d'un même sujet, sans valeur inventée pour les deux produits :

- **Marché :** 30 pâtées analysées en laboratoire et 5 pâtées proches (taux affichés).
- **Seuils rénaux :** essais chez des chats sains, selon le phosphore ajouté et le ratio.
- **Étiquette :** simulateur qui dessine la tolérance légale autour d'un taux affiché.

**Ajout :** lecture « Estimation », ouverte par défaut. Trois sources croisées, 200 lots par produit, toujours nommés « estimés ». Elle ne départage pas les produits et reste hors verdict.
