# Contribuer

Merci de votre intérêt ! Pas besoin de savoir programmer : la majorité des améliorations utiles portent sur le contenu.

## Signaler une erreur ou proposer une idée

Ouvrez une **issue** (onglet *Issues* → *New issue*) et choisissez le modèle qui convient. Précisez si possible l'article de loi, la ligne directrice de la CAI ou la source sur laquelle vous vous appuyez.

## Modifier une question

Les questions se trouvent dans deux fichiers : [`data/questions.json`](data/questions.json) pour la Loi 25 et [`data/controles-cyber.json`](data/controles-cyber.json) pour les contrôles cyber de base. Chaque question a cette forme :

```json
{
  "id": "g1",
  "poids": 3,
  "article": "art. 3.1",
  "question": "Le texte de la question, formulé pour qu'on puisse répondre oui ou non.",
  "action": "Ce que l'entreprise doit faire si elle répond non.",
  "sans_objet_possible": true
}
```

| Champ | Rôle |
|---|---|
| `id` | Identifiant unique et stable. Ne le changez pas : il sert à retrouver les réponses enregistrées. |
| `poids` | Importance de 1 à 3. Le 3 est réservé aux obligations dont le manquement expose le plus l'entreprise. |
| `article` | Référence à la LPRPSP (ou à une autre loi, en le précisant), au contrôle de base (BC.1 à BC.13), ou « bonne pratique ». |
| `question` | Une seule obligation par question, en langage simple. |
| `action` | Une action concrète, qui commence par un verbe. |
| `sans_objet_possible` | Facultatif. Ajoute la réponse « Sans objet » quand l'obligation ne vise pas toutes les entreprises. |

Pour modifier le fichier directement sur GitHub : ouvrez-le, cliquez sur le crayon ✏️, faites vos changements, puis proposez-les (*Propose changes*). GitHub crée une *pull request* que l'équipe pourra relire.

## Règles de contenu

- Citer l'article pour chaque obligation légale.
- Distinguer la loi, les règlements, les lignes directrices de la CAI et les bonnes pratiques.
- Écrire en français clair, sans jargon, pour un dirigeant de PME.
- Ne jamais présenter le contenu comme un avis juridique.
