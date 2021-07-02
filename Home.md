# Audit performance Todolistme.net
## projet 8 - Développeur d'Application Front End - OpenClassroom

### Objectifs de cet audit: 
> analyser la performance d'un site concurrent pour identifier ce qui marche bien et ce qui ne marche pas, au cas où vous décidez de "scaler" votre propre application. 

### Outils utilisés: 
* **Lighthouse**
* Chrome Developer Tools

### Résultats audit Lighthouse (métriques) 
// img metric-lighthouse-results

### Interprétation des resultats:
**Les points forts de Todolist.me **:
- Time to Interactive: 
//img metric-time-to-interactive

 L'utilisateur peut commencer à interagir avec l'interface rapidement après son chargement 

- Total Blocking Time:
// img metric-total-blocking-time

  Aucun délai entre une action de l'utilisateur et son résultat dans l'interface. Utilisation des fonctionnalités du site sont fluides.

- Cumulative Layout Shift : 
// metric-cls

Peu de mouvement dû au redimensionnement automatique de ressources (images, svg ..) fait par le navigateur lors du 'render' de l'interface. 
Les contenus à afficher sont correctement configurer pour que l'affichage se fasse efficacement.

Malgré cela, il y a quelques points négatifs selon le rapport Lighthouse:

**Les points faibles**: 
- First Contentful Paint: Délai entre la réponse du serveur et de l'affichage du premier élément dans l'interface est moyen 

- Speed Index: 

- Largest Contentful Paint: 

#### Résumé des points faibles: 
* Temps de chargement initial long
* Render des éléments prennent du temps 


### Solutions pour: 

**- Améliorer le temps de chargement initial**: 
* Augmenter capacités matériels du serveur (mémoire vive, cpu...)
* Utiliser le protocole http/2 plutôt que http/1…
* Héberger le site dans un CDN 
* Minifier les scripts et stylesheet nécessaires au bon fonctionnement du site (jquery.css)

**- Accélérer le render de l'interface**: 
* Mise en place d'un cache pour les assets statiques
* Spécifier explicitement un width & height sur les <img />
* Prioriser les ressources à télécharger: 
* Limiter le nombre de requêtes (ajout d'un budget.json pour indiquer un quota de quantité et de taille de ressources)

### Points importants pour un scaling de notre application: 

### Conclusion

