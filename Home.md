# Welcome to the InvoiceBook wiki!

Projet de Développement Web - EPHEC

## Description du projet.

Ce projet réponds aux besoin d'un client. Je développe ce projet seul.
Je devrai tout au long de ce projet développer le backend ainsi que le frontend de l'application web.
Une API sera mise en place pour que les deux partie de l'application puissent communiquer entre-elles.

Lien vers InvoiceBook : [invoicebook.meyers.eu](invoicebook.meyers.eu)

## Objectifs

La crise du covid implique une  dematerialisation de notre societe ; la solution classique, d'utiliser des factures papiers, est desormais fort contraignante, en particulier pour les independants qui desirent maintenir une compabilite privee separee de leur professionnelle.

Au cours de mes interview client, j'ai determine que leur besoin etait : 
- Un systeme de comptabilite simple a prendre en main
- De pouvoir enregistrer des depenses et entrees, avec leur piece justificative
- Un systeme garantissant la confidentialite des donnes stockees.

C'est en particulier sur ce dernier point que se situe mon avantage concurentiel : au vu d'une relation de confiance avec mes clients, ceux ci acceptent de mon confier des donnes sensibles, avec une garantie de non vente de ces donnees.


## Technologies utilisees

- Pour le backend, j'utilise django / rest API. Ceci permet de gerer facilement les permissions d'acces au serveur.  Cependant,  ce framework, legerement opaque dans son execution est difficile a prendre en main.

- Pour le frontend, j'utilise react / bootstrap. Ces frameworks allient une grande flexibilite a un developpement rapide. Le code produit est modulaire et, grace au virtual document object model, est optimise agressivement. Venant d'un background jQuery, j'ai ete impressionne par le changement d'echelle que propose le framework : au lieus de modifier legerement le dom, il est literalement genere dans sont entierete .

### Architecture de la base de donnes

  La base de donnees est en mariadb.

 - La table utilisateurs associe a un identifiant d'utilisateur les informations personelles correspondantes. Le mot de passe y est egalement stocke sous forme hashee (bcrypt_sha256) pour prevenir d'eventuels leaks en cas de compromisation du serveur.
- Les tables fournisseurs et clients stockent les informations qui y sont respectivement relatives. Une distinction a ete faite entre les 2 categories car les fournisseurs sont des personnes morales, alors que les clients sont des personnes physiques. Les champs stockes different donc (en particulier, les clients sont identifies par leurs noms et prenoms alors que les entreprises par leur designation sociale. )
- La table facture sert de jointure entre les table presentees ci-dessus; une facture constitue en un record associant un identifiant d'utilisateur avec un identifiant de client ou de fournisseur.  

### Api


- 