# Détails pour le rendu final

## 1. État actuel
Commençons par dire que notre projet respecte très largement les objectifs fixés au départ.  
Nous avons terminé l’intégralité des fonctionnalités minimums, visées et supplémentaires.  
Une explication du concept général du site a été rédigée dans le README.md du projet disponible [ici](https://github.com/HE-Arc/PayPixPlace)

## 2. Documents de conception
Au début du projet nous avons décidé de réaliser plusieurs documents afin de se donner une meilleure idée générale et commune du projet. Ces documents sont les suivants :
- [MLD et MCD](Base-de-données) --> voir migrations pour voir les modifications
- [Maquettes](Maquettes)
- [Routes](Routes) --> voir les fichiers routes du projet pour voir les modifications
- [Spécifications détaillées](Spécifications-détaillées)
- [Cahier des charges](Cahier-des-charges)

## 3. Améliorations possibles
La plus part des points ont été abordés lors de la présentation du projet.

### Déploiement Postgresql
Pour une version plus optimale, il faudrait mettre la base de données sur Postgresql. Car notre application génère beaucoup de transactions sur la base. Cela peut être fait de la manière suivante:  
En installant `pip install psycopg2`  
Et dans les settings:
```py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': os.getenv('GROUPNAME', 'paypixplace'),
        'USER': os.getenv('GROUPNAME', 'paypixplace'),
        'PASSWORD': os.getenv('PASSWORD', 'password'),
        'HOST': os.getenv('POSTGRES_HOST', 'localhost'),
        'PORT': os.getenv('POSTGRES_PORT', 5432),
    }
}
```  
Avec toutes les informations passant par des variables d’environnement.  

Nous ne l'avons pas fait dans la version actuellement déployée car nous avons des dessins très jolies et nous ne voulions pas les perdre.