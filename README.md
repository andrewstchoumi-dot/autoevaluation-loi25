# Trousse conformité Loi 25

**Des outils gratuits et open source pour aider les PME du Québec à se conformer à la Loi 25 et à améliorer leur maturité en cybersécurité.**

| Outil | À quoi il sert | Adresse |
|---|---|---|
| Page d'accueil | Présentation de la trousse | `/` |
| Conformité Loi 25 | Mesurer sa conformité et obtenir ses priorités | `/loi25/` |
| Registre des incidents de confidentialité | Consigner chaque incident comme l'exige l'art. 3.8, avec aide à l'évaluation du risque de préjudice sérieux | `/registre/` |
| Contrôles cyber de base | Mesurer sa maturité en cybersécurité selon les 13 contrôles de base du Centre canadien pour la cybersécurité | `/cyber/` |
| Réponse aux incidents | Bâtir son plan d'intervention (PDF à imprimer) et animer des exercices sur table avec compte rendu | `/reponse/` |
| Évaluation des fournisseurs | Évaluer le risque de chaque fournisseur, préparer les clauses contractuelles et envoyer un questionnaire de sécurité | `/fournisseurs/` |
| EFVP guidée | Réaliser une évaluation des facteurs relatifs à la vie privée pas à pas, avec registre des risques et rapport PDF | `/efvp/` |
| Politique IA générative | Générer une politique d'usage de l'IA générative (outils approuvés, niveaux de données, Loi 25) avec attestation à signer | `/ia/` |

Les sept outils se répondent : les fournisseurs évalués alimentent l'EFVP et la politique IA, les incidents renvoient au registre, et les autoévaluations pointent vers les outils qui corrigent les écarts.

## Autoévaluation Loi 25

Une vingtaine de questions sur les obligations de la *Loi sur la protection des renseignements personnels dans le secteur privé* (LPRPSP), telle que modifiée par la Loi 25. À la fin, l'outil donne :

- un score global et un score par section ;
- la liste des écarts, classés par priorité, avec l'action à faire pour chacun ;
- un rapport PDF à télécharger, au nom de l'organisation.

Les réponses restent dans le navigateur de la personne. **Aucune donnée n'est collectée ni envoyée.**

> ⚠️ Outil d'information. Il ne remplace ni une analyse complète ni un avis juridique.

### Ce qui est couvert

| Section | Exemples d'obligations |
|---|---|
| Gouvernance | Responsable de la protection des RP (art. 3.1), politiques de gouvernance (art. 3.2) |
| Transparence et consentement | Politique de confidentialité (art. 8.2), consentement (art. 14), confidentialité par défaut (art. 8.1, 9.1) |
| EFVP et fournisseurs | EFVP (art. 3.3), communications hors Québec (art. 17), contrats avec les mandataires (art. 18.3) |
| Sécurité et incidents | Mesures de sécurité (art. 10), incidents de confidentialité et registre (art. 3.5 à 3.8) |
| Cycle de vie et droits | Conservation et destruction (art. 23), accès et portabilité (art. 27), décisions automatisées (art. 12.1), biométrie |

Les questions et les recommandations se trouvent dans [`data/questions.json`](data/questions.json). On peut les améliorer sans toucher au code.

## Registre des incidents de confidentialité

Toute entreprise doit consigner **chaque** incident touchant des renseignements personnels, même sans risque de préjudice sérieux (LPRPSP, art. 3.8), et conserver chaque inscription cinq ans. Le registre :

- couvre les huit éléments exigés par le Règlement sur les incidents de confidentialité, et signale ceux qui manquent ;
- guide l'évaluation du risque de préjudice sérieux selon les trois facteurs de l'art. 3.7 (sensibilité, conséquences, probabilité) ;
- rappelle les avis à transmettre à la CAI et aux personnes concernées ;
- calcule la date de fin de conservation ;
- exporte une sauvegarde (JSON) et un fichier CSV pour Excel ou une remise à la CAI.

Les données restent dans le navigateur. **Exportez une sauvegarde régulièrement** : vider le navigateur effacerait le registre.

## Contrôles cyber de base

Une trentaine de questions fondées sur les *Contrôles de cybersécurité de base pour les petites et moyennes organisations* du Centre canadien pour la cybersécurité (v1.2), qui servent aussi de fondement à la certification CyberSécuritaire Canada. Chaque question renvoie à son contrôle (BC.1 à BC.13). Score par domaine, priorités et rapport PDF, comme pour l'autoévaluation Loi 25.

Outil indépendant, non affilié au Centre canadien pour la cybersécurité. Les questions sont dans [`data/controles-cyber.json`](data/controles-cyber.json).

## Réponse aux incidents

Deux volets, en lien avec le contrôle de base BC.1 :

