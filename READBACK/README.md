# READBACK : détecteur d'erreurs de collationnement avec Transformers

Votre système entend une clairance du contrôleur et le collationnement du pilote, puis déclenche une alerte quand le
collationnement est faux ou incomplet.

**Sujet complet : [Sujet_READBACK.pdf](Sujet_READBACK.pdf)**

Le jeu de base fourni est dans [`data/`](data) : `train.jsonl`, `val.jsonl`, `test.jsonl` et un
[README](data/README.md) qui donne les effectifs, la construction des paires et l'empreinte SHA-256 du test.

Le script [`whisper/whisper_readback.py`](whisper) transcrit vos enregistrements et la parole de la démo avec le même
modèle et les mêmes réglages que le jeu de base. Son [README](whisper/README.md) explique comment l'utiliser.

## Organisation

- Groupes de 3.
- Rendu au plus tard le **dimanche 10 janvier 2027 à 23 h 59**.
- Déposez tout sur un dépôt GitHub ou dans un dossier Google Drive, puis donnez-y accès à l'enseignant.

## Le projet en 10 slides

Le résumé du sujet en images. Les slides en PDF : [Presentation_READBACK.pdf](Presentation_READBACK.pdf).

![READBACK : détecter les erreurs de collationnement](slides/slide_01.png)

**Le sujet.** Le pilote répète la clairance du contrôleur. Votre système dit si ce collationnement est CORRECT,
INCOMPLET ou ERREUR, et quels éléments posent problème.

![Le pilote répète, le système vérifie](slides/slide_02.png)

**Le système.** En direct, Whisper transcrit chaque tour de parole, l'appariement relie le collationnement à sa
clairance, puis le cross-encodeur décide.

![La chaîne en temps réel](slides/slide_03.png)

**Le modèle.** roberta-base lit la clairance et le collationnement dans une seule séquence. Une tête donne le
statut, l'autre les éléments en défaut.

![Un encodeur, deux têtes](slides/slide_04.png)

**Le jeu de base.** 2 085 paires réelles tirées d'UWB-ATCC, avec transcriptions de référence, transcriptions
Whisper et labels. Le test est fermé.

![Le jeu de base fourni](slides/slide_05.png)

**Vos données.** Vous fabriquez des erreurs dans train et val, et vous enregistrez 150 à 300 paires avec vos voix,
qui ne servent jamais à l'entraînement.

![Ce que vous ajoutez](slides/slide_06.png)

**L'évaluation.** Deux baselines et votre cross-encodeur, sur trois jeux de test. Les deux chiffres clés : le rappel
ERREUR et les fausses alarmes pour 100 collationnements corrects.

![Trois modèles, trois jeux de test](slides/slide_07.png)

**La démo.** De bout en bout depuis le micro, filmée sur quatre scénarios avec des voix jamais vues.

![Une alerte en direct](slides/slide_08.png)

**Le rendu.** D1 à D5 sur GitHub ou Google Drive pour le 10 janvier 2027 à 23 h 59, puis une soutenance de
10 minutes de présentation et 10 minutes de questions.

![Ce que vous rendez](slides/slide_09.png)

**Pour commencer.** Tout est dans ce dossier : le sujet, les données et le script Whisper.

![Tout est dans le dépôt](slides/slide_10.png)

## Licence

Les paires viennent du corpus UWB-ATCC, sous licence CC BY-NC-SA 4.0 : usage non commercial, citation du corpus et
partage dans les mêmes conditions.
