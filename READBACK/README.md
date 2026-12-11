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

## Licence

Les paires viennent du corpus UWB-ATCC, sous licence CC BY-NC-SA 4.0 : usage non commercial, citation du corpus et
partage dans les mêmes conditions.
