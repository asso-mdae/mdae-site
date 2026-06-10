# Mettre le site MDAE en ligne — guide pas à pas

## Ce qu'il faut comprendre d'abord

Ton site est codé en HTML/CSS/JS « à la main ». **Wix ne sait pas héberger ce type de fichiers** : on ne peut pas y déposer un dossier de pages HTML pour qu'elles deviennent le site. Pour mettre EN LIGNE ton site **exactement comme tu l'as codé**, on utilise un hébergeur de sites statiques (gratuit), puis on fait pointer ton domaine `mdae.fr` dessus.

Le dossier `_SITE_A_PUBLIER` (à côté de ce guide) est **prêt à publier** : 50 pages, toutes les images et les PDF de la Gazette, aucun lien cassé. C'est ce dossier, et lui seul, qu'on met en ligne.

---

## Étape 1 — Créer un compte d'hébergement gratuit

Je recommande **Netlify** (le plus simple : on glisse-dépose un dossier, et on peut brancher un domaine). Alternative équivalente : Cloudflare Pages.

1. Va sur https://app.netlify.com/signup
2. Crée un compte gratuit (avec ton email ou un compte GitHub/Google).

## Étape 2 — Publier le site (glisser-déposer)

1. Une fois connecté, va sur https://app.netlify.com/drop
2. Ouvre le dossier `_SITE_A_PUBLIER` sur ton ordinateur.
3. **Glisse le dossier entier** dans la zone de la page Netlify.
4. Attends la fin de l'envoi (~178 Mo, quelques minutes selon ta connexion).
5. Netlify te donne une adresse de test du type `https://nom-aleatoire.netlify.app`.

→ **Ouvre cette adresse : c'est ton site en ligne, à l'identique.** Vérifie que tout s'affiche (page d'accueil, menu, actualités, promos, Gazette). Rien n'est encore touché côté `mdae.fr` ni côté Wix à ce stade : tu testes en toute sécurité.

## Étape 3 — Donner un nom propre au site

1. Dans Netlify : **Site configuration → Change site name**, mets par ex. `mdae`.
   L'adresse devient `https://mdae.netlify.app` (plus présentable).

## Étape 4 — Brancher le domaine `mdae.fr`

⚠️ Cette étape bascule `mdae.fr` de Wix vers le nouveau site. Le site Wix actuel n'est pas supprimé, mais le domaine pointera désormais vers ta version. À faire quand tu es sûr que le test de l'étape 2 est bon.

1. Dans Netlify : **Domain management → Add a domain** → saisis `mdae.fr`.
2. Netlify affiche les **enregistrements DNS** à configurer. En général :
   - un enregistrement **A** pour `mdae.fr` (apex) vers l'IP indiquée par Netlify ;
   - un enregistrement **CNAME** pour `www.mdae.fr` vers `ton-site.netlify.app`.
3. Connecte-toi chez le **gestionnaire du domaine `mdae.fr`** (là où le domaine a été acheté / est géré : OVH, Gandi, ou l'interface Wix Domaines si le domaine est chez Wix).
4. Remplace les enregistrements DNS actuels (qui pointent vers Wix) par ceux fournis par Netlify.
5. Sauvegarde. La propagation DNS prend de quelques minutes à quelques heures.
6. Reviens dans Netlify et active le **HTTPS / certificat SSL** (bouton automatique « Verify / Provision certificate »).

→ Une fois la propagation faite, `https://mdae.fr` affiche ton nouveau site.

---

## Points d'attention

- **Sauvegarde Wix** : ne supprime pas le site Wix tant que `mdae.fr` n'affiche pas correctement la nouvelle version. Tu pourras y revenir en remettant les anciens DNS si besoin.
- **Qui gère le domaine ?** L'étape 4 suppose que tu as accès à la configuration DNS de `mdae.fr`. Si c'est l'école/un prestataire qui le gère, transmets-lui les enregistrements fournis par Netlify.
- **Mettre à jour le site plus tard** : tu modifies tes fichiers en local, puis tu re-glisses le dossier sur Netlify (ou tu connectes un dépôt GitHub pour des mises à jour automatiques). Je peux t'aider à mettre ça en place.

## Tu veux que je le fasse avec toi ?

Quand tu es prêt, je peux te guider en direct dans le navigateur (création du compte, dépôt du dossier, réglage des DNS), étape par étape sur ton écran. Dis-moi simplement « on y va ».
