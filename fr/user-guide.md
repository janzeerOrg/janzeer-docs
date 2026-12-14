# Guide de l'utilisateur Janzeer

Bienvenue dans Janzeer. Janzeer est une blockchain — un registre partagé infalsifiable qui consigne la propriété de chaque actif — avec un nombre fixe de pièces et un portefeuille qui vous appartient à vous seul. Ce guide explique, en langage simple, comment configurer votre portefeuille, envoyer et recevoir des pièces, exécuter éventuellement un validateur pour aider à sécuriser le réseau, et rester en sécurité. Aucune connaissance technique n'est nécessaire ; chaque terme est expliqué la première fois qu'il apparaît.

## Ce qu'est Janzeer

Janzeer est un système de monnaie numérique. L'offre de pièces est **fixe** — exactement **100 000 000** — et aucune pièce nouvelle n'est jamais créée à partir de rien. Toutes les pièces qui existeront un jour existent déjà ; le réseau ne peut que les déplacer, jamais en imprimer davantage. C'est ce qui distingue Janzeer de l'argent ordinaire, où une banque centrale peut en créer quand elle le souhaite.

Janzeer est aussi **non custodiaire**. C'est l'idée la plus importante de ce guide, nous la dirons donc clairement : **vous, et vous seul, détenez les clés de vos pièces.** Une « clé » est un secret qui prouve que les pièces sont les vôtres et vous permet de les dépenser. Avec Janzeer, ce secret ne vit que dans votre portefeuille, sur votre propre appareil. Le réseau — les ordinateurs qui font tourner Janzeer — ne le voit jamais, ne le stocke jamais et ne peut jamais s'en servir. L'autre face de la médaille : il n'existe aucune « entreprise » à appeler pour récupérer votre compte. Vous êtes votre propre banque. Ce guide reviendra sans cesse à ce que cela implique pour la sécurité de vos pièces.

Une note sur les noms : le symbole de la pièce est **JNZ**. Ce guide la désigne le plus souvent comme **la pièce** (parfois « la pièce native »).

## Votre portefeuille

Un **portefeuille** est l'application qui conserve vos clés et vous permet d'envoyer, de recevoir et de gérer vos pièces. Parce que Janzeer est non custodiaire, le portefeuille fait tout le travail sensible sur votre propre appareil.

### Créer un nouveau portefeuille

Lorsque vous créez un nouveau portefeuille, celui-ci génère une **phrase de récupération** — appelée aussi **phrase de secours** ou **mnémonique**. Il s'agit d'une liste de **12 mots anglais ordinaires** dans un ordre précis, par exemple : `ribbon lake forest ...`. Ces 12 mots *sont* votre portefeuille. Depuis ceux-ci, votre appareil peut reconstruire toutes les clés et toutes les adresses que vous possédez.

À la création de votre portefeuille, vous devez :

1. **Noter les 12 mots** sur papier, dans l'ordre, et les garder dans un endroit sûr et privé. Beaucoup de gens en font deux copies et les rangent dans deux coffres séparés.
2. **Jamais les saisir dans un site web, les partager, ou en prendre une photo.** Quiconque possède vos 12 mots peut prendre toutes vos pièces.
3. Comprendre que **la phrase ne se récupère pas.** Personne — ni le réseau Janzeer, ni les créateurs du portefeuille, ni aucun service d'assistance — n'en a de copie. Si vous perdez la phrase et perdez votre appareil, les pièces sont perdues à jamais.

Cela peut sembler sévère, mais c'est le prix d'un contrôle véritable de votre argent : aucun tiers ne peut vous exclure, geler vos fonds ou les saisir — et, symétriquement, aucun tiers ne peut vous sauver si vous perdez votre phrase.

### Restaurer à partir d'une phrase de récupération

