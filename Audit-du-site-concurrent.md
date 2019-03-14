# Design
## Affichage sur PC
[[Images/Tasks.png]]

## Affichage sur mobile
[[Images/mobile.png]]


# Fonctionnalités
[[Images/pub.PNG]]
# Performances
[test google](https://developers.google.com/speed/pagespeed/insights/?hl=fr&url=http%3A%2F%2Ftodolistme.net%2F)
[[Images/test01.PNG]]

Pour:

Contre:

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

## Sécurité : 

* Pas d'utilisation de HTTPS (HTTP/2 voir même HTTP1.1)
* Version des librairies Jquery et Jquery-ui potentiellement dangereuses car obsolètes.
* Erreurs de chargements de contenu (twitter, pagead, api google)

## SEO : 

* Pas de balise META sur le viewport.
* Font-size trop petit pour utilisation sur mobile.








