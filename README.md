# Duels de l'année

Suivi des duels mensuels entre deux joueurs, synchronisé en direct entre deux téléphones (iPhone et Android). Aucun compte n'est nécessaire pour jouer : un lien d'invitation suffit.

Le site est hébergé par GitHub Pages. Les résultats sont dans une base Firebase gratuite, **jamais dans ce dépôt**.

## Mise en place (une seule fois, par une seule personne)

### 1. Mettre le site en ligne

Dans ce dépôt : **Settings → Pages**, source **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**. L'adresse du site apparaît après une ou deux minutes. Avec un compte GitHub gratuit, le dépôt doit être public.

### 2. Créer la base de données

1. Ouvrez [console.firebase.google.com](https://console.firebase.google.com) avec un compte Google et créez un projet (Google Analytics est inutile, la formule gratuite suffit).
2. Dans le menu, ouvrez **Realtime Database** (pas « Firestore »), puis **Créer une base de données**. Choisissez la Belgique, puis le **mode verrouillé**.
3. Onglet **Règles** : remplacez tout par le texte ci-dessous, puis **Publier**.

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "rooms": {
      "$code": {
        ".read": "$code.length >= 24",
        ".write": "$code.length >= 24"
      }
    }
  }
}
```

4. Onglet **Données** : copiez l'adresse de la base, du type `https://….europe-west1.firebasedatabase.app`.

### 3. Connecter les téléphones

1. Ouvrez le site, collez l'adresse de la base, touchez **Créer l'espace**.
2. Importez une sauvegarde, ou créez la liste des jeux.
3. **Réglages → Envoyer le lien d'invitation** : l'autre joueur ouvre le lien, c'est tout.
4. Sur chaque téléphone, une fois connecté, ajoutez la page à l'écran d'accueil (iPhone : Safari, Partager, « Sur l'écran d'accueil » ; Android : Chrome, menu ⋮, « Ajouter à l'écran d'accueil »).

## Bon à savoir

- Le lien d'invitation contient un code secret. Toute personne qui l'a peut voir et modifier les résultats : ne le publiez pas, et ne le mettez pas dans ce dépôt.
- Gardez une copie de ce lien. Sans lui, un nouveau téléphone ne peut pas retrouver les résultats.
- Sans réseau, les derniers résultats restent visibles, mais il faut être connecté pour enregistrer.
- **Réglages → Copier la sauvegarde** exporte toutes les données.
