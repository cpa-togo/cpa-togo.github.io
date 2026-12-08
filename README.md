# Gestion Commerciale CPA-Togo

Plateforme en ligne pour suivre la prospection de CPA (Consultations & Projets d'Afrique) :
clients potentiels, échanges, étapes, bons de commande, projection du chiffre d'affaires et prix.

- **Adresse** : <https://cpa-togo.github.io/> (dépôt `cpa-togo/cpa-togo.github.io`, organisation GitHub « cpa-togo »).
- **Hébergement des pages** : GitHub Pages (gratuit).
- **Connexion, données et présence en ligne** : Supabase (gratuit pour démarrer).
- Connexion par **e-mail + code d'accès**. Le bandeau « N en ligne » montre qui est connecté en temps réel.

## Contenu

| Onglet | Rôle |
|---|---|
| Tableau de bord | Chiffres clés, 3 catégories de clients, entonnoir, prochaines actions, derniers échanges |
| Clients potentiels | Liste filtrable (Entreprises & bureaux d'études / Écoles & formation / Particuliers & formateurs), fiche client, export Excel |
| Situation réelle des clients | Clients abordés avec approche, étape, bons de commande et avancement (%) |
| Suivi bons de commande | Registre des BC ; seul un administrateur les valide |
| Simulation & projection | Objectif, réalisé, pipeline pondéré (montant potentiel × avancement) |
| Prix | Catalogue licences, formations et services |
| Équipe | Membres, présence, changement de nom et de code |

Étapes et avancement : À contacter 0 % · Contacté 10 % · RDV obtenu 50 % · RDV effectué – en attente de retour 75 % ·
Proposition / devis envoyé 90 % · Bon de commande validé 100 % · Perdu / pas intéressé.

## Mise en ligne (une seule fois)

### 1. Supabase (base de données et connexion)
1. Créez un compte sur <https://supabase.com>, puis un projet (région : Europe, par exemple Frankfurt). Notez le mot de passe de la base.
2. **SQL Editor** › New query : collez le contenu de `supabase/schema.sql`, puis **Run**.
3. Nouvelle requête : collez `supabase/seed.sql` (les 90 prospects + le catalogue), puis **Run**.
   Ce fichier n'est **pas** publié sur GitHub (il contient la liste de prospection) : il reste sur votre PC.
4. **Authentication › Sign In / Providers › Email** : désactivez « Allow new users to sign up »
   (seuls les comptes créés par l'administrateur pourront se connecter).
5. **Authentication › Users › Add user › Create new user** : e-mail + code d'accès, cochez « Auto Confirm User ».
   Faites-le pour chaque membre de l'équipe.
6. Donnez le rôle administrateur (validation des BC, prix, suppressions) — SQL Editor :
   ```sql
   update public.profiles set role = 'admin' where email = 'votre.email@exemple.com';
   ```
7. **Project Settings › API** : copiez *Project URL* et la clé *anon public* dans `js/config.js`.

### 2. GitHub Pages (le site)
1. Le dépôt s'appelle `cpa-togo.github.io` dans l'organisation GitHub `cpa-togo` : ce nom particulier publie le site
   à la racine, <https://cpa-togo.github.io/>.
   GitHub Pages gratuit exige un dépôt **public** : le code est visible, mais **aucune donnée client n'y figure**
   (elles sont dans Supabase, accessibles uniquement après connexion).
2. Dépôt › **Settings › Pages** › Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. Dans Supabase › **Authentication › URL Configuration**, l'adresse du site est dans *Site URL*
   (utile pour l'e-mail « code oublié »).
4. Pour publier une modification : changez le numéro `?v=N` dans `index.html`, `js/app.js` et `js/data.js`
   (sinon les navigateurs gardent l'ancienne version une dizaine de minutes), puis :

```bash
git push origin main
```

## Empêcher la mise en pause de Supabase (offre gratuite)
Un projet Supabase gratuit se met en pause après 7 jours sans activité. La tâche GitHub Actions
`.github/workflows/garder-supabase-actif.yml` appelle la fonction `ping()` de la base **tous les 3 jours**
(les 1, 4, 7… du mois, vers 6 h 17 à Lomé), même si personne ne se connecte et même PC éteint.
- Suivi : dépôt GitHub › onglet **Actions** › « Garder Supabase actif ». Une croix rouge = la base n'a pas répondu
  (ouvrir supabase.com › projet cpa-suivi › *Restore project*). GitHub envoie aussi un e-mail en cas d'échec.
- Lancer à la main : **Actions › Garder Supabase actif › Run workflow**.
- Si le dépôt reste 45 jours sans modification, la tâche met à jour `.github/derniere-activite.txt` pour que GitHub
  ne la désactive pas. Pensez alors à faire `git pull` avant d'envoyer une modification depuis le PC.
- Avec l'offre payante Supabase Pro, cette tâche devient inutile.

## Logos
- Logo CPA : `assets/logo-cpa.png` (fond transparent).
- Logos partenaires : `assets/partenaires/` (SOLIDWORKS, Dassault Systèmes, ABBK PhysicsWorks), affichés sur l'écran de connexion et en pied de page. Pour en ajouter un, déposez le fichier et ajoutez une balise `<img>` dans `index.html` (deux endroits).

## Tester sur le PC (mode démo)
Si `js/config.js` est vide, la plateforme fonctionne en **mode démo** : n'importe quel e-mail/code,
données gardées dans le navigateur, chargées depuis `data/demo.json` (non publié).

```bash
python -m http.server 8765
```
puis ouvrir <http://localhost:8765>.

## Régénérer les données depuis Notion
`outils/generer_donnees.py <export_notion.json>` produit `supabase/seed.sql` et `data/demo.json`.

## Plus tard : hébergement payant
Pour un nom de domaine CPA et plus de contrôle : Netlify/Vercel (déploiement depuis GitHub, domaine personnalisé)
et le plan Supabase Pro (sauvegardes quotidiennes). Le code ne change pas.
