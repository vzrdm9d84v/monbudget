# MonBudget Cycle — correction de la connexion sur iPhone

## Ce qui a été diagnostiqué

- Supabase reçoit bien la requête d’authentification et la refuse avec `invalid_credentials`.
- Les mêmes identifiants fonctionnent sur Mac, y compris en navigation privée.
- L’échec se produit sur Safari **et** Firefox sur le même iPhone. Il ne s’agit donc pas d’un simple cache Safari.
- Le fichier joint `mon_budget_par_cycle.html` est la version locale d’origine : il n’inclut ni authentification ni synchronisation Supabase. Le nouveau `index.html` réintègre ces fonctions.

La cause exacte du contenu différent envoyé depuis l’iPhone (mot de passe, caractères Unicode ou saisie/AutoFill) ne peut pas être lue dans les journaux Supabase : ils indiquent seulement que la paire reçue est refusée. La correction évite de dépendre de ce point fragile.

## Corrections intégrées

1. Champs iPhone configurés correctement :
   - e-mail en `type=email`, `autocomplete=username`, sans majuscule, correction automatique ni vérification orthographique ;
   - mot de passe en `autocomplete=current-password`, transmis sans le modifier ;
   - bouton **Voir / Masquer** le mot de passe.
2. Normalisation prudente de l’adresse e-mail : minuscules et suppression des espaces invisibles.
3. Bouton **Recevoir un lien de connexion par e-mail** : c’est la méthode recommandée sur l’iPhone. Elle ouvre le compte existant sans mot de passe.
4. `shouldCreateUser: false` : le lien ne crée pas un nouvel utilisateur par erreur.
5. Chargement des données distantes **avant toute écriture** : si une ligne existe déjà dans `public.budget_data`, elle est chargée et n’est pas remplacée par les données de démonstration.
6. Cache local distinct pour chaque utilisateur, synchronisation automatique différée et bouton **Synchroniser**.
7. En cas de coupure ou d’erreur Supabase, les modifications restent dans le cache local et l’application affiche l’état de synchronisation.
8. Aucune clé secrète, Publishable key réelle, adresse e-mail, mot de passe ou donnée bancaire n’est inscrite dans le fichier.

## Avant de remplacer le fichier GitHub

Sur le Mac où l’application actuelle fonctionne :

1. Ouvrez **Sauvegarde**.
2. Cliquez sur **Exporter JSON** et conservez le fichier.
3. Vérifiez que l’état affiché est **Synchronisé**.
4. Dans Supabase, ouvrez `Table Editor > budget_data` et vérifiez qu’une ligne existe. Ne la modifiez pas.

Cette sauvegarde est une précaution. Le remplacement de `index.html` ne supprime pas la table, l’utilisateur ni la ligne existante.

## Mise à jour de GitHub Pages

1. Décompressez `monbudget-correction-iphone.zip`.
2. Ouvrez le dépôt GitHub qui publie MonBudget.
3. À la racine de la branche `main`, ouvrez ou remplacez le fichier nommé exactement `index.html`.
4. Chargez le nouveau `index.html`, puis validez avec **Commit changes**.
5. Ne supprimez pas le dépôt, ne recréez pas le projet Supabase et ne rejouez pas le SQL de création de table.
6. Attendez la fin du déploiement GitHub Pages, puis ouvrez l’adresse exacte indiquée dans `Settings > Pages`.

## Vérification Supabase obligatoire pour le lien de connexion

Dans `Supabase > Authentication > URL Configuration` :

- **Site URL** doit être l’adresse GitHub Pages exacte de MonBudget ;
- **Redirect URLs** doit contenir cette même adresse, avec le chemin `/monbudget/` et le `/` final si cette forme est utilisée par GitHub Pages.

Exemple de forme uniquement :

```text
https://VOTRE-COMPTE.github.io/monbudget/
```

## Première connexion corrigée sur l’iPhone

1. Ouvrez l’adresse GitHub Pages exacte dans le navigateur de l’iPhone.
2. Si l’écran de configuration apparaît, saisissez :
   - Project URL : `https://yqpgayqdqjcysjvmdscr.supabase.co`
   - Publishable key : la clé publique `sb_publishable_...`
3. Ne mettez pas `/rest/v1/` dans Project URL.
4. Saisissez l’adresse e-mail du compte existant.
5. Appuyez sur **Recevoir un lien de connexion par e-mail**.
6. Ouvrez l’e-mail sur ce même iPhone et touchez le lien.
7. MonBudget doit s’ouvrir avec le compte existant et charger la ligne déjà présente dans `budget_data`.
8. Vérifiez qu’une opération connue apparaît avant d’ajouter ou de modifier quoi que ce soit.

Le lien est à usage unique. Supabase limite normalement les demandes trop rapprochées ; attendez au moins une minute avant d’en demander un nouveau.

## Test de synchronisation sans risque

1. Sur l’iPhone, vérifiez une opération déjà connue.
2. Ajoutez ensuite une petite opération de test.
3. Attendez l’état **Synchronisé**.
4. Sur le Mac, ouvrez MonBudget et cliquez sur **Synchroniser**.
5. Vérifiez que l’opération apparaît.
6. Supprimez l’opération de test si vous le souhaitez, puis attendez à nouveau **Synchronisé**.

## Si les données n’apparaissent pas

- N’utilisez pas **Réinitialiser les données de démo**.
- Vérifiez l’adresse e-mail utilisée et la présence de la ligne dans `budget_data`.
- Cliquez une fois sur **Synchroniser**.
- Si l’application affiche une erreur RLS ou `permission denied`, vérifiez les politiques et les droits `SELECT, INSERT, UPDATE` du rôle `authenticated`; ne supprimez pas la ligne.
- La sauvegarde JSON exportée sur le Mac reste disponible en dernier recours via **Sauvegarde > Importer JSON**.
