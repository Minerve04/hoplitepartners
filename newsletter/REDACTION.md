# La Relève — procédure de rédaction hebdomadaire

Lettre RH défense de Hoplite Partners. Envoi automatique par Make le **mardi 08:00 (Paris)**
à tous les inscrits de l'onglet « Newsletter » du Sheet Admin. Aperçu envoyé à Thomas le **lundi 16:00**.

## Ce que Make attend
- Fichier `newsletter/derniere.html` sur `main` (servi par GitHub Pages).
- Commentaire `<!--ENVOI:AAAA-MM-JJ-->` = date du mardi d'envoi. Sans cette date exacte, rien ne part (sécurité anti-doublon).
- Commentaire `<!--OBJET:...-->` = objet de l'e-mail.
- Lien de désinscription : `href="%%DESINSCRIPTION%%"` (remplacé par Make pour chaque abonné). Ne jamais le supprimer.
- `<meta name="robots" content="noindex">` dans `derniere.html`.

## Chaque lundi
1. Veille des 7 derniers jours (recherches web en français et en anglais) : recrutements et plans d'embauche
   des industriels de défense européens, levées de fonds deftech (= futures embauches), nominations,
   dispositifs publics (DGA, France Travail, Défense Mobilité, réserve), reconversion militaire, salaires.
   Ne retenir que des faits sourcés et datés ; ne rien inventer ; pas d'information sensible (unités, opérations).
2. Copier le numéro précédent comme gabarit et garder la même structure :
   en-tête (n° + date), édito court, « L'essentiel de la semaine » (3 brèves avec lien « Lire »),
   « Les profils les plus recherchés » ou « Qui recrute », « Le conseil transition », « Le chiffre de la semaine »,
   bloc double CTA recruteurs/candidats, signature **Julie**, pied de page avec désinscription.
3. Incrémenter le numéro, mettre à jour titre, préheader, OBJET et ENVOI (mardi suivant).
4. Archive web : copier en `newsletter/AAAA-MM-JJ.html` en remplaçant la balise robots par
   `<link rel="canonical" href="https://hoplitepartners.com/newsletter/AAAA-MM-JJ.html">`
   et `%%DESINSCRIPTION%%` par `https://hoplitepartners.com/newsletter/desinscription.html`.
   Dans l'archive seulement, garder et mettre à jour la description, les balises `og:` et le bloc JSON-LD (titre, résumé, date, URL)
   en reprenant l'archive du numéro précédent.
5. `newsletter/index.html` : ajouter le numéro en tête de liste juste sous `<!--ARCHIVES-->`.
   `sitemap.xml` : ajouter l'URL de l'archive.
6. Commit + push sur `main`.

Ton : français clair, phrases courtes, vouvoiement, factuel, utile pour un militaire en transition comme pour un recruteur.
Tous les e-mails Hoplite Partners sont signés « Julie ».

## Rubriques vivier et recherches (à partir du n°2)
Avant d'écrire, lancer le scénario Make **« Hoplite — Newsletter : export profils et recherches anonymisés »**
(id 9331315, équipe 1721151, via l'outil Make `scenario_run`). Il renvoie :
- `profils` : une ligne par candidat qui a donné son accord (colonne P du Vivier = oui), sans nom ni e-mail ;
- `missions` : une ligne par recherche autorisée par le client (colonne R de Missions = oui), sans nom de société.

Règles :
- **« Profils disponibles » : 5 au maximum.** Priorité aux dépôts les plus récents et aux profils jamais présentés.
  Une carte = référence (ex. HP-261219-1839), titre court, 2 lignes (situation, spécialité, poste visé, zone, disponibilité, fourchette).
  Utiliser l'« ACCROCHE » si elle existe. Rester générique : aucune unité, opération, affectation, habilitation, âge ni détail qui permette de reconnaître la personne.
  Appel à l'action : « Recruteurs : répondez avec la référence. »
- **« Recherches en cours »** : poste, lieu, fourchette, type d'entreprise (champ ACCROCHE ENTREPRISE, sinon « entreprise de défense ») ; **jamais le nom de la société** ni un détail qui l'identifie.
  Appel à l'action : « Ce poste vous correspond ? Déposez votre profil » (lien /candidats/).
- Si une liste est vide, omettre la rubrique (ou garder un encart incitant à déposer son profil).
- Si le scénario Make n'est pas accessible, écrire le numéro sans ces rubriques et le signaler dans le résumé final.
- Ne pas recopier ces fiches ailleurs que dans la lettre.
