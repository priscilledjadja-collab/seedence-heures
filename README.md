# Seedence · Suivi des heures d’enseignement

Application web responsive pour saisir les séances de mathématiques et consulter les heures par élève et par mois.

## Ouvrir l’application

Ouvrir `index.html` dans un navigateur récent. Les informations sont enregistrées automatiquement dans le stockage local de ce navigateur.

## Fonctions

- Ajout des élèves par nom.
- Navigation semaine par semaine et saisie d’une ou plusieurs séances par jour.
- Calcul automatique de la durée à partir des heures de début et de fin.
- Total du mois pour chaque élève et total général.
- Alerte à la fin des semaines de moins de 4 h pour chaque élève.
- Mise en page adaptée aux téléphones et aux ordinateurs, inspirée du logo Seedence.

## Accès depuis plusieurs appareils

La version actuelle fonctionne sans compte et garde les données dans le navigateur utilisé. Publier ces fichiers sur GitHub Pages donnera un lien, mais ne synchronisera pas les données entre appareils. Pour répondre au besoin multi-appareils, il faut ajouter une base de données en ligne et un accès sécurisé (par exemple Supabase), puis publier l’application sur GitHub Pages ou Vercel. La configuration du projet et de la base n’est pas incluse dans cette version.

Pour continuer jusqu’au lien synchronisé, il faudra le dépôt GitHub à utiliser (ou la confirmation qu’un nouveau dépôt est souhaité) et le choix de l’hébergement/base de données. Ne pas publier de clé secrète dans le dépôt.
