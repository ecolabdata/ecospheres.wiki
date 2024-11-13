# Introduction

Ce document détaille pas-à-pas les démarches requises pour mettre en place le moissonnage d'un catalogue Géo-IDE par data.gouv.fr.

Pour plus d'informations, vous pouvez consulter les [guides data.gouv.fr](https://guides.data.gouv.fr/guide-data.gouv.fr).

Si vous avez une question ou un problème, n'hésitez pas à [contacter l'équipe Écosphères](mailto:ecospheres@developpement-durable.gouv.fr).

> [!IMPORTANT]
> Il existe deux plateformes data.gouv.fr : la production **www**.data.gouv.fr et l'environnement de test **demo**.data.gouv.fr.


# Prise en main de votre organisation

> [!NOTE]
> En plus de **www**.data.gouv.fr, nous vous conseillons de prendre également en main votre organisation sur **demo**.data.gouv.fr.
> 
> Dans l'immédiat, cela vous permettra de consulter la configuration du moissonneur que nous avons mis en place pour vous sur cette plateforme.
> Cela vous permettra également si besoin d'expérimenter sans risque sur cette plateforme avant d'effectuer des modifications sur la plateforme de production.
>
> **demo**.data.gouv.fr est occasionnellement réinitialisé depuis **www**.data.gouv.fr.
> Lorsque cela arrive, votre compte **www** est propagé sur **demo**.
> Pour cette raison nous vous conseillons d'utiliser les mêmes identifiants sur les deux plateformes.

En fonction de l'existence de votre compte et de celui de votre organisation, vous pouvez avoir à effectuer les démarches suivantes : 

## Si vous n'avez pas de compte utilisateur individuel

Un compte individuel est nécessaire pour être rattaché à une organisation existante ou en créer une nouvelle.

Créez votre compte via le bouton "S'enregistrer" sur la page d'accueil.

<table><tr><td>
<img src="https://github.com/user-attachments/assets/568e2fd0-0657-477b-b1c3-5b95d957260d" width="600"/>
</td></tr></table>

## Si votre organisation n'existe pas

> [!WARNING]
> Assurez-vous d'avoir bien vérifié que votre organisation n'existe pas déjà, en utilisant la recherche data.gouv.fr : 
> <table><tr><td>
> <img src="https://github.com/user-attachments/assets/69d9a58b-4704-4e47-b122-dc4b4992e376" width="400"/>
> </td></tr></table>
>
> La recherche data.gouv.fr pouvant être capricieuse, il peut être nécessaire de rechercher de plusieurs façons. \
> Par exemple : "DDT 55", "DDT Meuse", "Direction départementale Meuse", etc.

Créez le compte de votre organisation en cliquant sur le bouton "Administration" depuis la page d'accueil, puis via le bouton "+" pour ajouter "Une organisation".

<table><tr><td>
<img src="https://github.com/user-attachments/assets/8bc6fb44-010a-45b3-9e6f-8dd3248831f4" width="600"/>
</td></tr></table>

<table><tr><td>
<img src="https://github.com/user-attachments/assets/73af2364-6d5a-4812-b48f-c5c4cc99075b" width="600"/>
</td></tr></table>

Une fois votre nouvelle organisation créée, vous serez directement administrateur.


## Si votre organisation existe déjà

Demandez votre rattachement depuis la page de l'organisation que vous souhaitez rejoindre, en allant sur l'onglet "Informations", puis en cliquant "Demander à rejoindre l'organisation en tant que producteur".

<table><tr><td>
<img src="https://github.com/user-attachments/assets/790209c7-6503-4118-9ca0-1a1dba2fc3b6" width="600"/>
</td></tr></table>

> [!IMPORTANT]
> La demande de rattachement requiert une validation par l'administrateur de l'organisation, ou à défaut par l'équipe data.gouv.

Si l'organisation que vous souhaitez rejoindre n'a pas d'administrateur actif, veuillez [nous contacter](mailto:ecospheres@developpement-durable.gouv.fr) pour que nous puissions prendre en charge la validation.

Une fois que vous avez rejoint l'organisation, vous pouvez demander à devenir administrateur, soit auprès de l'un des administrateurs de l'organisation, soit en le précisant dans votre mail de demande de validation.

> [!WARNING]
> Sans message de votre part, la validation risque de ne pas aboutir.


# Configuration du moissonneur

> [!NOTE]
> Hormis pour le nom du moissonneur, vous pouvez vous baser sur la configuration de votre moissonneur sur **demo**.data.gouv.fr pour configurer celui sur **www**.data.gouv.fr.

Accédez à la page d'administration de votre organisation, puis créez un nouveau moissonneur via le bouton "+".

<table><tr><td>
<img src="https://github.com/user-attachments/assets/679eb59a-21d6-4f47-b176-3f381a3bbb85" width="600"/>
</td></tr></table>

<table><tr><td>
<figure><img src="https://github.com/user-attachments/assets/baf15745-d5f1-4ec4-b507-84a9e1bfbe36" width="600"/></figure>
</td></tr></table>

Les informations à saisir sont les suivantes : 

* _Nom_ : Nom du moissonneur, de préférence au format "Géo-IDE \<acronyme organisation>".
  * Par exemple : `Géo-IDE DDT 95`.
* _Description_ : Description optionnelle de votre moissonneur, au format libre.
* _URL_ : URL de votre point de moissonnage.
  * Par exemple : `https://ogc.geo-ide.developpement-durable.gouv.fr/csw/csw-ddt95`.
  * Vous pouvez retrouver votre URL dans la liste suivante : [https://grist.numerique.gouv.fr/o/ecospheres/j82pNr1yf51g/Endpoints/p/4](https://grist.numerique.gouv.fr/o/ecospheres/j82pNr1yf51g/Endpoints/p/4)
* _Implémentation_ : `csw-iso-19139`.
* _Variables de configuration supplémentaires_ : 
  * Cliquer sur "Ajouter une variable de configuration supplémentaire".
  * Sélectionner "Préfixe d'URL distante".
  * Renseigner le préfixe d'URL du catalogue Géo-IDE : `http://catalogue.geo-ide.developpement-durable.gouv.fr/catalogue/srv/fre/catalog.search#/metadata/`.
* _Actif_ : `Activé` (cocher la case). Votre moissonneur sera déclenché quotidiennement pour synchroniser votre catalogue.
* _Archivage automatique_ : `Activé` (cocher la case). Si une fiche est supprimée de votre catalogue, elle sera automatiquement archivée sur **www**.data.gouv.fr après une période de grâce de 7 jours (0 jours sur **demo**.data.gouv.fr).

<table><tr><td>
<img src="https://github.com/user-attachments/assets/63e8e026-efe6-4dc7-b5db-c2e97747444d" width="600"/>
</td></tr></table>