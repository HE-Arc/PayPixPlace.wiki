###### tags: `devweb` 

Django 2019 - Cahier des charges
===

Nom du Projet : PayPixPlace

# Description général

Application de dessin dans un canvas discrétisé géant. L'utilisateur peut modifier la couleur d'un pixel. les pixels peuvent être protégé contre paiement. De nouvelles couleurs peuvent aussi être achetées.

# Cahier des charges

Le menu principal est affiché à l'utilisateur lorsqu'il arrive sur notre application. Il peut se connecter ou s'inscrire.

Sur le menu principal plusieurs canvas seront affichés et disponible à l'utilisateur. Ces canvas sont des canvas public et disponibles pour tous les autres utilisateurs (connectés = édition, non connectés = visualisation). Ces même canvas sont créés par les développeurs.

Les utilisateurs peuvent changer la couleur d'un nombre fixe de pixel par heures, minutes ou secondes qui sera définit à l'avance.

Les utilisateurs ont la possibilités de figer certaines cases des canvas publiques. Il faut payer pour cela, plus la somme est élevé plus le temps est élevé. Les utilisateurs peuvent payer par paypal ou par carte de crédit.

Si le temps nous le permet les utilisateurs connectés auront la possibilités de créer des canvas privés ou publiques contre paiement et les partager avec d'autres utilisateurs.

Le créateur du canvas a la possibilité d'ajouter des contraintes obligatoires (couleurs limitées, taille du canvas...) et non obligatoires (thème du canvas...).

Les canvas privés sont uniquement accessibles par les utilisateurs qui ont reçu l'invitation.

Les canvas publique se retrouvent dans une section du site accessible par n'importe qui. Ils seront triés par interaction / popularités. Plus les utilisateurs changent les pixels et plus les pixels sont figés (en payant), plus ils sont mit en avant.