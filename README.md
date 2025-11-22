# Mini-Projet : Application de Gestion d'une Bibliothèque

## Description
Ce projet implémente une application simple pour gérer une bibliothèque avec MongoDB. Les utilisateurs peuvent ajouter, consulter, mettre à jour et supprimer des livres via une API REST construite avec Node.js et Express.js.

### Objectifs
- Créer une base de données MongoDB avec une collection `livres`.
- Implémenter les opérations CRUD.
- Pratiquer l'insertion, la recherche, la mise à jour et la suppression.

## Prérequis
- Node.js installé.
- MongoDB installé localement ou via Atlas.
- Outils pour tester l'API : Postman ou cURL.

## Installation
1. Clone le repo : `git clone https://github.com/tonusername/gestion-bibliotheque.git`
2. Installe les dépendances : `npm install`
3. Lance le serveur : `npm start`

Le serveur tourne sur `http://localhost:3000`.

## Structure des Livres
Chaque livre a les champs :
- `titre` : String (requis)
- `auteur` : String (requis)
- `date_publication` : Date (requis)
- `genre` : String (requis)
- `disponible` : Boolean (défaut : true)

## Routes API
- **POST /livres** : Ajoute un livre (ex: body JSON avec les champs).
- **GET /livres** : Liste tous les livres.
- **PUT /livres/:id** : Met à jour un livre par ID.
- **DELETE /livres/:id** : Supprime un livre par ID.

## Exemples MongoDB Shell
Voici des commandes testées :
- Insertion : `db.livres.insertOne({ titre: "Le Petit Prince", auteur: "Antoine de Saint-Exupéry", date_publication: new Date("1943-04-06"), genre: "Fiction", disponible: true });`
- Recherche : `db.livres.find({ disponible: true });`
- Mise à jour : `db.livres.updateOne({ titre: "Le Petit Prince" }, { $set: { disponible: false } });`
- Suppression : `db.livres.deleteOne({ titre: "Le Petit Prince" });`

## Tests
Utilise Postman :
- POST exemple : Body JSON `{ "titre": "1984", "auteur": "George Orwell", "date_publication": "1949-06-08T00:00:00.000Z", "genre": "Dystopie", "disponible": true }`
- Ajoute des screenshots ici (upload-les dans le repo).

## Améliorations Possibles
- Ajouter une route GET /livres/:id.
- Validation des inputs avec Joi.
- Authentification JWT.

## Auteurs
- Ton Nom
- Basé sur le document PDF fourni.