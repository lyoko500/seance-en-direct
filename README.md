# Séance en direct

Minuteur de séance pour la classe : déroulé par phases, questions d'activité projetées, correction (réponses écrites, corrigé importé ou lien OneDrive) et bilan prévu / réel.

L'application tient dans un seul fichier, `index.html`. Ce dépôt est **public** et ne contient **aucune donnée** : vos séances et vos corrigés vont dans un second dépôt, **privé**.

## Mise en place (une seule fois)

### 1. Publier l'application

1. Sur GitHub, créez un dépôt **public** nommé `seance-en-direct`.
2. Cliquez sur **Add file › Upload files**, déposez `index.html` et ce `README.md`, puis **Commit changes**.
3. Allez dans **Settings › Pages**. Dans *Branch*, choisissez `main` et `/ (root)`, puis **Save**.
4. Une minute plus tard, l'application est en ligne à l'adresse `https://lyoko500.github.io/seance-en-direct/`.

### 2. Créer le dépôt privé des données

1. Créez un second dépôt nommé `seance-donnees`, en le réglant sur **Private**.
2. Cochez **Add a README file** pour qu'il ne soit pas vide.

### 3. Créer le jeton d'accès

1. Ouvrez https://github.com/settings/personal-access-tokens/new (jeton *fine-grained*).
2. **Token name** : `seance-en-direct`.
3. **Expiration** : par exemple 1 an. Notez la date : il faudra en créer un nouveau à l'échéance.
4. **Repository access** : *Only select repositories*, puis choisissez **`seance-donnees` uniquement**.
5. **Permissions › Repository permissions › Contents** : réglez sur **Read and write**. Ne touchez à rien d'autre.
6. Cliquez sur **Generate token** et copiez le jeton (il commence par `github_pat_`). GitHub ne vous le remontrera plus.

### 4. Connecter chaque poste

Sur votre Mac, puis sur le PC de la salle, ouvrez l'application. Dans **Préparer**, remplissez le bloc **Synchronisation GitHub** (identifiant, `seance-donnees`, jeton), puis cliquez sur **Connecter**.

- Le premier poste connecté envoie ses séances dans le dépôt.
- Les postes suivants les récupèrent.
- Le voyant en haut de la page indique « Enregistré dans GitHub ».

## Choisir la séance (le plus simple)

1. Dans **Préparer**, bloc **Choisir la séance**, ouvrez les dossiers : niveau (6e, 5e, 4e, 3e) › séquence › activité.
2. Cliquez sur l'activité. Le déroulé se construit tout seul à partir de la fiche corrigée :
   - **Mise en situation** : la situation déclenchante (texte et image) et les 3 encadrés vides à compléter au crayon ;
   - **Correction des encadrés** : les réponses dévoilées une à une ;
   - pour chaque partie **Activités (niveaux…)** : une phase *Activité* (questions, réponses en blanc, avec les ressources) puis une phase *Correction* (réponses dévoilées une à une, sans les ressources) ;
   - **Ma synthèse**, à compléter avec la classe.
3. Les durées viennent des titres de la fiche, par exemple « (15’) ». Pour une partie Activités, environ un tiers du temps est réservé à la correction. Ajustez si besoin, puis cliquez sur **Lancer en classe →**.

Une fiche qui ne suit pas le gabarit donne deux phases : la fiche entière à compléter, puis sa correction.

### Classes, demi-groupes et emploi du temps Pronote

Dans **Préparer**, bloc **Classe**, chaque classe garde sa propre séance et l'endroit où elle s'est arrêtée.

- **Depuis Pronote** : le service du Mac relit votre emploi du temps Pronote toutes les 30 minutes et l'enregistre dans `edt.json` du dépôt privé. Il ne garde que l'horaire, la classe, le groupe et la salle des cours de technologie, sans les cours annulés. Le bouton **Ajouter mes classes** crée les classes qui y figurent.
- **À l'heure du cours**, la bonne classe, et le bon demi-groupe, sont choisis tout seuls (dès 10 minutes avant le début). Rien ne change pendant qu'une séance est en cours, et vous pouvez toujours choisir une autre classe à la main.
- **Demi-groupes** : une classe vue aussi en demi-groupes a une seule progression. Choisissez *Classe entière*, *Groupe 1* ou *Groupe 2*. Quand les deux groupes passent le même jour, le second repart du même point que le premier ; ensuite, la classe continue là où le second s'est arrêté.
- Sous chaque classe : où elle en est et son prochain cours.
- Quand une activité est terminée, l'application propose **Préparer la suivante** (Activité 1 → Activité 2, dans la même séquence).
- **Sans classe** permet de préparer une séance libre sans toucher à la progression des classes.
- Le lien Pronote est rangé dans le Trousseau du Mac (service `seance-en-direct-pronote`), jamais dans un dépôt. Si vous le régénérez dans Pronote, il faudra le remplacer.

### Séance sur plusieurs heures de cours

