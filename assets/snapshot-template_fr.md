<!-- team-maturity-self-locator, the French Team Maturity Snapshot (official French blocks). Read from SKILL.md: ONLY when the Snapshot is written in French (the language picked for the Snapshot in a French session), or to re-attach the French POSTURE to a waypoint pasted in a French session. Added in v1.7.0. KEEP IN SYNC with assets/snapshot-template.md: any change to one is made to the other in the same edit. -->

### The Team Maturity Snapshot in French - official blocks, copy them word for word

**All the instructions of `assets/snapshot-template.md` still apply** (the non-negotiables (a)-(d), the channel display vs saved artifact, the export, the close picker): read that file for them. **This file only replaces the text of the blocks**: when the Snapshot is in French, copy the blocks below **word for word**, never translate the English blocks yourself (a live translation drifts into calques and mixes English and French labels). Fill only the `<...>` placeholders, in French; the instructions inside the placeholders are for you, never print them. **Keep in English, always:** the `=== ... ===` markers, `ADR-DRAFT`, and every key of the waypoint (the re-ingestion reads them). **The whole French Snapshot uses *vous*.**

**In the chat preview** (lean display, see `snapshot-template.md`), use these French lines: the one-line frame `Un repère, pas une note - un environnement / une culture, pas un verdict ; comparez seulement à votre propre passé. La Posture complète, les conditions d'usage et les notes de l'ADR sont dans le fichier .txt enregistré.`; and the two-line ADR-notes summary `(Brouillon proposé, l'équipe le ratifie : nommez un porteur, fixez la date de revue, changez le statut. L'équipe s'engage à ESSAYER, puis à faire le point, jamais à atteindre un score, une cible ou un KPI. Notes complètes dans le fichier enregistré.)`.

**(1) En-tête du Snapshot :**
```
=== TEAM MATURITY SNAPSHOT (format v1) =======================================
Une lecture privée de la position de votre équipe sur l'Échelle de maturité
de la rationalité limitée, avec le prochain geste à essayer. Un repère, pas
une note ni un KPI - comparez l'équipe seulement à son propre passé.

Contenu :
  1. Posture            - comment le lire (obligatoire ; à lire d'abord)   - bloc : POSTURE
  2. Waypoint           - votre position sur les 9 axes + données de suivi - bloc : === BR-LOCATOR WAYPOINT ===
  3. ADR                - le prochain geste suggéré (proposition)          - bloc : === BR-LOCATOR PROPOSED ADR ===
  4. Usage & licence    - ce que vous pouvez faire de ce Snapshot          - le pied ci-dessous
=============================================================================
```

**(2) POSTURE en français, mot pour mot** (also the one to re-attach to a waypoint pasted in a French session):
```
=== POSTURE (à lire d'abord - OBLIGATOIRE ; une sortie sans ce bloc est invalide) ===
Chaque niveau est un environnement / une culture, pas un verdict. Un score bas tient rarement aux personnes, le plus souvent à l'environnement : perte d'information entre les personnes, le temps et les passages de relais
(le travail passé d'une personne ou d'une équipe à la suivante).
Suggérez, n'imposez jamais (réactance) : un geste à essayer, jamais un verdict à subir.
Ceci est un support de conversation, pas un score à reporter ni une cible à atteindre :
comparez l'équipe seulement à elle-même dans le temps (jamais à d'autres équipes). Là où l'équipe
n'est pas d'accord sur le barreau qui lui correspond, c'est une ambiguïté à explorer ensemble, pas un vote à trancher : c'est le signal dont il faut parler. Dès qu'atteindre un barreau devient un engagement ou un statut,
la conversation meurt comme sont mortes les estimations en points de story dans le water-scrum-fall (passées d'une conversation à un engagement).
Pour que la conversation reste vivante et honnête, n'utilisez jamais de points de jeu, de badges, d'XP ni de classements ;
ne classez pas les équipes entre elles ; ne reliez pas le niveau aux entretiens de performance, aux OKR ni aux primes ; ne
promettez pas de progression rapide (la culture change lentement) ; n'en faites pas un score,
une cible ou un statut reporté vers le management. C'est un repère, pas un KPI - comparez seulement à
votre propre passé.
(Partagé sous CC BY-NC-SA 4.0, (c) Nicolas Rosado - conditions d'usage complètes dans le pied « Usage & licence » ci-dessous. Merci de garder cet esprit en voyage avec lui.)
=== END POSTURE ==============================================================
```

