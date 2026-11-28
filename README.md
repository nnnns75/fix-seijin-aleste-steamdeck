# Fix Senjin Aleste (senjin-recomped) sur Steam Deck

Correctif et guide pour faire tourner [senjin-recomped](https://github.com/kazuyette/senjin-recomped)
(portage Linux natif de Senjin Aleste) sur Steam Deck / SteamOS.

> Aucun fichier du jeu n'est fourni ici. Il te faut ta propre copie de `senxin_aleste_apm3.exe`
> en **VER. 1.02** (SHA-256 `1c5b3e9e1ebbaa1fde9370386cb7a064b03829b4a03a754ec5a7f3c4c5deac10`)
> et le dossier `windata/`.

## Le bug

Compilé avec le paquet `python3-capstone` d'Ubuntu/Debian (capstone **4.0.2**, proposé dans le README
du projet), le jeu plante au démarrage :

```
LoadLibraryExW(api-ms-win-core-fibers-l1-1-1) -> NULL
x86rt: unhandled instruction at 0x0057dac4: int 0x29
```

`0x0057dac4` est dans `___scrt_fastfail` : l'initialisation du runtime C du jeu échoue.

**Cause :** capstone 4 n'indique pas que `adc` et `sbb` *lisent* le flag CF (capstone 5 oui).
L'optimisation « dead flag elimination » de `x86recomp.py` supprime donc le calcul de CF qui les
alimente, et le code traduit devient faux.

| instruction | lit CF ? capstone 4.0.2 | capstone 5.0.7 |
|---|---|---|
| `sbb esi, esi` | non | oui |
| `adc ecx, 0` | non | oui |

## Le correctif

[`fix-capstone4-int0x29.patch`](fix-capstone4-int0x29.patch) (3 fichiers, 7 lignes) :

- `kit/recomp_x86/x86recomp.py` : `adc`/`sbb`/`rcl`/`rcr`/`cmc` sont toujours considérés comme lisant CF,
  donc le build est correct même avec capstone 4 ;
- `build.sh` : avertissement si capstone < 5 ;
- `README.md` : recommande `capstone>=5` au lieu du paquet de la distribution.

**Solution sans patch :** installer capstone 5 (`pip install "capstone>=5"`) et tout recompiler.

## Installation sur Steam Deck (tout depuis la Konsole)

Passe en mode Bureau, ouvre la Konsole. Tape les commandes **une par une** (ne colle pas plusieurs
lignes d'un coup après `distrobox enter`).

### 1. Conteneur Ubuntu

```bash
distrobox create --name aleste --image ubuntu:24.04
distrobox enter aleste
```

### 2. Outils (dans le conteneur)

```bash
sudo apt update
sudo apt install -y git build-essential pkg-config python3-pip python3-pefile libsdl2-dev libfreetype-dev libfontconfig-dev libgl-dev
pip install --break-system-packages "capstone>=5"
python3 -c "import capstone; print(capstone.__version__)"   # doit afficher 5.x
```

### 3. Projet + correctif

```bash
cd ~
git clone https://github.com/kazuyette/senjin-recomped.git
cd senjin-recomped
curl -LO https://raw.githubusercontent.com/nnnns75/fix-seijin-aleste-steamdeck/main/fix-capstone4-int0x29.patch
git apply fix-capstone4-int0x29.patch
./play.sh deps
```

(Si `git apply` refuse, le projet a peut-être déjà intégré le correctif : continue.)

### 4. Compiler

Mets le chemin **entre guillemets** (espaces, parenthèses…) :

```bash
./build.sh "/chemin/vers/le/jeu/senxin_aleste_apm3.exe"
```

### 5. Paquet Steam Deck

Le téléchargement automatique de ffmpeg peut échouer (fichier de 7 Ko → `bad ffmpeg archive`).
Télécharge-le avec le navigateur :
<https://johnvansickle.com/ffmpeg/releases/ffmpeg-release-amd64-static.tar.xz> (≈ 40 Mo, dans `~/Downloads`), puis :

```bash
rm -rf out/deck
FFMPEG_STATIC=~/Downloads/ffmpeg-release-amd64-static.tar.xz ./play.sh deck "/chemin/vers/le/jeu/"
exit
```

### 6. Extraire (hors du conteneur)

```bash
rm -rf ~/senjin-aleste-deck
tar -xf ~/senjin-recomped/out/deck/senjin-aleste-deck.tar -C ~
```

Les avertissements `horodatage ... trop vieux` sont sans importance.

### 7. Ajouter à Steam

Steam → **Jeux → Ajouter un jeu non-Steam → Parcourir** (filtre : Tous les fichiers), puis dans les Propriétés :

- **Cible :** `"/home/deck/senjin-aleste-deck/aleste-deck.sh"`
- **Démarrer dans :** `"/home/deck/senjin-aleste-deck/"`
- **Options de lancement :** vide
- **Compatibilité :** ne force **aucun** outil (pas de Proton)

Retour en mode Jeu, et c'est parti.

## Dépannage

| Problème | Solution |
|---|---|
| `This executable is not the supported version` | Ce n'est pas la VER. 1.02 : vérifie avec `sha256sum` |
| `int 0x29` au démarrage | capstone 4 : applique le patch ou installe capstone 5, puis `rm -rf recomp/gen recomp/build out` et recompile |
| `bad ffmpeg archive` | voir étape 5 |
| « Erreur fatale » dans Steam | `chmod +x ~/senjin-aleste-deck/aleste-deck.sh`, vérifie la cible ; lis `~/senjin-aleste-deck/deck.log` |
| Rapport de crash `ffmpeg` signal 31 | sans gravité si le son marche |

Réglages : `~/senjin-aleste-deck/game/aleste.ini` (`crt=0..3`, `nobezel=1`, `tate=1`, `latency=2`…).

## Licence

MIT pour le patch et la doc (voir [LICENSE](LICENSE)). Le jeu n'est pas concerné.
