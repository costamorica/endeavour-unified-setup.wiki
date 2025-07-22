# 🎮 Configuration Gaming

Guide complet pour transformer votre EndeavourOS en machine de gaming performante avec tous les outils modernes.

## 🎯 Vue d'ensemble

Le module gaming installe et configure :
- **Clients de jeux** : Steam, Lutris, Heroic Game Launcher
- **Outils de performance** : MangoHud, GameMode
- **Compatibilité Windows** : Wine, Proton, WineTricks
- **Support manettes** : Pilotes avancés et outils de mapping
- **Optimisations système** : Kernel, mémoire, processus

## 🚀 Installation Gaming

### Installation via le script principal
```bash
./endeavour_unified_setup.sh
# Sélectionner l'option 2 : "🎮 Setup GAMING complet"
```

### Installation manuelle des composants
```bash
# Gaming de base
sudo pacman -S steam lutris wine winetricks

# Performance et monitoring
sudo pacman -S mangohud gamemode goverlay

# Support manettes
sudo pacman -S jstest-gtk antimicrox
```

## 🎮 Clients de jeux installés

### Steam
**Client gaming principal pour Linux et Windows**

#### Configuration recommandée
```bash
# Activer Proton pour tous les jeux Windows
# Steam > Settings > Steam Play > Enable Steam Play for all other titles

# Variables d'environnement dans Steam (par jeu)
# Clic droit > Propriétés > Options de lancement :
mangohud gamemoderun %command%
```

#### Dossiers Steam créés
```
~/.steam/
~/.local/share/Steam/
~/Games/SteamLibrary/  # Si disque games monté
```

### Lutris
**Gestionnaire de jeux multi-plateformes**

#### Fonctionnalités
- 🎮 **Émulateurs** : RetroArch, Dolphin, PCSX2, etc.
- 🖥️ **Anciens PC** : DOSBox, ScummVM
- 🌐 **Navigateur** : Jeux web et Flash
- 🏪 **Boutiques** : Epic Games, GOG, Ubisoft Connect

#### Configuration automatique
- Wine versions multiples installées
- DXVK et VKD3D configurés
- Scripts d'installation automatiques

### Heroic Game Launcher
**Client pour Epic Games Store et GOG**

#### Fonctionnalités
- 📦 **Epic Games** : Jeux gratuits hebdomadaires
- 🛒 **GOG** : Jeux DRM-free
- 🔄 **Proton-GE** : Support intégré
- ☁️ **Cloud Saves** : Synchronisation des sauvegardes

## ⚡ Outils de performance

### MangoHud
**Overlay de performance en temps réel**

#### Configuration automatique
```bash
# Fichier : ~/.config/MangoHud/MangoHud.conf
toggle_hud=Shift_R+F12          # Activer/désactiver
toggle_logging=Shift_L+F2       # Enregistrement perf
position=top-left               # Position de l'overlay
font_size=24                    # Taille de police
background_alpha=0.5            # Transparence

# Métriques affichées
fps                             # Images par seconde
cpu_stats                       # Utilisation CPU
cpu_temp                        # Température CPU
gpu_stats                       # Utilisation GPU
gpu_temp                        # Température GPU
ram                             # Utilisation RAM
vram                            # Utilisation VRAM

# Couleurs personnalisées
cpu_color=00AAFF               # Bleu pour CPU
gpu_color=00FF00               # Vert pour GPU
fps_color=FFFFFF               # Blanc pour FPS
```

#### Utilisation
```bash
# Lancer un jeu avec MangoHud
mangohud votre_jeu

# Avec Steam (options de lancement)
mangohud %command%

# Avec GameMode et MangoHud
mangohud gamemoderun %command%
```

### GameMode
**Optimisation automatique des performances**

#### Fonctionnalités
- 🚀 **Priorité processus** : Nice values optimisés
- ⚡ **Gouverneur CPU** : Performance maximale
- 🔇 **Services** : Désactivation temporaire
- 🖥️ **Composition** : Désactivation optionnelle
- 📊 **I/O** : Priorité disque augmentée

#### Utilisation automatique
```bash
# Le script configure automatiquement :
sudo usermod -aG gamemode $USER
sudo systemctl enable --now gamemode

# Vérifier le statut
gamemoded -s
```

## 🍷 Compatibilité Windows (Wine/Proton)

### Wine
**Couche de compatibilité Windows**

#### Versions installées
- **Wine stable** : Version principale
- **Wine-staging** : Fonctionnalités expérimentales
- **Wine-ge** : Version gaming optimisée

#### Configuration automatique
```bash
# Variables d'environnement ajoutées à ~/.bashrc
export WINE_CPU_TOPOLOGY=4:2           # Optimisation multi-core
export DXVK_HUD=fps                     # HUD DXVK simple
export __GL_SHADER_DISK_CACHE=1         # Cache shaders NVIDIA
export __GL_SHADER_DISK_CACHE_PATH="$HOME/.cache/nv_GLCache"
```

### Proton
**Fork Valve de Wine pour Steam**

#### ProtonUp-Qt
**Gestionnaire graphique des versions Proton**
- 📦 **Proton-GE** : Version communautaire optimisée
- 🔄 **Mises à jour** : Installation automatique
- 🎮 **Steam** : Intégration directe
- 🛠️ **Configuration** : Interface simple

