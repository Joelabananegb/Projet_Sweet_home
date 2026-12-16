### Projet_Sweet_home
## Quelques règles pour mieux maintenir le dépôt Git

Afin de faciliter le travail en équipe, de mieux organiser le code et d'éviter les erreurs, voici quelques bonnes pratiques à respecter lors de l'utilisation du dépôt Git.

# 1. Utiliser une connexion SSH

Je vous conseille d'utiliser le lien SSH suivant pour cloner le dépôt :

bash
git@github.com:Joelabananegb/Projet_Sweet_home.git


Pensez à configurer votre clé SSH au préalable. Cela vous évitera de devoir saisir vos identifiants à chaque fois que vous effectuez un push.

2. Créer des branches pour vos tâches

Je vous recommande de créer des branches pour travailler sur vos différentes tâches.

L'objectif est de pouvoir développer et tester vos modifications sans impacter la branche principale (main), qui doit toujours contenir une version fonctionnelle du projet.

Cela permet notamment :

D'éviter que du code non terminé ou non testé affecte le projet.
De limiter les commits de dernière minute qui risquent de casser certaines fonctionnalités.
De faciliter la relecture et l'intégration du code.

Attention toutefois à ne pas créer un trop grand nombre de branches inutilement. Une branche par rôle ou fonctionnalité devrait largement suffire.

3. Rédiger des messages de commit explicites

À chaque commit, pensez à ajouter un petit message explicatif décrivant les modifications effectuées.

Précisez, par exemple, ce que vous avez :

Ajouté ;
Supprimé ;
Modifié ;
Corrigé.

L'objectif est de permettre à la personne qui travaille après vous de comprendre rapidement ce qui a été fait précédemment et de suivre facilement l'évolution du projet.

Un historique Git clair et bien documenté facilite énormément le travail en équipe !
