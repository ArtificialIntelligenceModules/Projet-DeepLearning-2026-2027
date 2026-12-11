# Whisper avec les réglages du jeu de base

`whisper_readback.py` transcrit vos enregistrements, puis la parole de la démo, avec **le même modèle et les mêmes
réglages** que les transcriptions Whisper du jeu de base. Vos textes ressemblent ainsi à ceux sur lesquels votre
modèle s'entraîne : mêmes chiffres, même ponctuation, même casse.

Réglages : `openai/whisper-large-v3-turbo` (révision fixée), audio mono à 16 kHz, langue anglaise, tâche
`transcribe`, décodage glouton, sans prompt, sans horodatage, float16 sur GPU.

Vérification : sur 40 tours de parole du jeu de base, reconstruits depuis l'audio du corpus, le script redonne
exactement les transcriptions fournies (40 sur 40).

## Installation

```
pip install -r requirements.txt
```

Au premier lancement, le modèle (environ 1,6 Go) est téléchargé depuis Hugging Face. Un GPU est conseillé
(Colab ou Mac Apple Silicon) ; sur CPU, comptez quelques secondes par tour de parole.

Les fichiers WAV se lisent directement. Les autres formats (mp3, m4a d'un téléphone, ogg, webm…) demandent
[ffmpeg](https://ffmpeg.org/download.html), déjà installé sur Colab.

## Transcrire vos enregistrements

**Un fichier = un tour de parole** : une clairance, ou un collationnement. Whisper ne lit que les 30 premières
secondes d'un fichier.

```
python whisper_readback.py enregistrements/ --out transcriptions.jsonl
```

Le dossier est parcouru récursivement. Chaque ligne du fichier de sortie donne le fichier, sa durée et le texte :

```
{"file": "enregistrements/p012_clairance.wav", "duration_s": 3.4, "whisper": "CSA 4 Alpha Bravo, climb flight level 340."}
```

Nommez vos fichiers pour retrouver les paires, par exemple `p012_clairance.wav` et `p012_collationnement.wav`,
puis reportez chaque texte dans `clearance_whisper` ou `readback_whisper` de la paire.

## Dans votre code (démo)

```python
from whisper_readback import WhisperASR

asr = WhisperASR()                       # charge le modèle une seule fois (quelques secondes)
texte = asr.transcribe(signal, sr)       # signal : tableau numpy mono, sr : fréquence en Hz
texte = asr.transcribe_file("tour.wav")
```

`transcribe` accepte n'importe quelle fréquence et rééchantillonne à 16 kHz. Pour un signal vide, il renvoie une
chaîne vide : votre démo doit alors afficher l'absence de collationnement sans planter.

## Sur Colab

```
!git clone https://github.com/ArtificialIntelligenceModules/Projet-DeepLearning-2026-2027.git
%cd Projet-DeepLearning-2026-2027/READBACK/whisper
!pip install -q -r requirements.txt
from google.colab import drive; drive.mount("/content/drive")
!python whisper_readback.py /content/drive/MyDrive/readback/enregistrements --out /content/drive/MyDrive/readback/transcriptions.jsonl
```

Choisissez un environnement GPU (Exécution → Modifier le type d'exécution).
