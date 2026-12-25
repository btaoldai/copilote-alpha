# copilote-alpha

Un skill pour Claude qui mène un gros dossier jusqu'au bout pendant que vous faites autre chose, avec un seul interlocuteur : **Alpha**.

Nom du skill : `copilote-session`. Version : 4.3.0. Licence : MIT.

## L'idée en une minute

Un gros dossier (un cours à construire, un code à remettre en ordre, un rapport à écrire) tient rarement dans une seule conversation. On finit par répéter le contexte, par perdre le fil de ce qui a été décidé, et par tout vérifier soi-même.

Avec ce skill, vous parlez à une seule conversation, appelée Alpha. Ensemble, vous découpez le dossier en petites unités de travail, les **lots**, et vous figez ce plan. Ensuite, une tâche planifiée se réveille seule, livre un lot par exécution, le fait relire, et note ce qu'elle a fait. Alpha vous dit ce qui est fait, ce qui bloque, et ce qu'il attend de vous. Vous n'intervenez que pour les décisions qui comptent vraiment.

## Qu'est-ce qu'un skill ?

Un skill est un dossier de consignes que Claude lit quand vous le lui demandez. Ce n'est pas un programme : il n'y a rien à compiler ni à lancer. Celui-ci se compose de fichiers texte et d'une page web.

## Comment ça marche

1. **Vous demandez.** Dans une conversation reliée à votre ordinateur, vous écrivez « sois mon copilote sur <votre dossier> ». Le skill ne démarre jamais seul.
2. **Vous préparez le plan ensemble.** Alpha lit votre dossier, propose des lots et vous pose les questions ouvertes. Chaque lot a un nom explicite, un critère de sortie mesurable, une preuve et un poids (léger, moyen ou lourd).
3. **Vous figez le plan.** Rien ne s'exécute avant votre accord. Ensuite, le plan ne change qu'avec votre approbation.
4. **Une tâche travaille pour vous.** Avec votre accord, Alpha crée une tâche planifiée récurrente pour le dossier. Chaque exécution prend un lot, ou une étape d'un lot lourd.
5. **Chaque livraison est relue.** Des relecteurs indépendants (d'autres agents Claude, qui n'ont pas écrit le travail) rendent un verdict. L'exécution corrige et redemande, trois tours au plus.
6. **L'exécution suivante contrôle la précédente.** Un lot clos est vérifié avant que le plan avance.
7. **Vous suivez sur un tableau.** Une petite page web montre la vue d'ensemble, le plan figé, les lots avec leur état, et les décisions qui vous attendent, chacune avec son contexte, ses options, le pour, le contre et une recommandation. Vous répondez sur le tableau ou dans la conversation.
8. **Elle s'arrête quand il le faut.** La tâche se met en pause seule après 24 heures passées à vous attendre, et se désactive quand tous les lots sont clos.

Rien n'est gardé dans la mémoire de Claude entre deux exécutions. La mémoire, ce sont des fichiers ordinaires dans votre dossier : un journal (une ligne par événement), le plan, un fichier de décisions, le tableau, et un petit « espace Alpha » (une fiche d'état, un carnet, les textes de relève). Vous pouvez tous les ouvrir et les lire.

## Ce que ça fait

- Découpe le travail en lots nommés, avec un critère de sortie mesurable et une preuve.
- Livre un lot par exécution, sans surveillance, dans une liste de dossiers que vous avez approuvée.
- Fait relire chaque livraison jusqu'au GO, puis la contrôle de nouveau à l'exécution suivante.
- Relance ce qui est resté en chemin, et passe un lot au rouge quand le même échec se produit deux fois.
- Tient le tableau à jour et vous dit, en une phrase, la seule chose qu'il attend de vous.
- Tranche seul les petites choses et vous dit lesquelles, pour que vous puissiez le contredire.
- Prépare sa propre relève quand une conversation devient trop longue, pour qu'un nouvel Alpha reprenne sans rien perdre.

Outils comparables : libres et maintenus, GitHub Spec Kit et BMAD-METHOD ; propriétaires, Devin et Factory. Ils outillent la spécification ou l'exécution d'un développement logiciel. Ce skill n'écrit pas de code par lui-même : il tient le plan, le contrôle et le lien avec vous, quel que soit le métier du dossier.

## Ce que ça ne fait pas

