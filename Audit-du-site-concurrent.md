# Design
## Affichage sur PC
[[Images/Tasks.png]]

## Affichage sur mobile
[Affiche sur mobile](https://raw.githubusercontent.com/wiki/oleronrob/todo-list-app/Images/mobile.png

## Affichage avec publicité
[Affiche sur mobile](https://raw.githubusercontent.com/wiki/oleronrob/todo-list-app/Images/pub.PNG)

# Fonctionnalités

* Création de todos
* Création de listes de todos
* Création de catégories de listes
* Programmer un todo à demain
* Programmer un todo à une date future
* Marquer un todo comme réalisé
* Effacer un todo
* Une aide en ligne
* Trier les todos
* Imprimer une liste
* Liens pub pour Facebook et Tweeter

# Test d'audit
* [Test Google](https://raw.githubusercontent.com/wiki/oleronrob/todo-list-app/Images/testgoogle.png)
* [Test Dareboost](https://raw.githubusercontent.com/wiki/oleronrob/todo-list-app/Images/test01.PNG)
* [Rapport Dareboost](https://raw.githubusercontent.com/wiki/oleronrob/todo-list-app/pdf/Dareboost_report.pdf)

# Performance

## Métrique : 
Le premier contenu est affiché en 2s et le contenu interactif en plus de 7s ce qui est trop lent.

## Optimisation: 

L'optimisation des images par la minification ou par l'utilisation de sprites css permettrait un gain de plus 1s de chargement.

## Diagnostics : 

* Le chargement des différents scripts et leur évaluation prennent plus de 4s.
* L'image de fond pourrait être supprimée au profit d'une couleur simple (gain de 129 KB).
* L'utilisation de bibliothèques obsolètes et pas forcément nécessaires est à revoir.
* Les scripts js de l'application servant au fonctionnement de l'application représentent 1/4 des scripts chargés, le reste concerne la publicité ou des outils stats.
* Certains éléments ne sont affichés dans tous les navigateurs.
* Le nombre de requêtes HTTP est trop important
* Les images ne sont pas mises en cache.
* Le footer n'est pas commun à toutes les pages.
* Certaines fonctionnalités ne fonctionnent pas (annuler la dernière action, utiliser la synchronisation externe...)
* Le nombre de requêtes vers des domaines externes est important :[Liste des domaines requêtés](https://raw.githubusercontent.com/wiki/oleronrob/todo-list-app/Images/domaines.PNG)


## Sécurité : 

* Pas d'utilisation de HTTPS (HTTP/2 voir même HTTP1.1)
* Version des librairies Jquery et Jquery-ui potentiellement dangereuses car obsolètes.
* Erreurs de chargements de contenu (twitter, pagead, api google)

## SEO : 

* Pas de balise META sur le viewport.
* Font-size trop petit pour utilisation sur mobile.

## Accessibilité : 
Les images n'ont pas d'attribut ALT.
Les formulaires n'ont pas de label.
Le constrate des couleurs n'est pas suffisant.
Un ID est utilisé plusieurs fois.


# Possibilités d'améliorations : 

* Minifier les images.
* Utiliser un framework de rendu ou mettre les pages d'information et d'aide en modal afin de ne pas recharger constamment les pages.
* Passer en HTTPS pour la sécurité.
* Réaliser un serveur de stockage externe qui fonctionne.
* Utiliser un fichier CSS adapté(couleur, mobile).
* Utiliser une police de caractère plus lisible.








