# Courses

Liste de courses rangée par rayons, en appli installable (PWA) : ajout vocal, mode magasin, partage, fonctionne hors ligne.

## Liste partagée (Firebase, gratuit)

1. https://console.firebase.google.com > Créer un projet (Analytics inutile).
2. Build > Authentication > Commencer > Sign-in method > **Anonyme** > Activer.
3. Build > Firestore Database > Créer une base > emplacement `eur3` (ou `europe-west9` Paris) > mode production.
4. Firestore > onglet Règles : coller le contenu de `firestore.rules` > Publier.
5. Paramètres du projet > Vos applications > Web `</>` > enregistrer l'appli (sans Hosting) > copier l'objet `firebaseConfig` dans `config.js`.

Sans `config.js` rempli, l'appli fonctionne seule sur le téléphone.
