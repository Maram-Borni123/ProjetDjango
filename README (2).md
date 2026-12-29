# django-school-project

Application Django de gestion de rendez-vous médicaux, réalisée dans un cadre scolaire. Elle gère des médecins, des patients, des spécialités et des rendez-vous.

## Fonctionnalités

* Modèle utilisateur personnalisé (`AbstractUser`), décliné en `Doctor` et `Patient`
* Liste, détail, création, modification et suppression des spécialités
* Liste des patients (connexion requise)
* Consultation, modification et suppression des rendez-vous d’un patient
* Administration Django : filtres, recherche par nom d’utilisateur du médecin, actions « Confirmer » et « Annuler » sur les rendez-vous
* Connexion et déconnexion

La création d’un rendez-vous se fait depuis l’administration.

## Technologies

* Python 3.14 ou plus
* Django 5.2
* SQLite (`Maram.sqlite3`)
* [uv](https://docs.astral.sh/uv/) pour les dépendances

## Installation

Depuis la racine du dépôt :

```bash
cd Project
uv sync
uv run python manage.py migrate
uv run python manage.py createsuperuser
uv run python manage.py runserver
```

Sans uv :

```bash
cd Project
python -m venv .venv
source .venv/bin/activate      # Windows : .venv\\Scripts\\activate
pip install "django==5.2.\*"
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

L’application est alors disponible sur http://127.0.0.1:8000/accounts/home/ et l’administration sur http://127.0.0.1:8000/admin/.

## Routes principales

|URL|Description|
|-|-|
|`/accounts/home/`|Page d’accueil|
|`/accounts/login/`|Connexion|
|`/accounts/logout/`|Déconnexion (requête POST)|
|`/accounts/specialties/`|Liste des spécialités|
|`/accounts/specialties/<id>/`|Détail d’une spécialité|
|`/accounts/specialties/create/`|Création d’une spécialité|
|`/accounts/specialities/<id>/update/`|Modification d’une spécialité|
|`/accounts/specialities/<id>/delete/`|Suppression d’une spécialité|
|`/accounts/patients/`|Liste des patients|
|`/accounts/patients/<id\_patient>/rendezvous`|Rendez-vous d’un patient|
|`/accounts/patients/<id\_rdv>/rendezvous/update`|Modification d’un rendez-vous|
|`/accounts/patients/<id\_rdv>/rendezvous/delete`|Suppression d’un rendez-vous|

## Modèles et règles de validation

|Modèle|Règles|
|-|-|
|`Speciality`|Nom de 100 caractères maximum|
|`Doctor`|Matricule unique (6 caractères maximum), téléphone à 8 chiffres, spécialités multiples|
|`Patient`|CIN unique à 8 chiffres, téléphone à 8 chiffres, date de naissance dans le passé|
|`Appointment`|Date future, un seul rendez-vous par médecin à un même instant, durée de 30 min par défaut, statut « En attente », « Confirmé » ou « Annulé »|

## Structure

```
Project/
├── AccountApp/       # utilisateurs, médecins, patients, spécialités, vues et URLs
├── AppointmentApp/   # rendez-vous, formulaire et administration
├── Project/          # configuration (settings, urls, wsgi, asgi)
├── Templates/        # gabarits HTML
├── manage.py
└── pyproject.toml
```

## Limites connues

* Seule la liste des patients exige une connexion. Les spécialités et les rendez-vous peuvent être consultés ou modifiés sans authentification.
* Le formulaire de rendez-vous ne propose qu’une date : l’heure est remise à minuit lors d’une modification.
* La contrainte d’unicité ne détecte pas les rendez-vous qui se chevauchent.
* Aucun test automatisé n’est encore écrit.
* La configuration est prévue pour le développement (`DEBUG = True`, clé secrète dans le code).

