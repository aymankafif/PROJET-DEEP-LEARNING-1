# Projet de fin de module — Deep Learning (EMSI 2025–2026)

**Thème unifié : Santé & Neurologie — risques et diagnostics liés à l'AVC.**
Travail individuel — Abderrahman.

## Contenu
```
projet_aymen/
├── Rapport_Deep_Learning_EMSI.docx    # Rapport complet (11 p.) : page de garde, I, II, III, transversale, conclusion
├── Rapport_Deep_Learning_EMSI.pdf     # Version PDF (rendu)
├── notebooks/
│   ├── 01_MLP_tabulaire_AVC.ipynb      # Partie I  — MLP (exécuté sur le vrai dataset Kaggle)
│   ├── 02_CNN_images_CT.ipynb          # Partie II — CNN (LeNet, conv from scratch, ablations)
│   └── 03_RNN_Seq2Seq_textes.ipynb     # Partie III— RNN/LSTM/GRU + Seq2Seq (greedy/beam, BLEU)
├── figures/                            # Toutes les figures générées (p1_*, p2_*, p3_*)
├── models/                             # Modèles sauvegardés (.pth)
├── data/                               # healthcare-dataset-stroke-data.csv (réel) + générés
├── _build/                             # Scripts générateurs (notebooks + rapport)
└── cahier de charges/                  # Sujet officiel + guide PyTorch
```

## Exécution
- **Partie I** : utilise automatiquement `data/healthcare-dataset-stroke-data.csv` (déposé).
- **Partie II** : génère des coupes CT synthétiques ; pour de vraies images, créer
  `data/brain_ct/Normal/` et `data/brain_ct/Stroke/` (PNG/JPG) puis ré-exécuter.
- **Partie III** : corpus cliniques synthétiques reproductibles (texte).

Environnement : Python 3.10, PyTorch (CPU), scikit-learn, pandas, matplotlib.
Chaque notebook fixe `SEED=42` et s'exécute de bout en bout.

## Résultats clés (exécutés, 0 erreur)
- **I — MLP (réel)** : recall 0,79 · AUC 0,81 ; gestion du déséquilibre ; brisure de symétrie (init constante : écart-type inter-neurones = 0).
- **II — CNN** : from-scratch ≈ PyTorch (1e-7) ; LeNet 92 % > MLP 82 % avec 4,5× moins de paramètres ; ablations padding/stride/pooling/filtres/1×1.
- **III — Séquences** : RNN 50 % vs LSTM/GRU 100 % (dépendance longue) ; clipping 3,77→2,00 ; Seq2Seq PPL 1,23 ; BLEU beam 0,983 > glouton 0,961.

## Avancement
- [x] Partie I — MLP / ingénierie PyTorch
- [x] Partie II — CNN / vision
- [x] Partie III — RNN / LSTM / GRU / Seq2Seq
- [x] Question transversale finale + conclusion
- [x] Rapport scientifique complet (≤ 20 pages)