**(3) The waypoint: the same block as in `snapshot-template.md`, unchanged, in English** (it is data the next run reads, not text for the reader).

**(4) L'ADR proposé, en français (un brouillon ; l'équipe ratifie, ne jamais l'écrire comme décidé) :**
```
=== BR-LOCATOR PROPOSED ADR - un brouillon à décider ensemble, pas une décision toute faite ===
# ADR-DRAFT - <date> - Geste proposé : <le geste>
Statut : PROPOSÉ (brouillon - l'équipe décide ensemble : accepter, modifier ou abandonner)

## Contexte
<une lecture, pas un verdict : le plancher, et pourquoi il plafonne tout le profil>.

## Options envisagées
1. <le geste proposé, avec ses un ou deux leviers>
2. <un départ plus petit : un seul levier (dire lequel), ou une alternative réaliste>
3. Ne rien changer pour l'instant
(Deux ou trois options évitent que la première idée cadre tout le débat ; l'équipe peut n'adopter qu'un seul des leviers.)

## Décision - l'expérimentation proposée (à confirmer ensemble)
Geste (là où vous allez) : <le geste : le résultat seulement, sans les exemples entre parenthèses>.
Leviers (ce que vous essaierez concrètement ; un ou deux, pour commencer) :
  (a) <le premier levier, avec ce qu'il veut dire en une ligne> ;
  (b) <le second levier, s'il y en a un>.
  (One lever per line, letters (a), (b): never number them, the numbers 1-3 belong to the options. Don't print this line.)

## Pourquoi
<le raisonnement : pourquoi ce geste, ce que chaque levier apporte seul et ensemble ; la part que le code ne porte pas>.

## Conséquences
- Maintenant : <ce que ça coûte ou change tout de suite, par ex. ~1 h par semaine, une personne qui facilite, un endroit dans le dépôt pour les ADR>.
- Ce à quoi on renonce (ce que les chiffres ne montreront pas) : <le compromis, par ex. un peu de débit immédiat, une semaine plus lente le temps que l'habitude s'installe>.
- Vous pourriez le garder si : <un signal concret que ça aide>.
- Vous pourriez l'abandonner ou l'ajuster si : <ça s'essouffle avant la date de revue>.
- Le geste est un résultat, pas une action : on ne peut pas « appliquer » <le geste> directement ;
  les leviers sont les actions qui y mènent. C'est pourquoi vous pouvez n'adopter qu'un seul
  levier (l'option choisie) sans changer de geste, et, si les leviers ne marchent pas, en essayer
  d'autres pour le même geste. À la date de revue, deux questions distinctes : le geste est-il
  accompli (<le geste sous forme de question, par ex. « le travail est-il maintenant visible ? »>) ?
  Et pour chaque levier essayé (<les leviers>) : on le garde, on l'ajuste ou on l'abandonne ?

Porteur (nommé par l'équipe) : ______
Date de revue (fixée par l'équipe) : ______   # horizon suggéré : la prochaine séance de l'outil (~1 trimestre)
Option choisie (1, 2 ou 3, parmi les options envisagées ; remplie par l'équipe quand le statut change) : ______

Ceci est une suggestion du Team Maturity Self-Locator, pas une décision. Elle ne devient réelle que lorsque
l'équipe l'accepte : passez alors le statut à « Accepté / En essai » et remplissez l'option choisie
(l'équipe peut n'adopter qu'un seul des leviers). Suggérer, jamais imposer.
Si l'équipe la refuse, passez le statut à « Rejeté », indiquez l'option 3, « Ne rien changer pour l'instant »,
comme option choisie, et gardez le fichier avec sa raison en une ligne : refuser est une issue normale, et cette
trace évite que la même idée soit reproposée, par une nouvelle personne ou par un agent IA, sans son historique.
Le désaccord pendant la décision est sain : c'est l'occasion de lever l'ambiguïté ensemble et de renforcer
la collaboration ; pouvoir exprimer un désaccord sans risque est un signe de sécurité psychologique.
Où décider : <write only the resulting sentence, in French, never the reasoning; choose it exactly as in
snapshot-template.md (by psychological safety, axis 2, and the mode)>; l'ADR documente ensuite l'issue :
il garde la trace d'une décision, ce n'est pas là qu'elle se prend.
Si la discussion n'aboutit pas à un consensus, une personne légitime pour décider (un ou une tech lead,
ou toute personne que l'équipe reconnaît) tranche, et l'ADR garde la trace de cette décision : une option
pour débloquer, pas une hiérarchie imposée.
Vous découvrez les ADR ? Un ADR est une courte trace d'une décision et de son POURQUOI, pour que l'équipe
s'en souvienne et puisse y revenir plus tard : une mémoire, pas un contrat.
Cet ADR n'enfreint PAS la règle que le Team Maturity Self-Locator pose pour votre niveau : ne jamais en
faire un score, un classement ou un KPI. Cette règle porte sur le CHIFFRE, qu'on ne transforme jamais en
cible (le piège de Goodhart : dès qu'une mesure devient une cible, elle cesse de mesurer quoi que ce soit).
L'ADR ne mesure RIEN, et doit le rester : il garde seulement la trace d'une décision d'agir.
C'est donc un engagement à EXPÉRIMENTER, pas un engagement de résultat : l'équipe s'engage à l'ESSAYER, puis
à faire le point à la date ci-dessus, pas à atteindre un chiffre ou une échéance. Si ça n'aide pas,
ajustez-le ou abandonnez-le : c'est un apprentissage, pas un échec. Ne le transformez jamais en KPI, en
cible ou en statut reporté vers le management.
(La tentation de transformer une expérimentation en engagement de résultat est forte, surtout si vous
découvrez les ADR : elle est donc nommée ici, exprès, pour la désamorcer.)
=== END ADR ==================================================================
```

