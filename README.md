# Image Filtering — Hardware Acceleration on PYNQ-Z2

Tutoriel de laboratoire réalisé dans le cadre du cours **Embedded Systems** de la Faculté Polytechnique de Mons (UMONS), en Master 2 ingénieur civil électricien.

Ce projet présente la mise en œuvre d'un filtre d'image sur une carte **PYNQ-Z2**, depuis le code C/C++ jusqu'à l'exécution sur le FPGA. Il illustre l'accélération matérielle et la communication entre le processeur ARM et la logique programmable du Zynq-7000.

## Objectifs

- Comprendre les différences entre une implémentation **software** (CPU) et une implémentation **hardware** (FPGA).
- Transformer un algorithme C/C++ en IP matérielle avec Vitis HLS.
- Intégrer l'IP dans un Block Design Vivado et configurer les interfaces AXI et le DMA.
- Générer les fichiers de configuration du FPGA (`.bit` et `.hwh`).
- Piloter l'accélérateur depuis Python avec PYNQ et Jupyter Notebook.
- Comparer les temps d'exécution et diagnostiquer les problèmes de transfert DMA.

## Tutoriel vidéo

La version V3 du tutoriel est un montage de **15 min 09 s**, en **QHD (2560 × 1440)**, instructions visuelles et étapes numérotées. Elle couvre la procédure complète, y compris les processus de compilation et une annexe consacrée au DMA.

| Timecode | Chapitre |
| --- | --- |
| 00:00 | Introduction théorique : filtrage et software vs hardware |
| 01:04 | Vitis HLS : préparation, simulation, synthèse et export de l'IP |
| 04:55 | Vivado : architecture matérielle et connexions AXI |
| 07:57 | Génération du HDL et du bitstream |
| 09:51 | PYNQ : exécution hardware dans Jupyter |
| 11:54 | Exécution software et comparaison des performances |
| 13:24 | Annexe : résolution des problèmes de DMA |

### Fichiers du tutoriel

| Fichier | Description |
| --- | --- |
| `Tutoriel_PYNQ_Z2_ImageFiltering_V3_QHD.mp4` | Tutoriel vidéo complet |
| `Script_narration_V3_timecodes.txt` | Script de narration avec les timecodes de la vidéo montée |
| `Script_narration_V3.srt` | Script au format SRT pour le sous-titrage ou le remontage |

## Prérequis

| Matériel / logiciel | Configuration utilisée |
| --- | --- |
| Carte | PYNQ-Z2 |
| SoC | Xilinx Zynq-7000, `xc7z020clg400-1` |
| High-Level Synthesis | AMD Vitis Unified IDE / HLS 2023.2 |
| Conception FPGA | AMD Vivado 2023.2 |
| Exécution embarquée | PYNQ et Jupyter Notebook sur la carte |
| Langages | C/C++, Python |
| Communication | AXI4-Lite, AXI4-Stream, AXI DMA |

La carte doit démarrer sur une image système PYNQ et être accessible depuis le navigateur via le réseau. Les notebooks utilisent notamment NumPy, Pillow et Matplotlib.

