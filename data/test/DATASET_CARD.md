# Fiche du jeu de données : Kabyle LLM Benchmark (jeu de test)

> Mise à jour à chaque nouvelle version du jeu (voir `MANIFEST.json`).

## Résumé

Jeu de test destiné à évaluer la maîtrise du kabyle (taqbaylit, ISO 639-3 `kab`) par les modèles de langage. Il couvre six catégories : traduction français → kabyle, traduction kabyle → français, compréhension, culture, écriture (latin et tifinagh) et conversation.

## Auteurs et provenance

- Toutes les références en kabyle, les textes de compréhension et les consignes rédigées en kabyle sont écrits par [@hasdaouiryma16-cmd](https://github.com/hasdaouiryma16-cmd), locutrice native.
- **Aucun texte kabyle n'est généré par IA.** Les consignes en français du mode guidé sont listées dans `data/prompts/guided_fr.yaml`.
- Le champ `source` de chaque test indique son origine (`author`, `guided:<id>`…).

## Contenu et format

- `kab-bench.v1.jsonl` : partie publique, une ligne JSON par test, UTF-8, Unicode NFC.
- Partie privée (≈ 20 %) : non publiée, pour une évaluation à l'abri de la contamination.
- Le schéma complet est dans [`docs/testset-format.md`](../../docs/testset-format.md).
- `MANIFEST.json` contient la version, les empreintes SHA-256 (partie publique, partie privée, tests évalués), le nombre de tests par catégorie et la chaîne canari.

## Usage prévu

- **Évaluation uniquement** de modèles de langage sur le kabyle.
- **Interdit :** utiliser ce jeu pour l'entraînement, le réglage fin, le few-shot ou la constitution d'index RAG d'un modèle évalué ensuite sur ce même jeu.
- La chaîne canari du manifeste permet de détecter une contamination.

## Licence

[CC BY 4.0](../../LICENSE-DATA.md) : réutilisation libre avec attribution.

## Limites connues

- **Une seule annotatrice** : la variation dialectale et orthographique du kabyle n'est que partiellement couverte. Plusieurs références par test atténuent ce biais.
- **Variation régionale** : le kabyle varie d'une région à l'autre de la Kabylie (vocabulaire, tournures, prononciation). L'autrice a accepté autant que possible les formes des différentes régions, mais ne connaît pas forcément toutes les variantes ; une réponse correcte dans un autre parler a pu être sous-notée.
- **Taille modeste** : adaptée à une évaluation comparative, pas à des conclusions statistiques fines.
- **Thèmes du quotidien surreprésentés** par construction du mode guidé.

## Versions

- **1.0.5** : correction par l'autrice de l'orthographe « 3 » → « ɛ » dans le texte de compréhension de `comp-0001` (« ɛeddaɣ ») et dans la réponse de référence de `tr-fr-kab-0023` (« leɛmer-is »), et remplacement d'une lettre grecque « ε » par le « ɛ » kabyle dans la référence de `tr-fr-kab-0003` (« leɛnaya-k »). Les notes humaines ne sont pas modifiées ; les scores chrF++ déjà publiés pour ces deux références ont été calculés avec l'ancienne écriture.
- **1.0.4** : correction par l'autrice d'une faute de frappe dans l'énoncé et le texte source du test public `tr-kab-fr-0002` (« Hemlaɣkem aṭas » au lieu de « aaṭs »). La réponse de référence et les tests privés ne changent pas. Tous les runs ont été faits avec l'ancien énoncé ; les notes n'ont pas été modifiées.
- **1.0.3** : correction par l'autrice de la réponse de référence du test public `tr-fr-kab-0022` (« Tesɛa taddart meyya n yixxamen » au lieu de « meyyan ixxamen »). Les énoncés et les tests privés ne changent pas. Les notes humaines ne sont pas modifiées ; les scores chrF++ déjà publiés pour ce test ont été calculés avec l'ancienne référence.
- **1.0.2** : correction par l'autrice d'une faute de frappe (une lettre manquante) dans l'énoncé de deux tests publics, `conv-0001` et `conv-0004`. Les réponses de référence et les tests privés ne changent pas. Tous les runs Qwen et Gemini antérieurs ont été faits sur la version 1.0.1 ; la consigne de notation pour ces deux tests était de ne pas pénaliser les modèles pour la faute de l'énoncé.
- **1.0.1** : version utilisée pour les runs de la phase 1 et de la phase 2.

## Citation

Voir [`CITATION.cff`](../../CITATION.cff).