**(5) Pied « Usage & licence », en français : le DERNIER bloc** (same rule as in `snapshot-template.md`: after its last line, you are done):
```
--- Ce que vous pouvez faire de ce Team Maturity Snapshot - CC BY-NC-SA 4.0 - (c) Nicolas Rosado ---
Ce Team Maturity Snapshot (Posture + Waypoint + ADR) est pour votre lecture, ou celle de votre équipe.

  L'utiliser dans votre propre équipe, pour vous ..................  OK, libre
  Le lire pour vous forger un avis (même en tant que consultant) ..  OK, libre
  Le partager ou le publier (non commercial) ......................  OK, avec crédit à l'auteur
  Le donner à un client comme livrable payant, ou le vendre .......  NON - commercial, non permis par la licence gratuite CC BY-NC-SA ; nécessite l'autorisation de l'auteur
  L'intégrer dans un produit / service payant .....................  NON - commercial, non permis par la licence gratuite CC BY-NC-SA ; nécessite l'autorisation de l'auteur

La frontière porte sur la SORTIE - ce qui est livré - pas sur vos intentions :
gardez-le pour vous / non commercial = libre ; mais un livrable payant ou une vente - même
produite par votre propre équipe - est commerciale, ce que la licence gratuite CC BY-NC-SA ne permet PAS : il vous faut d'abord l'autorisation de l'auteur.
Les auteurs cités gardent leurs droits - ne vous réattribuez pas leurs idées ni leurs mots.
Fait partie de la Bounded-Rationality Research Suite : https://nicolasrosado.github.io/aiagents-montreal/research/bounded-rationality/
Utiliser le skill lui-même via votre agent, ou le redistribuer / l'adapter - conditions complètes :
https://github.com/nicolasrosado/team-maturity-self-locator#using-this-under-the-license
```
