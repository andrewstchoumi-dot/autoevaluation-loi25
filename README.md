# Autoévaluation Loi 25

**Un outil gratuit et open source pour aider les PME du Québec à mesurer leur conformité à la Loi 25.**

Une vingtaine de questions sur les obligations de la *Loi sur la protection des renseignements personnels dans le secteur privé* (LPRPSP), telle que modifiée par la Loi 25. À la fin, l'outil donne :

- un score global et un score par section ;
- la liste des écarts, classés par priorité, avec l'action à faire pour chacun ;
- un rapport à copier dans un courriel ou un document.

Les réponses restent dans le navigateur de la personne. **Aucune donnée n'est collectée ni envoyée.**

> ⚠️ Outil d'information. Il ne remplace ni une analyse complète ni un avis juridique.

## Ce qui est couvert

| Section | Exemples d'obligations |
|---|---|
| Gouvernance | Responsable de la protection des RP (art. 3.1), politiques de gouvernance (art. 3.2) |
| Transparence et consentement | Politique de confidentialité (art. 8.2), consentement (art. 14), confidentialité par défaut (art. 8.1, 9.1) |
| EFVP et fournisseurs | EFVP (art. 3.3), communications hors Québec (art. 17), contrats avec les mandataires (art. 18.3) |
| Sécurité et incidents | Mesures de sécurité (art. 10), incidents de confidentialité et registre (art. 3.5 à 3.8) |
| Cycle de vie et droits | Conservation et destruction (art. 23), accès et portabilité (art. 27), décisions automatisées (art. 12.1), biométrie |

Les questions et les recommandations se trouvent dans [`data/questions.json`](data/questions.json). On peut les améliorer sans toucher au code.

## Utiliser l'outil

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
- [ ] Gabarits liés à chaque écart : politique de confidentialité, registre des incidents, EFVP
- [ ] Module pour les organismes publics (Loi sur l'accès)
- [ ] Correspondance avec les contrôles de base du Centre canadien pour la cybersécurité

## Références

- [LPRPSP sur LégisQuébec](https://www.legisquebec.gouv.qc.ca/fr/document/lc/P-39.1)
- [Commission d'accès à l'information du Québec](https://www.cai.gouv.qc.ca/)

## Licences

- **Code** (HTML, CSS, JavaScript) : [MIT](LICENSE)
- **Contenu** (questions, recommandations, textes) : [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CONTENU.md)

Vous pouvez réutiliser et adapter le contenu, y compris à des fins commerciales, à condition de citer la source.