- **Plan d'intervention** : un formulaire guidé (équipe, contacts externes, systèmes essentiels, sauvegardes, décisions réservées) qui produit un plan PDF à imprimer : premiers réflexes, niveaux de gravité, étapes de l'intervention, cinq fiches de scénario, obligations de la Loi 25 et journal d'incident.
- **Exercices sur table** : trois scénarios prêts à animer (rançongiciel, fraude au président, fuite de renseignements personnels), avec notes de l'animateur, bilan, actions d'amélioration et compte rendu PDF.

## Évaluation des fournisseurs

Un registre de vos fournisseurs (logiciels en ligne, infonuagique, TI externalisée, outils d'IA) avec, pour chacun :

- un **risque inhérent** calculé selon les données confiées et la dépendance de vos activités, qui fixe la fréquence de révision (12, 24 ou 36 mois) ;
- une **évaluation adaptée** : les questions Loi 25 n'apparaissent que si le fournisseur reçoit des renseignements personnels, l'EFVP de l'art. 17 seulement s'ils sont hébergés hors Québec, et le volet IA seulement pour les outils d'IA ;
- une **recommandation** (accepter, accepter sous conditions, remplacer) et les **clauses à prévoir au contrat** selon les écarts ;
- deux PDF : le **rapport d'évaluation** et le **questionnaire de sécurité** à envoyer au fournisseur.

## EFVP guidée

Une évaluation des facteurs relatifs à la vie privée (LPRPSP, art. 3.3 et 17) en huit ou neuf étapes : projet, renseignements visés, flux et hébergement, collecte et consentement, nécessité et conservation, sécurité et droits, intelligence artificielle (si le projet en utilise), risques, avis et décision.

- Les fournisseurs évalués dans l'outil Fournisseurs peuvent être reliés au projet.
- L'analyse de l'art. 17 apparaît dès qu'une communication hors Québec est prévue.
- Les écarts se transforment en un clic en registre de risques (probabilité, gravité, mesure, responsable, niveau résiduel).
- Le rapport PDF reprend toute l'analyse, l'avis du responsable et la décision.

## Politique d'usage de l'IA générative

Un générateur de politique : approche (outils approuvés seulement, usage avec règles, ou interdiction), liste des outils approuvés avec le niveau de données permis pour chacun (publiques, internes, confidentielles, renseignements personnels), usages permis et interdits, obligations de la Loi 25 (art. 3.3, 8.1, 12, 12.1, 17), processus d'ajout d'un outil et signalement des incidents.

- Les outils d'IA évalués dans l'outil Fournisseurs peuvent être importés.
- L'aperçu se met à jour à chaque choix.
- Export en PDF, avec une attestation de lecture à faire signer, ou en texte à coller dans Word ou Google Docs.

## Utiliser les outils

**En ligne :** activez GitHub Pages sur ce dépôt (voir plus bas), puis ouvrez l'adresse fournie.

**Sur votre ordinateur :** la page charge le fichier de questions, elle ne fonctionne donc pas si on double-clique simplement sur `index.html`. Lancez plutôt un petit serveur local dans le dossier :

```bash
python3 -m http.server 8000
```

puis ouvrez <http://localhost:8000>.

## Publier avec GitHub Pages

1. Dans le dépôt, allez dans **Settings → Pages**.
2. Sous **Source**, choisissez **Deploy from a branch**.
3. Choisissez la branche `main` et le dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, l'adresse du site s'affiche en haut de la page.

## Contribuer

Les contributions sont les bienvenues, surtout de la part de professionnels de la conformité, de la vie privée et du droit : correction d'un article, question manquante, recommandation plus claire. Voir [CONTRIBUTING.md](CONTRIBUTING.md).

## Feuille de route

- [ ] Version anglaise
- [ ] Profils par taille d'entreprise (travailleur autonome, PME, entreprise de 100 employés et plus)
- [ ] Rapport téléchargeable en PDF
- [ ] Gabarits liés à chaque écart : politique de confidentialité, politique de gouvernance
- [x] Registre des incidents et EFVP guidée
- [ ] Module pour les organismes publics (Loi sur l'accès)
- [x] Autoévaluation des contrôles de base du Centre canadien pour la cybersécurité

## Références

- [LPRPSP sur LégisQuébec](https://www.legisquebec.gouv.qc.ca/fr/document/lc/P-39.1)
- [Commission d'accès à l'information du Québec](https://www.cai.gouv.qc.ca/)

## Licences

- **Code** (HTML, CSS, JavaScript) : [MIT](LICENSE)
- **Contenu** (questions, recommandations, textes) : [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CONTENU.md)

Vous pouvez réutiliser et adapter le contenu, y compris à des fins commerciales, à condition de citer la source.