Si vous changez de téléphone, perdez votre appareil ou souhaitez utiliser votre portefeuille ailleurs, vous pouvez **restaurer** votre portefeuille en saisissant les mêmes 12 mots, dans le même ordre, dans un portefeuille Janzeer neuf. Le portefeuille reconstruit vos clés et votre adresse à l'identique, et votre solde réapparaît (les pièces n'ont jamais été sur l'appareil — elles vivent sur la blockchain ; la phrase se contente de prouver qu'elles sont les vôtres). C'est pourquoi la phrase est si puissante, et pourquoi elle doit être protégée avec tant de soin.

### Votre mot de passe et votre coffre chiffré

Sur un seul appareil, saisir 12 mots à chaque fois serait fastidieux : le portefeuille les garde donc pour vous dans un **coffre chiffré** — un conteneur verrouillé sur votre appareil — et le protège par un **mot de passe** de votre choix.

- Le **mot de passe** déverrouille le portefeuille sur *cet* appareil. Il brouille (chiffre) votre phrase stockée, de sorte que quiconque prend votre téléphone ne peut pas la lire.
- La **phrase de récupération** est la sauvegarde de référence. Si vous oubliez votre mot de passe ou perdez l'appareil, le mot de passe ne vous rendra rien — seuls les 12 mots peuvent ramener votre portefeuille sur un appareil neuf.

En résumé : le mot de passe protège l'usage quotidien ; la phrase de récupération est la sauvegarde véritable et définitive. Choisissez un mot de passe solide, et notez quand même la phrase.

### Votre adresse

Votre **adresse** est comme un numéro de compte que vous communiquez aux autres pour qu'ils puissent vous envoyer des pièces. Elle ressemble à une suite de lettres et de chiffres commençant par `0x`, par exemple `0x06e1c0fa9955a700876f8cb0acc7f13fba9fb8ba`.

- Vous pouvez donner votre adresse publiquement : elle ne permet aux autres que de vous *envoyer* des pièces, jamais de les dépenser.
- Votre adresse est dérivée de vos clés, elles-mêmes issues de votre phrase de récupération ; elle revient donc toujours lorsque vous restaurez votre portefeuille.
- Votre portefeuille affiche l'adresse en **casse mixte** (certaines lettres majuscules, d'autres minuscules), par exemple `0x06E1c0Fa9955a700876F8Cb0acc7F13fbA9fb8Ba`. Il s'agit d'une **somme de contrôle** intégrée qui aide à repérer les fautes de frappe. Vous pouvez quand même coller une adresse entièrement en minuscules et elle sera acceptée — la casse mixte ne sert qu'à se protéger des caractères saisis de travers.

## Envoyer et recevoir des pièces

### Recevoir

Pour recevoir des pièces, donnez votre **adresse** (ci-dessus) à l'expéditeur. Lorsque sa transaction est confirmée, les pièces apparaissent dans votre solde. C'est tout ce que vous avez à faire.

### Envoyer

Pour envoyer des pièces, votre portefeuille vous demande deux choses :