Le champ **Heure de cours (min)** (55 par défaut) fixe la durée d'une heure. Quand la séance est plus longue, elle est découpée en « Heure 1 », « Heure 2 »…, sans couper une phase.

- Le bouton devient **Lancer l'heure 1 sur 3 →** : seules les phases de cette heure sont lancées.
- À la sonnerie, cliquez sur **Terminer**. L'application retient où reprendre : à la phase suivante si la phase en cours était presque finie, sinon à cette phase. Ce point est enregistré dans GitHub, donc retrouvé sur le PC de la salle.
- La fois suivante, le bouton propose **Lancer l'heure 2 sur 3 →**. Les heures déjà faites sont grisées.
- Pour repartir d'ailleurs, choisissez la phase dans **Commencer à**.
- Si l'onglet est resté ouvert avec le chrono en marche, l'heure est close automatiquement à la réouverture, sans compter le temps d'absence.

### Collection Pearltrees

Sous le nom de la séance, collez l'adresse de la collection Pearltrees de la séquence (ouvrez la collection, puis copiez l'adresse de la page). Le lien est enregistré une seule fois pour toutes les activités de la séquence. En classe, un bouton **Pearltrees ↗** en haut à droite ouvre la collection dans un nouvel onglet ; pour une collection privée ou passée par l'ENT, connectez-vous d'abord à Pearltrees sur le poste.

## Au quotidien

- Les modifications sont envoyées à GitHub environ 4 secondes après la dernière frappe, et aussi quand vous changez d'onglet.
- Vos séances sont rangées dans `seances.json` du dépôt privé. Chaque enregistrement crée une version, ce qui vous permet de revenir en arrière depuis l'historique du fichier sur GitHub.
- Un corrigé importé est copié dans le dossier `corriges/` du dépôt privé. Si vous modifiez l'original dans OneDrive, importez-le de nouveau.
- Pour la correction par **lien OneDrive**, rien n'est copié : le bouton ouvre le lien dans un nouvel onglet.
- Si deux postes modifient en même temps, c'est le dernier enregistrement qui gagne. Ouvrez **Recharger depuis GitHub** en arrivant sur un poste pour partir de la dernière version.

## Fiches Word corrigées, mises à jour automatiquement

Sur le Mac de l'enseignant, un petit service copie toutes les 2 minutes, dans le dossier `fiches/` du dépôt privé, les `.docx` de OneDrive dont le nom contient « corrigé » ou « correction ». Il ne copie que les fiches modifiées.

- Dans **Préparer**, pour une activité, choisissez **Fiche Word corrigée (mise à jour automatique)**, puis la fiche dans la liste.
- Pendant la phase **Activité**, la fiche s'affiche avec ses questions, ses documents ressources et des cases vides à la place des réponses.
- Pendant la phase **Correction**, les mêmes questions s'affichent sans la colonne Ressources, et les réponses se dévoilent une à une.
- En classe, la correction affiche la dernière version synchronisée, avec sa date. La fiche n'est pas montrée comme une page Word ou PDF : son contenu est intégré à l'application.
  - **Parties** : un bouton par titre de la fiche (Situation déclenchante, Mes constats, Activités, Ma synthèse…). L'application s'ouvre sur la première partie « Activités ».
  - **Réponses** : le texte écrit en couleur dans la correction (vert, rouge, bleu…) est repéré automatiquement et masqué. **Réponse suivante** (ou la touche R) les dévoile une à une. Un clic sur une réponse l'affiche ou la masque.
  - **Tableaux, images et schémas** sont repris. Les zones de texte posées sur une image (étiquettes d'un schéma) gardent leur place.
  - Limites : les images au format EMF/WMF, les graphiques et les SmartArt ne s'affichent pas (un message le signale). Pour qu'une réponse soit masquée, écrivez-la dans une couleur différente du reste de la fiche.
- Le service a besoin que le Mac soit allumé et OneDrive synchronisé. Son journal se trouve dans `~/Library/Logs/seance-en-direct-sync.log`.
- Pour l'arrêter : `launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/fr.seance-en-direct.sync-corriges.plist`

## Sécurité

- Le jeton reste dans le navigateur du poste où vous l'avez saisi. Il ne donne accès qu'au dépôt `seance-donnees`.
- En cas de doute (poste perdu, jeton exposé), révoquez-le sur https://github.com/settings/personal-access-tokens, puis créez-en un nouveau.
- Sur un poste qui ne vous appartient pas, cliquez sur **Déconnecter ce navigateur** à la fin de la séance.
- Ne mettez jamais de corrigés dans le dépôt public `seance-en-direct` : tout ce qu'il contient est visible par tous.

## Si le réseau du collège bloque GitHub

Le voyant affiche alors « GitHub injoignable ». L'application continue de fonctionner avec les données déjà présentes dans ce navigateur. Demandez au référent numérique d'autoriser `github.io` et `api.github.com`.