#### Installation des versions Proton-GE
```bash
# Lancer ProtonUp-Qt
protonup-qt

# Ou installer manuellement la dernière version
# Les versions se trouvent dans :
~/.steam/root/compatibilitytools.d/
```

### WineTricks
**Assistant de configuration Wine**

#### Fonctionnalités installées
- **Bibliothèques** : DirectX, Visual C++, .NET Framework
- **Polices** : Windows fonts pour l'affichage
- **Applications** : Outils système Windows
- **Tweaks** : Optimisations diverses

## 🎮 Support manettes

### Pilotes installés

#### Xbox Controllers
```bash
# xpadneo - Pilote avancé pour manettes Xbox
yay -S xpadneo-dkms

# Fonctionnalités :
# - Connexion Bluetooth améliorée
# - Vibrations précises
# - Gâchettes analogiques
```

#### Manettes génériques
```bash
# jstest-gtk - Test et calibration
jstest-gtk

# antimicrox - Mapping clavier/souris
antimicrox
```

### Configuration automatique
```bash
# Permissions utilisateur
sudo usermod -aG input $USER

# Services systemd
sudo systemctl enable bluetooth
sudo systemctl start bluetooth
```

## 🔧 Optimisations système

### Noyau Linux
```bash
# Configuration dans /etc/sysctl.d/99-gaming.conf
vm.max_map_count=2147483642     # Pour les jeux modernes
kernel.nmi_watchdog=0           # Désactive watchdog (perf)
```

### Mémoire et Swap
```bash
# Swappiness réduit pour le gaming
vm.swappiness=10                # Moins d'utilisation swap
```

### Limites système
```bash
# Configuration dans /etc/security/limits.conf
@gamemode soft nice -10         # Priorité haute pour GameMode
@gamemode hard nice -10
```

## 📊 Benchmarking et tests

### Outils installés
```bash
# Benchmarks OpenGL/Vulkan
glmark2                         # Benchmark OpenGL
vkmark                          # Benchmark Vulkan
mesa-demos                      # Tests Mesa (glxgears)
vulkan-tools                    # Outils de diagnostic Vulkan
```

### Tests de performance
```bash
# Test OpenGL
glmark2

# Test Vulkan
vkmark

# Informations GPU
vulkaninfo | grep -E "(deviceName|driverVersion)"

# Test des gâchettes (manettes)
jstest /dev/input/js0
```

## 🎮 Bibliothèques gaming

### Vulkan (API graphique moderne)
```bash
# Drivers Vulkan installés
vulkan-icd-loader               # Chargeur principal
lib32-vulkan-icd-loader         # Support 32-bit
vulkan-mesa-layers              # Couches Mesa
lib32-vulkan-mesa-layers        # Support 32-bit Mesa
```

### DirectX/Windows Gaming
```bash
# Support DirectX via Wine
lib32-gnutls                    # Sécurité réseau
lib32-libldap                   # LDAP support
lib32-libgpg-error             # Cryptographie
lib32-sqlite                    # Base de données
```

### Audio
```bash
# Audio gaming optimisé
lib32-alsa-plugins             # ALSA 32-bit
lib32-libpulse                 # PulseAudio 32-bit  
lib32-openal                   # OpenAL 3D audio
```

## 🛠️ Configuration post-installation

### Steam
1. **Activer Proton** : Settings > Steam Play > Enable for all titles
2. **Bibliothèque** : Ajouter ~/Games/SteamLibrary si disque games détecté
3. **Shader Pre-Caching** : Settings > Shader Pre-Caching > Enable

### Lutris
1. **Runners** : Wine versions se téléchargent automatiquement
2. **DXVK** : Activé par défaut pour DirectX 11/12
3. **Prefixes** : Un par jeu pour isolation

### Heroic
1. **Login Epic/GOG** : Connecter vos comptes
2. **Proton** : Sélectionner Proton-GE comme runner par défaut
3. **Wine** : Configuration automatique

## 🎯 Utilisation optimale

### Commandes gaming utiles
```bash
# Lancer un jeu avec toutes les optimisations
mangohud gamemoderun lutris lutris:rungameid/1

# Monitoring GPU en temps réel
watch -n 1 'nvidia-smi'  # NVIDIA
watch -n 1 'radeontop'   # AMD

# Vérifier GameMode actif
gamemoded -s

# FPS counter simple
LIBGL_SHOW_FPS=1 votre_jeu
```

### Dépannage gaming
```bash
# Logs Steam
~/.steam/root/logs/

# Logs Lutris  
~/.cache/lutris/logs/

# Test Wine
winecfg

# Vérifier Vulkan
vulkaninfo
```

## 📈 Performances attendues

### Améliorations typiques
- **FPS** : +10-30% avec GameMode + optimisations
- **Frame time** : Réduction des micro-stutters
- **Latence** : Input lag réduit avec pilotes optimisés
- **Stabilité** : Moins de crashes avec Wine-GE

### Monitoring recommandé
- Utilisez **MangoHud** pour surveiller les performances
- **GameMode** active automatiquement les optimisations
- **Proton-GE** pour la meilleure compatibilité Windows

---

**🎮 Gaming Ready !** Votre système EndeavourOS est maintenant optimisé pour une expérience gaming exceptionnelle sous Linux !