1. **L'adresse du destinataire** — collez-la avec soin, ou scannez son code QR. Vérifiez-la toujours ; une transaction ne se défait pas.
2. **Le montant** à envoyer. Le montant minimal est de **0,1** pièce. (Les pièces se divisent très finement — jusqu'à 8 décimales — mais un transfert ordinaire commence à 0,1.) Une seule exception : si vous joignez un **memo** (une note brève, voir plus bas), vous pouvez envoyer un montant plus petit en même temps.

Vous payez aussi de petits **frais** (voir plus bas). Le portefeuille construit la transaction, la signe avec votre clé *sur votre appareil*, puis l'envoie au réseau. Vous ne révélez votre clé nulle part : le réseau ne reçoit que la preuve que vous avez autorisé le paiement.

### Les frais

Chaque transaction comprend de petits **frais** qui participent au fonctionnement du réseau et rémunèrent celles et ceux qui produisent des blocs. **Le frais minimal est de 0,01** pièce. La plupart des transferts utilisent le minimum.

### Ce que signifie « confirmé »

Après votre envoi, le réseau regroupe les transactions dans un **bloc** — un lot de transactions sur lequel le réseau s'accorde — et l'ajoute à la chaîne. Janzeer a une **finalité en un seul bloc** : dès que votre transaction figure dans un bloc auquel le réseau s'accorde, elle est **définitive et irréversible**. Pas d'attente de « confirmations supplémentaires » comme sur certaines autres blockchains ; un bloc suffit. Quand votre portefeuille affiche la transaction comme **confirmée**, c'est terminé.

### Si un transfert reste en attente — l'accélérer

Un transfert se confirme normalement en bien moins d'une minute. Si le réseau est encombré, ou si le transfert a été envoyé avec des frais trop bas, il peut attendre dans la file — votre portefeuille le liste sous **En attente**, et le montant est réservé (il n'est plus dépensable, mais il n'a pas quitté votre compte non plus). Pendant cette attente, vos transferts suivants attendent derrière lui.

Vous avez deux choix :

- **Attendre.** Un transfert non confirmé au bout de **six heures** est abandonné par le réseau tout seul ; le montant réservé redevient dépensable et rien n'a été facturé.
- **Accélérer.** Ouvrez le transfert en attente et choisissez **Accélérer**. Le portefeuille signe de nouveau le *même* transfert — même destinataire, même montant, même memo — avec des **frais plus élevés** que vous choisissez (il propose le double des anciens frais). Le réseau garde la version qui paie le plus et rejette l'autre, si bien que **vous ne payez que les nouveaux frais, jamais les deux.** Accélérer ne peut ni changer le destinataire ni le montant, et il ne peut pas annuler un transfert déjà confirmé.

Le frais minimal (0,01 JNZ) suffit tant que le réseau n'est pas encombré ; des frais plus élevés ne comptent que lorsque de nombreux transferts se disputent le même bloc.

### Lire votre solde

Votre **solde** est le nombre de pièces que vous pouvez dépenser maintenant. Votre portefeuille vous l'affiche. Deux choses à savoir :

- Les pièces que vous venez d'envoyer et qui ne sont pas encore confirmées sont déjà mise de côté : votre solde dépensable reflète ce qui est vraiment disponible.
- Votre portefeuille affiche aussi votre **nonce** — un simple compteur du nombre de transactions que vous avez envoyées. Nul besoin de le gérer : le portefeuille s'en sert automatiquement pour maintenir l'ordre de vos transactions et empêcher qu'on rejoue un ancien paiement.

## Jetons

Outre la pièce native, Janzeer permet de créer ses propres **jetons**. Un jeton est une pièce sur mesure — avec son nom et son symbole — que n'importe qui peut détenir et envoyer, comme la pièce native. Les jetons vivent sur la *même* blockchain que la pièce native, mais en sont totalement **distincts**.

Ce qu'il faut comprendre avant tout : **un jeton a sa propre offre, sans rapport avec la pièce native.** Créer un jeton, ou en créer davantage, ne crée jamais de pièce native. L'offre fixe de **100 000 000** pièces natives reste intacte — un jeton est simplement sa propre chose, suivie sur le même registre.

### Détenir et envoyer des jetons

Vous n'avez pas besoin d'être quelqu'un de spécial pour utiliser des jetons. **N'importe qui peut recevoir et envoyer un jeton qu'il détient**, exactement comme la pièce native. Si quelqu'un vous envoie un jeton, il apparaît dans votre portefeuille, et vous pouvez le transmettre à n'importe quelle adresse.

### Créer un jeton

Créer un *nouveau* jeton est la seule chose qu'un utilisateur ordinaire ne peut pas faire : **seul un validateur** (un opérateur de nœud inscrit — voir « Exécuter un validateur » plus bas) peut créer un jeton. En le créant, il choisit :

- un **symbole** (un ticker court, comme `GOLD`) et un **nom**,
- le nombre de **décimales** en lesquelles le jeton peut être divisé,
- une **offre maximale** (un plafond que le jeton ne pourra jamais dépasser), et
- un **montant initial** facultatif à créer pour lui-même immédiatement.

### Ce que vous pouvez faire avec des jetons

Il existe cinq actions sur les jetons. Qui peut faire quoi dépend de l'action :

| Action | Ce qu'elle fait | Qui peut la faire |
|---|---|---|
| **Créer** | Fabriquer un tout nouveau jeton (en définir le symbole, le nom, les décimales et l'offre maximale) | **Validateurs uniquement** |
| **Frapper (mint)** | Fabriquer davantage d'un jeton existant (jusqu'à son plafond) | Seul le **créateur** du jeton |
| **Brûler** | Détruire définitivement une partie d'un jeton | Seul le **créateur** du jeton |
| **Modifier le plafond** | Ajuster l'offre maximale d'un jeton | Seul le **créateur** du jeton |
| **Transférer** | Envoyer des jetons que l'on détient à une autre adresse | **N'importe qui** ayant un solde |

En résumé : seul un validateur peut *créer* un jeton, et seul ce créateur peut *frapper*, *brûler* ou *modifier le plafond* de son propre jeton — mais n'importe qui détient une partie d'un jeton peut le *transférer*.

### Les frais des jetons

Chaque action sur un jeton paie ses **frais en pièce native** (jamais dans le jeton lui-même). Les frais sont :

- **Créer** un jeton coûte **5** pièces.
- **Frapper, brûler, modifier le plafond ou transférer** un jeton coûte **0,01** pièce chacun.

Votre portefeuille vous affiche toujours le frais exact avant que vous confirmiez une action.

### Les jetons dans votre portefeuille

Votre portefeuille a un onglet **Jetons**. Vous y voyez tous vos soldes au même endroit — votre pièce native *et* chaque jeton que vous détenez — avec un formulaire simple où vous choisissez une action (comme Transférer) et remplissez les détails. Après confirmation d'une action, le portefeuille **se rafraîchit de lui-même** dès que la transaction est confirmée sur le réseau, généralement un ou deux blocs plus tard : vos nouveaux soldes apparaissent donc sans que vous ayez rien à faire.

## Exécuter un validateur

Janzeer est maintenu en fonctionnement par des participants appelés **validateurs**. Ce sont des ordinateurs (tenus par des personnes ou des organisations) qui produisent des blocs à tour de rôle et confirment les transactions de tout le monde. Il n'y a pas de vote, pas de délégation et pas de staking : vous ne pouvez pas « prêter » vos pièces à un validateur pour toucher une part de ses récompenses. Les récompenses rémunèrent le *travail* d'exécuter le réseau, et elles vont **à 100 % au validateur qui a produit le bloc**. Si vous détenez simplement des pièces, vous n'avez jamais à penser aux validateurs — cette section ne concerne que les détenteurs qui veulent en exécuter un.

### Comment devenir validateur

Devenir validateur est **sans permission** — personne n'a à vous approuver et il n'y a pas d'élection à gagner. Il vous faut deux choses :

1. **Exécuter un nœud Janzeer.** C'est le logiciel qui produit et valide les blocs. L'installer est une tâche technique ; voir le Guide de l'opérateur pour les instructions complètes.
2. **L'inscrire** en envoyant une **transaction d'inscription** (une transaction « validator ») depuis votre portefeuille. L'inscription seule vous admet — il n'y a pas de votes à collecter.

L'inscription a un coût précis :

- Des **frais de 3** pièces (le frais fixe d'une transaction d'inscription).
- Un **dépôt de 2 000** pièces qui va à la trésorerie du réseau et qui est **non remboursable**. Ce dépôt est ce qui garde l'ensemble des validateurs honnête et difficile à inonder de fausses identités — c'est le prix d'une place, pas une mise que l'on récupère.

Assurez-vous de comprendre que les 2 000 de dépôt sont **définitivement perdus** dès l'instant où vous vous inscrivez. Ils ne vous sont pas rendus quand vous cessez de valider.

### Comment vous gagnez en tant que validateur

Quand c'est au tour de votre validateur et qu'il produit un bloc, le portefeuille de votre validateur reçoit la récompense de ce bloc en totalité, plus une part des frais des transactions contenues dans ce bloc. Aucune commission à partager, aucun délégataire à payer — le validateur producteur garde tout. Vous gagnez en faisant le travail qui maintient la chaîne vivante, non en verrouillant des pièces.

### Se retirer (exit)

Si vous voulez cesser de valider, vous envoyez une **transaction de sortie** pour retirer votre validateur proprement. Il est retiré de la file active au prochain changement prévu, et cesse donc net d'être attribué à des tours. Quitter coûte le frais minimal habituel de **0,01**. Notez-le encore : la sortie ne rend **pas** vos 2 000 de dépôt — c'est non remboursable par conception.

> En termes simples : exécuter un validateur est un métier, pas un produit de placement. Vous avancez un dépôt non remboursable, vous tenez du matériel fiable, et vous êtes payé pour les blocs que vous produisez. Il n'y a aucun moyen de gagner simplement en détenant ou en « déléguant » des pièces.

## Frais et limites en un coup d'œil

| Élément | Valeur | Sens simple |
|---|---|---|
| Offre maximale de pièces | **100 000 000** | Le total qui existera un jour ; jamais augmenté. |
| Montant minimal à envoyer | **0,1** | Le plus petit transfert ordinaire (un montant inférieur est accepté si vous joignez un memo). |
| Frais minimal | **0,01** | Le plus petit frais possible sur une transaction. |
| Frais d'inscription d'un validateur | **3** | Le frais pour inscrire un nœud comme validateur. |
| Dépôt du validateur | **2 000** | Versé à la trésorerie à l'inscription ; **non remboursable**. |
| Frais de création d'un jeton | **5** | Le frais pour créer un nouveau jeton (validateurs uniquement) ; payé en pièce native. |
| Frais d'une action sur jeton (frapper/brûler/modifier le plafond/transférer) | **0,01** | Le frais de toute autre action sur un jeton ; payé en pièce native. |
| Memo facultatif (note) | jusqu'à **256 octets** | Une note brève que vous pouvez joindre à un transfert. |

Un **memo** est une note brève facultative (jusqu'à 256 octets — environ 256 caractères) que vous pouvez joindre à un transfert, par exemple une référence ou un mot de remerciement. Elle est entièrement facultative.

## Sécurité et prudence

Être sa propre banque est puissant, mais cela veut dire que la sécurité tient entre vos mains. Quelques règles vous protégeront :

- **Gardez votre phrase de récupération avant tout le reste.** Ces 12 mots, c'est le contrôle total de vos pièces. Gardez-les hors ligne, sur papier, dans un endroit sûr. Ne les mettez jamais dans une capture d'écran, un e-mail, une note dans le nuagique ou une conversation.
- **Le réseau ne peut pas récupérer votre phrase.** Il n'y a pas de « mot de passe oublié » pour la phrase. Si elle est perdue avec votre appareil, les pièces sont irrécupérables. Sauvegardez-la avant d'y mettre de la valeur réelle.
- **Personne de légitime ne vous demandera votre phrase.** Ni l'assistance, ni un « airdrop », ni un tirage au sort, ni une « vérification » de portefeuille. Quiconque la demande veut vous voler. Éloignez-vous.
- **Vérifiez les adresses avant d'envoyer.** Les transactions sont définitives et irréversibles. Collez, puis vérifiez le premier et le dernier caractère ; scannez un code QR quand vous le pouvez.
- **Utilisez un mot de passe de portefeuille solide** et gardez votre appareil et l'application à jour.
- **Rappelez-vous que le portefeuille est non custodiaire :** le réseau vérifie que vous avez signé une transaction, mais il ne détient jamais vos clés. Ce sont vos choix de sécurité qui vous protègent.

## Questions fréquentes

**« L'horodatage de la transaction est dans le futur » — qu'est-ce que cela veut dire ?** L'horloge de votre téléphone ou de votre ordinateur est fausse. Chaque transaction porte l'heure à laquelle elle a été signée, et le réseau n'accepte que des heures proches de l'heure réelle (jusqu'à une minute à l'avance, jusqu'à six heures de retard). Activez la date et l'heure automatiques sur votre appareil, puis renvoyez la transaction. Les six heures ne sont qu'une marge de sécurité pour une transaction qui attend dans la file ; une transaction ordinaire se confirme en bien moins d'une minute.

**L'offre de pièces est-elle vraiment fixe ?**
Oui. L'offre maximale est de **100 000 000** pièces et aucune pièce nouvelle n'est jamais frappée. Les récompenses de bloc sont payées depuis une trésorerie pré-alimentée mise de côté au lancement du réseau — elles sont *déplacées*, pas créées. Le total ne grandit donc jamais.

**Le réseau peut-il geler ou saisir mes pièces ?**
Non. Janzeer est non custodiaire : vos clés ne vivent que sur votre appareil. Le réseau peut vérifier vos transactions, mais pas les déplacer, les geler ni prendre vos pièces. Aucune autorité centrale n'a ce pouvoir — c'est précisément pourquoi protéger votre propre phrase de récupération compte tant.

**Que se passe-t-il si je perds ma phrase de récupération ?**
Si votre portefeuille est encore ouvert et fonctionnel sur votre appareil, restaurez l'accès sur un appareil neuf en notant la phrase dès maintenant, tant que vous le pouvez. Si la phrase est perdue *et* que vous perdez l'accès à l'appareil, personne ne peut récupérer les pièces. Gardez toujours une sauvegarde hors ligne et sûre des 12 mots.

**Qu'est-ce qu'un validateur ?**
Un validateur est un participant dont l'ordinateur aide à faire tourner le réseau en produisant des blocs à tour de rôle. N'importe qui peut en devenir un en exécutant un nœud et en l'inscrivant ; il n'y a ni élection ni approbation. Le validateur qui produit un bloc garde 100 % de la récompense de ce bloc.

**Puis-je gagner en déléguant ou en stakant mes pièces ?**
Non. Janzeer n'a ni délégation, ni staking, ni vote. Il n'y a aucun moyen de prêter vos pièces à un validateur contre une part de ses récompenses, et il n'y a pas de récompenses à « réclamer ». Le seul moyen de gagner des récompenses de réseau est d'exécuter vous-même un validateur (voir « Exécuter un validateur »), ce qui exige un nœud et un dépôt non remboursable de 2 000.

**Combien de temps faut-il attendre pour que mon paiement soit définitif ?**
Janzeer a une finalité en un seul bloc. Dès que votre transaction est incluse dans un bloc auquel le réseau s'accorde, elle est définitive et irréversible — inutile d'attendre des confirmations supplémentaires.

**Pourquoi ne puis-je pas simplement réinitialiser mon mot de passe si j'oublie la phrase ?**
Votre mot de passe ne déverrouille le portefeuille que sur l'appareil où vous l'avez défini. La phrase de récupération est la véritable clé maîtresse. Un mot de passe oublié ne se contourne *que* en restaurant depuis la phrase dans un portefeuille neuf — c'est pourquoi la phrase est ce qu'il ne faut surtout pas perdre.

**Puis-je créer mon propre jeton ?**
Seulement si vous exécutez un validateur. Créer un jeton exige d'être un opérateur de nœud inscrit, et coûte des frais de **5** pièces. Mais vous n'avez pas besoin d'être validateur pour *utiliser* des jetons — n'importe qui peut recevoir et envoyer les jetons qu'il détient. Un jeton a sa propre offre distincte et n'affecte jamais l'offre fixe des pièces natives.

**Est-ce sûr de donner mon adresse ?**
Oui. Votre adresse (`0x...`) ne permet aux autres que de vous envoyer des pièces. Elle ne peut jamais servir à dépenser vos pièces ni à accéder à votre portefeuille.

---

État du document : version 1.0. Ce guide correspond à la version 0.1.16 du nœud Janzeer. Les détails exacts, au niveau des octets et du protocole, se trouvent dans le Yellow Paper.