# READBACK — jeu de base

Paires (clairance du contrôleur, collationnement du pilote) tirées du corpus UWB-ATCC, avec leurs transcriptions
de référence (humaines) et leurs transcriptions Whisper. Le sujet du projet décrit les champs (section 2.3),
les labels (sections 2.4 et 2.5) et les règles d'usage.

Fichiers : `train.jsonl`, `val.jsonl`, `test.jsonl` (une paire par ligne, UTF-8). Liens directs, par exemple
pour votre `get_base.py` :

```
https://raw.githubusercontent.com/ArtificialIntelligenceModules/Projet-DeepLearning-2026-2027/main/READBACK/data/train.jsonl
https://raw.githubusercontent.com/ArtificialIntelligenceModules/Projet-DeepLearning-2026-2027/main/READBACK/data/val.jsonl
https://raw.githubusercontent.com/ArtificialIntelligenceModules/Projet-DeepLearning-2026-2027/main/READBACK/data/test.jsonl
```

## Paires par split

| Split | Paires | Enregistrements | ACCU | APP | TWR |
|---|---|---|---|---|---|
| train | 1432 | 977 | 625 | 504 | 303 |
| val | 256 | 169 | 112 | 90 | 54 |
| test | 397 | 279 | 185 | 134 | 78 |
| total | 2085 | 1425 |  |  |  |

Le découpage est fait par enregistrement : deux paires d'un même enregistrement sont toujours dans le même split.
Ne le modifiez pas.

## Labels

| Split | CORRECT | INCOMPLET | ERREUR |
|---|---|---|---|
| train | 1275 | 145 | 12 |
| val | 228 | 27 | 1 |
| test | 238 | 41 | 118 |

| Élément en défaut | train | val | test |
|---|---|---|---|
| INDICATIF | 0 | 0 | 26 |
| NIVEAU | 39 | 8 | 51 |
| CAP | 23 | 6 | 17 |
| VITESSE | 11 | 2 | 7 |
| ROUTE | 24 | 3 | 5 |
| PISTE | 34 | 8 | 20 |
| TRANSPONDEUR | 8 | 0 | 5 |
| QNH | 4 | 1 | 0 |
| FRÉQUENCE | 23 | 3 | 31 |

Train et val : paires réelles, labels calculés automatiquement à partir des transcriptions de référence ;
quelques-uns peuvent être faux. Un cap répété sans le sens du virage donné par le contrôleur (« left »,
« right ») compte comme INCOMPLET (CAP).

Test : chaque paire a été relue une à une, et celles dont le label restait douteux
(référence coupée, ou contredite par ce que Whisper entend) ont été retirées.

INDICATIF n'apparaît pas dans train et val : une paire réelle y a toujours le même indicatif des deux côtés.
Vos erreurs simulées devront en fabriquer.

| Source (test) | Paires | CORRECT | INCOMPLET | ERREUR |
|---|---|---|---|---|
| corpus | 251 | 238 | 11 | 2 |
| test_injected | 110 | 0 | 30 | 80 |
| mined | 36 | 0 | 0 | 36 |

- `corpus` : paire réelle, telle qu'elle a été dite.
- `test_injected` : erreur fabriquée par l'enseignant avec son propre générateur, différent du vôtre. La
  transcription de référence et la transcription Whisper du collationnement ont été modifiées toutes les deux ;
  l'audio d'origine, lui, ne correspond plus au texte.
- `mined` : vraie erreur retrouvée dans le corpus, relevée ou non par le contrôleur.

## Le test est fermé

Vous ne le modifiez pas, vous n'y injectez rien, et vous ne vous en servez ni pour entraîner ni pour régler un
seuil. Vérifiez qu'il est intact avant chaque évaluation :

```
shasum -a 256 test.jsonl      # macOS / Linux
certutil -hashfile test.jsonl SHA256      # Windows
```

SHA-256 attendu : `f82b07671d19b334416a3b76e1157c9f33e10ad696ef0507f704f18dced5511c`

N'utilisez pas de modèle déjà affiné sur UWB-ATCC (reconnaissance vocale ou autre) : le test vient de ce corpus.

## Construction

- Tours de parole : les segments consécutifs d'un même locuteur (contrôleur `_AT`, pilote `_PI`), à moins de 1,5 s
  d'intervalle et sans changement d'indicatif, sont fusionnés. Les segments marqués `_PIAT` (locuteur incertain)
  ne servent jamais ni de clairance ni de collationnement.
- Paires : un tour du contrôleur et le tour pilote qui le suit (moins de 10 s plus tard), avec le même indicatif
  (un indicatif abrégé ou coupé en fin de tour compte comme le même). Seules exceptions : quelques vraies erreurs
  du test, où le pilote répond avec un indicatif proche du bon (erreur d'indicatif).
- Mots coupés : les tours dont un mot est coupé (début ou fin d'enregistrement) restent dans train et val ; ils
  sont exclus du test.
- `segment_ids` : identifiants des segments UWB-ATCC du tour du contrôleur puis du tour pilote, pour retrouver
  l'audio.
- `pair_id` : identifiant neutre, sans lien avec la source ni l'ordre des enregistrements.

## Transcriptions Whisper

- Modèle : `openai/whisper-large-v3-turbo` (révision `41f01f3fe87f28c78e2fbf8b568835947dd65ed9`),
  bibliothèque `transformers`.
- Un appel par tour de parole : les segments du tour sont recollés avec leur vrai silence (au plus 1 s), puis
  rééchantillonnés de 8 kHz à 16 kHz.
- Réglages : langue anglaise, tâche `transcribe`, décodage glouton (un seul faisceau, sans échantillonnage), sans
  prompt, sans horodatage, demi-précision.
- L'audio du corpus est du 8 kHz bruité : attendez-vous à des sorties très éloignées de la référence
  (« Lufthansa » transcrit « Lieutenant General », par exemple). Whisper part aussi parfois en boucle
  (« three three three three… ») : quelques dizaines de textes sur plus de 4 000, laissés tels quels.

## Corpus, licence et citation

UWB-ATCC : environ 13 h de communications contrôleur-pilote en anglais, enregistrées dans l'espace aérien tchèque
(centre de contrôle en route, approche, tour). Version utilisée : `Jzuluaga/uwb_atcc` sur Hugging Face.

Licence : CC BY-NC-SA 4.0 (attribution, pas d'usage commercial, partage dans les mêmes conditions). Ce jeu de base
est distribué sous la même licence ; vos jeux enrichis aussi.

À citer :

- J. Šmídl, J. Švec, D. Tihelka, J. Matoušek, J. Romportl, P. Ircing. « Air traffic control communication (ATCC)
  speech corpora and their use for ASR and TTS development ». Language Resources and Evaluation, 53(3),
  p. 449-464, 2019.
- J. Zuluaga-Gomez et al. « How Does Pre-trained Wav2Vec 2.0 Perform on Domain-Shifted ASR? An Extensive Benchmark
  on Air Traffic Control Communications ». IEEE Spoken Language Technology Workshop (SLT), 2022 (version Hugging
  Face du corpus).
