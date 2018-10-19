* https://medium.com/eightshapes-llc/component-examples-9c4b3bb3b308 de bonnes idées 
* https://medium.com/eightshapes-llc/system-features-step-by-step-e69c90982630 sur le processus de production, idées pour normaliser la prod 
* https://medium.com/owl-studios/laying-the-foundations-7e503ef2120f > Des exemples de styleguide 
* http://bradfrost.com/blog/post/creating-themeable-design-systems/ > Brad Frost donne des éléments sur un concept de design système avec des thèmes 

---

### Exemples 
* [Amazon](https://www.behance.net/gallery/69343615/Amazon-Web-Services-Design-System)

### https://www.designbetter.co/design-systems-handbook
#### Chap 1 - Introduction
* Importance de la notion de standard dans le systeme comme moyen de réduire les coûts de cognition et permettre un repérage, donc une utilisation, plus faciles (exemple : les conventions de nom)
* Les composants sont des portions de codes réutilisables 
* Avantages : limiter la dette de design et technique, accroitre la constance du design, prototypage plus rapide, itérations plus rapides, augmenter l'usabilité
#### 2 - Designing your design system
* Faire un inventaire visuel des composants existants 
* Faire la liste de tout afin de voir ce qui peut ou doit être fusionné 
* https://github.com/getflourish/Sketch-Style-Inventory
##### Ce qui compose le langage visuel : 
* Couleur 
   * A utiliser pour les feedbacks, les informations à communiquer, valoriser les hiérarchies 
   * Un design system utilise en général 1 à 3 couleur en primaire, si rien ne convient alors on peut en prévoir une de plus pour les interactions 
* typo
   - Dans la plupart des system on travail avec une typo pour les titres et une pour les textes, très éventuellement une en plus pour des mises en valeur 
   - IL est utile ou intéressant de penser à la façon dont on peut traiter les tailles de typo selon les écrans, particulièrement prévoir du plus grand sur les plus grands 
   - Le W3C recommande que l'interlignage entre les paragraphes soit 1,5 plus grand que pour les lignes 
* Espacement
* Icono
* Aniamtion
* Son
##### Créer une collection d'éléments d'interface
Grosso modo, on est toujours sur une organisation à quatre niveaux : 
* Elements (la base)
* Composants (assemblages d'éléments)
* Régions (blocs complexes)
* Layout (structures de pages)
Après avoir compléter l'inventaire vient le temps où on fusionne et on cherche à redonner de la cohérence aux éléments. 
#### Chap 3 Building your design system
Avoir un reposotory indépendant de la base exploitée 

Différents types de patterns : 
* modulaire : se contient lui même sans dépendances 
* composable : peut être combiné pour créer d'autres patterns
* générique : utilisé dans beaucoup de cas différents 
* flexible : le composant peut être adapté en fonction des situations
#### Chap 4 Putting your design system into practice
* Tester sur des projets internes
* Montrer la valeur du projet dans un environnement en bac à sable 
* “If it’s not documented, it doesn’t exist.”