- Ne démarre jamais seul : seulement sur votre demande explicite.
- Ne crée, ne modifie et ne désactive aucune tâche planifiée sans votre accord, hors sa propre pause, la reprise qui suit votre réponse, sa propre fin et la désactivation de sa tâche de relève.
- Ne lance aucune commande git, ne supprime rien (il déplace vers `_a-supprimer/`), ne publie et n'envoie rien en votre nom.
- N'applique jamais un skill, ni un fichier verrouillé sans votre accord explicite en conversation : il livre un diff et vous décidez.
- Ne remplace pas votre jugement sur une décision irréversible : il la prépare et s'arrête.
- Ne fait pas le café — il note au journal que la cafetière attend votre accord, et vous relance au bout de 24 heures.

## Ce qu'il vous faut

- Claude, avec les skills activés.
- Un dossier de travail en fichiers sur votre ordinateur, et une conversation qui peut y accéder.
- Des tâches planifiées qui peuvent utiliser cet ordinateur, et des sous-agents pour les relectures.
- Des artefacts avec base de données, pour le tableau : la page déclare les capacités `db` et `user`.
- Un outil de notification, pour être prévenu quand une exécution vous attend.

Sans ordinateur relié, tableau ou notification, le skill le signale et continue avec ce qui reste possible. Sans sous-agents, les lots ne peuvent pas être clos.

## Installer

1. Télécharger ce dépôt (bouton vert « Code », puis « Download ZIP »), ou le cloner.
2. Faire une copie de travail du dossier `copilote-session/` hors de git. Vous y mettrez vos propres valeurs, qui ne doivent pas repartir en ligne.
3. Remplacer les six repères par vos valeurs : votre prénom, votre fuseau horaire, et quatre dossiers ou listes. [PLACEHOLDERS.md](PLACEHOLDERS.md) explique chacun et donne une commande qui fait tout d'un coup.
4. Ajouter le dossier à vos skills : le déposer dans le dossier de skills de votre espace de travail, ou le compresser et l'importer dans votre compte Claude.
5. Vérifier : ouvrir une nouvelle conversation et demander « quels skills as-tu ? ». `copilote-session` doit apparaître.

## Première utilisation

1. Ouvrir une conversation reliée à l'ordinateur qui contient votre dossier.
2. Écrire : **sois mon copilote sur <votre dossier>**.
3. Répondre aux questions d'Alpha. Il propose un plan : lisez les lots et leurs critères de sortie.
4. Donner votre accord sur le plan. Alpha écrit alors le texte de la tâche planifiée, le fait relire, et vous présente une carte qui décrit la tâche : son nom, les dossiers qu'elle peut toucher, sa cadence, et comment l'arrêter.
5. Donner votre accord sur la tâche. À partir de là, les exécutions livrent les lots. Revenez quand vous voulez : la première ligne d'Alpha donne toujours l'état de la tâche, la deuxième la seule chose qu'il attend de vous.

Trois mots utiles à écrire à Alpha : « pause », « reprise », et « blocs » (pour recevoir, une à une, les commandes qu'il a préparées et que vous lancez vous-même).

## Contenu du dépôt

| Élément | Rôle |
|---|---|
| `copilote-session/SKILL.md` | Le noyau : suffit pour une réponse ordinaire d'Alpha |
| `copilote-session/references/` | Quatre fichiers lus à la demande : mise en place, exécution, relève, versions antérieures |
| `copilote-session/agents/` | Fiches de rôle des sous-agents (explorateur, rédacteur, relecteur, auditeur de code) et bloc de mission |
| `copilote-session/assets/tableau-de-pilotage/index.html` | La page du tableau, publiée comme artefact à la mise en place |
| `PLACEHOLDERS.md` | Les repères à remplacer et la commande pour le faire |
| `SECURITY.md` | Comment signaler un problème de sécurité |

## Limites connues

- **Le skill vous parle en français.** Les fichiers lus par le modèle sont en anglais ; tout ce qui vous est destiné (réponses, journal, tableau, statuts comme « à faire », « réserve », « attend … ») est en français, et ces mots font partie du format des fichiers. Pour l'utiliser dans une autre langue, il faut modifier la section `language` de `SKILL.md` et traduire les statuts partout à la fois, dans le skill et dans la page du tableau.
- Dans les fichiers du skill, « vault » désigne votre espace de travail en fichiers.
- Le skill a été construit et éprouvé dans un seul espace de travail, puis rendu neutre. Attendez-vous à l'ajuster au vôtre.

## Licence

MIT, voir [LICENSE](LICENSE).