Les fichiers sources du TP sont issus du [dépôt pédagogique UMONS — Image Filtering Tutorial](https://github.com/umons-semi/Embedded-systems-Tutorials/tree/main/6%20-%20ImageFiltering%20Tutorial).

## Principe du filtrage

Le filtre applique un noyau de taille 3 × 3 à chaque voisinage de l'image. Le pixel de sortie résulte de la somme des produits entre les pixels voisins et les coefficients du noyau, selon la convention de filtrage implémentée.

Exemple : le noyau Sobel Y permet de détecter principalement les contours horizontaux.

```text
-1  -2  -1
 0   0   0
 1   2   1
```

En software, le processeur parcourt les pixels en exécutant les instructions du programme. En hardware, les opérations sont réalisées par un circuit dédié, dont les calculs peuvent être parallélisés et pipelinés. Le DMA assure les transferts de données entre la mémoire et le circuit, sans que le processeur doive déplacer chaque pixel individuellement.

## Architecture matérielle

```mermaid
flowchart LR
    CPU[ARM / Python] -->|Configuration AXI4-Lite| DMA[AXI DMA]
    CPU -->|Configuration AXI4-Lite| IP[IP HLS : filtre 3 × 3]
    CPU --- DDR[(Mémoire DDR)]
    DDR -->|Lecture MM2S| DMA
    DMA -->|AXI4-Stream : pixels entrants| IP
    IP -->|AXI4-Stream : pixels filtrés| DMA
    DMA -->|Écriture S2MM| DDR
```

- **PS (Processing System)** : processeur ARM, exécution de Linux et Python, configuration de l'IP.
- **PL (Programmable Logic)** : accélérateur de filtrage généré par HLS, DMA et interconnexions.
- **MM2S** (*Memory Mapped to Stream*) : transfert des pixels de la DDR vers l'accélérateur.
- **S2MM** (*Stream to Memory Mapped*) : transfert du résultat de l'accélérateur vers la DDR.
- **AXI4-Lite** : contrôle du DMA et des registres du filtre (dimensions, coefficients et démarrage).

## Procédure de réalisation

### 1. Vitis HLS — Génération de l'IP

1. Créer un **HLS Component** et sélectionner la cible `xc7z020clg400-1`.
2. Ajouter `imagefiltering.cpp` ainsi que `imagefiltering.h`, `data_types.h` et `types.h` dans les sources.
3. Ajouter `imagefiltering_test.cpp` dans les fichiers de testbench, séparément des sources à synthétiser.
4. Définir `imagefiltering_compute` comme fonction **Top** dans `hls_config.cfg`.
5. Lancer **C Simulation**, puis **C Synthesis** et vérifier les rapports.
6. Lancer **C/RTL Cosimulation** pour comparer le comportement du RTL au testbench.
7. Exporter le composant via **Package → Run**, au format Vivado IP Catalog.

### 2. Vivado — Intégration de l'IP

1. Créer un projet RTL pour la PYNQ-Z2.
2. Ajouter le répertoire de l'IP générée dans `Settings → IP → Repository`.
3. Créer un Block Design avec les blocs ZYNQ7 Processing System, AXI DMA et `imagefiltering_compute`.
4. Configurer l'accès aux registres via GP0 et l'accès du DMA à la mémoire DDR via HP0.
5. Connecter les flux `M_AXIS_MM2S → input` et `output → S_AXIS_S2MM`.
6. Vérifier les interconnexions AXI, horloges, resets et adresses dans Address Editor, puis exécuter **Validate Design**.
7. Lancer **Generate Output Products** et créer le wrapper via **Create HDL Wrapper**.
8. Vérifier que le wrapper HDL est défini comme module top-level (point bleu dans l'explorateur de sources). Ce repère indique le module principal ; il ne signifie pas que le bitstream est déjà généré.
9. Lancer **Generate Bitstream**, puis vérifier la réussite de la synthèse, du placement-routage et de la génération finale.
10. Récupérer le `.bit` et le `.hwh` issus du même design et leur donner le même nom de base.

### 3. PYNQ — Exécution de l'accélérateur

1. Accéder au serveur Jupyter Notebook de la carte.
2. Déposer les deux notebooks, `Lenna.png` et la paire `.bit` / `.hwh` dans le même dossier.
3. Ouvrir le notebook hardware et charger l'overlay.
4. Vérifier les noms d'instances via `overlay.ip_dict` et les registres via `register_map`.
5. Préparer l'image, les coefficients, les dimensions et les buffers DMA avec les types numériques attendus par l'IP.
6. Préparer le canal de réception, démarrer l'IP, envoyer les pixels et attendre la fin des deux canaux DMA.
7. Afficher l'image filtrée et comparer le résultat avec la version software.

Les coefficients du filtre sont configurables depuis Python. Il est donc possible de changer de noyau sans recompiler l'architecture matérielle, tant que les interfaces et l'algorithme restent inchangés.

### Temps de préparation observés

| Opération | Durée indicative |
| --- | ---: |
| C Simulation | 1 à 2 min |
| C Synthesis | 1 min 51 s |
| C/RTL Cosimulation | Quelques minutes |
| Package IP | Environ 1 min |
| Generate Output Products | Environ 3 min |
| Génération du bitstream (synthèse et implémentation incluses) | Environ 12 min |

Ces temps dépendent de la puissance de la machine, de la version des outils et de la complexité du design. Ils sont distincts du temps d'exécution du filtre sur la carte.

## Résultats expérimentaux

| Implémentation | Image / filtre | Temps observé |
| --- | --- | ---: |
| Software — CPU (boucles Python) | RGB, Laplacien | 122,62 s |
| Hardware — FPGA | 256 × 256, niveaux de gris, Sobel Y | 10,63 à 16,55 ms |

Le rapport brut des temps observés est :

$$
R = \frac{T_{\mathrm{software}}}{T_{\mathrm{hardware}}} \approx 7\,400\ \text{à}\ 11\,500.
$$

> **Attention :** il ne s'agit pas d'un speedup mesuré à charge de travail identique. Les notebooks utilisent des résolutions, des nombres de canaux et des filtres différents. Pour isoler le gain architectural du FPGA, il faut utiliser les mêmes données et le même algorithme, vérifier l'équivalence des sorties et chronométrer le même périmètre sur plusieurs exécutions. Le temps de génération du bitstream n'est pas compris dans les mesures de traitement.

## Résolution des problèmes de DMA

| Symptôme | Vérification |
| --- | --- |
| DMA bloqué sur `wait()` | Vérifier les signaux `TVALID`, `TREADY` et surtout `TLAST` sur le dernier élément du paquet. |
| DMA halted / erreur de transfert | Inspecter `dma.register_map` pour identifier le canal fautif, puis vérifier les connexions mémoire et AXI. |
| Taille de transfert excessive | Vérifier la capacité du registre de longueur du DMA et la taille des buffers en octets. |
| Image filtrée incorrecte | Vérifier les types numériques, les dimensions, les coefficients et les offsets des registres. |
| IP introuvable dans Python | Vérifier les noms d'instances et que les fichiers `.bit` et `.hwh` proviennent du même Block Design. |
| Design Vivado invalide | Vérifier les connexions AXI, l'accès DDR, les horloges, les resets et les adresses. |

Ne pas relancer des transferts à l'aveugle ni libérer des buffers tant qu'un transfert est actif. Identifier la cause, réinitialiser proprement le système si nécessaire, recharger l'overlay et effectuer un test sur une petite image avant de reprendre le traitement complet.

## Crédits

- Faculté Polytechnique de Mons — UMONS, cours Embedded Systems.
- Sources pédagogiques : [umons-semi / Embedded-systems-Tutorials](https://github.com/umons-semi/Embedded-systems-Tutorials).

Ce dépôt documente une réalisation académique. Les droits et conditions d'utilisation des sources pédagogiques, de l'image de test et des outils tiers restent ceux de leurs auteurs respectifs.
