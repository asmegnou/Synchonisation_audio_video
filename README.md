# Projet de Synchronisation Vidéo-Musique

## Description

Ce projet permet de **synchroniser automatiquement ou manuellement des clips vidéo avec une piste audio**. Il combine traitement audio et traitement vidéo pour créer des vidéos parfaitement rythmées selon les beats détectés dans la musique.

Les principales fonctionnalités sont :

- **Détection de beats (battements)** :  
  - **Automatique** : analyse la piste audio et détecte les beats principaux.  
  - **Manuelle** : l’utilisateur peut cliquer sur les moments précis pour marquer les beats.  
- **Synchronisation vidéo** : ajuste un ou plusieurs clips vidéo pour qu’ils correspondent aux beats détectés.  
- **Interfaces interactives** : des interfaces graphiques permettent de visualiser et d’ajuster la synchronisation facilement.

L’objectif est de générer des vidéos musicales synchronisées rapidement, avec un minimum de configuration manuelle.

---

## Structure du projet


```text
projet/
├── README.md
├── modules.txt
├── media/
│   ├── mongif.gif
│   └── mouse_click_20ms.wav
├── utils/
│   └── util.py
├── detection_beats/
│   ├── detect_beats_automatique.py
│   └── detect_beats_manuelle.py
├── interface/
│   ├── interface_video.py
│   └── interface_video_multiple.py
├── synchronisation/
│   ├── pres_synchronisation_video.py
│   ├── pres_synchronisation_multiple.py
│   ├── synchonisation_une_video.py
│   ├── synchronisation_multiclip.py
│   └── Synchro_Video_Musique.py
└── index.py
```


## Lancement de l'application

Le fichier principal est Synchro_Video_Musique.py :

```bash
python synchronisation/Synchro_Video_Musique.py
```

Il redirige vers index.py, qui propose deux grandes options :

Traitement Audio

Détection manuelle : exécute detection_beats/detect_beats_manuelle.py

Détection automatique : exécute detection_beats/detect_beats_automatique.py

Synchronisation Vidéo

Un seul clip :

synchronisation/pres_synchronisation_video.py → interface/interface_video.py & synchronisation/synchonisation_une_video.py

Plusieurs clips :

synchronisation/pres_synchronisation_multiple.py → interface/interface_video_multiple.py & synchronisation/synchronisation_multiclip.py# Synchonisation_audio_video
