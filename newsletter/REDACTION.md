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
5. `newsletter/index.html` : ajouter le numéro en tête de liste juste sous `<!--ARCHIVES-->`.
   `sitemap.xml` : ajouter l'URL de l'archive.
6. Commit + push sur `main`.

Ton : français clair, phrases courtes, vouvoiement, factuel, utile pour un militaire en transition comme pour un recruteur.
Tous les e-mails Hoplite Partners sont signés « Julie ».
