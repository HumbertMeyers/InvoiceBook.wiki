# Welcome to the InvoiceBook wiki!

Projet de Développement Web - EPHEC

## Description du projet.

Ce projet réponds aux besoin d'un client. Je développe ce projet seul.
Je devrai tout au long de ce projet développer le backend ainsi que le frontend de l'application web.
Une API sera mise en place pour que les deux partie de l'application puissent communiquer entre-elles.

Lien vers InvoiceBook : [invoicebook.meyers.eu](invoicebook.meyers.eu)

## Technologies utilisees

- Pour le backend, j'utilise django / rest API. Ceci permet de gerer facilement les permissions d'acces au serveur. La base de donnees est en mariadb.
- Pour le frontend, j'utilise react / bootstrap. 

### Architecture de la base de donnes
 - La table utilisateurs associe a un identifiant d'utilisateur les informations personelles correspondantes. Le mot de passe y est egalement stocke sous forme hashee (bcrypt_sha256) pour prevenir d'eventuels leaks en cas de compomisation du serveur.
- Les tables fournisseurs et clients stockent les informations qui y sont respectivement relatives. Une distinction a ete faite entre les 2 categories car les fournisseurs sont des personnes morales, alors que les clients sont des personnes physiques. Les champs stockes different donc (en particulier, les clients sont identifies par leurs noms et prenoms alors que les entreprises par leur designation sociale. )
- La table facture sert de jointure entre les table presentees ci-dessus; une facture constitue en un record associant un identifiant d'utilisateur avec un identifiant de client ou de fournisseur.  
