# 💻 Configuration Terminal

Guide complet pour configurer un environnement terminal moderne avec Kitty, zsh, Oh My Zsh, Powerlevel10k et Fastfetch.

## 🎯 Vue d'ensemble

Le module terminal installe et configure :
- **Kitty** : Terminal moderne avec GPU-acceleration
- **zsh** : Shell avancé avec autocomplétion intelligente
- **Oh My Zsh** : Framework de configuration zsh
- **Powerlevel10k** : Thème de prompt moderne et rapide
- **Fastfetch** : Affichage système personnalisé
- **Outils modernes** : exa, bat, fd, fzf, ripgrep

## 🖥️ Kitty Terminal

### Caractéristiques principales
- **Accélération GPU** : Rendu ultra-rapide
- **Unicode complet** : Support emoji et caractères spéciaux
- **Transparence** : Effets visuels modernes
- **Onglets** : Gestion multi-session
- **Splits** : Division de fenêtre
- **Raccourcis** : Configuration personnalisée

### Configuration automatique
```bash
# Fichier : ~/.config/kitty/kitty.conf
```

#### Thème Bleu Cyan Transparent
```conf
# Police avec icônes
font_family      JetBrainsMono Nerd Font
font_size        12.0

# Effets visuels
background_opacity 0.85          # Transparence 85%
dynamic_background_opacity yes   # Ajustement dynamique
cursor_shape block               # Curseur rectangulaire
cursor_blink_interval 0.5        # Clignotement curseur

# Performance
repaint_delay 10                 # Latence minimale
input_delay 3                    # Réactivité maximale
sync_to_monitor yes              # Sync écran
```

#### Palette de couleurs personnalisée
```conf
# Couleurs de base
foreground #E0FFFF               # Texte : blanc-cyan
background #001122               # Fond : bleu très sombre
cursor #00FFFF                   # Curseur : cyan vif

# Couleurs normales (0-7)
color0  #000000                  # Noir
color1  #FF6B6B                  # Rouge clair
color2  #4ECDC4                  # Cyan-vert
color3  #45B7D1                  # Bleu clair
color4  #96CEB4                  # Vert pastel
color5  #FECCA7                  # Jaune pastel
color6  #00FFFF                  # Cyan pur
color7  #E0FFFF                  # Blanc-cyan

# Couleurs brillantes (8-15)
color8  #4A5568                  # Gris foncé
color9  #FF8E8E                  # Rouge brillant
color10 #81E6D9                  # Cyan-vert brillant
color11 #68D8F0                  # Bleu brillant
color12 #B2F5EA                  # Vert brillant
color13 #FFEAA7                  # Jaune brillant
color14 #9DECF9                  # Cyan brillant
color15 #FFFFFF                  # Blanc pur
```

#### Raccourcis clavier optimisés
```conf
# Copier/Coller
map ctrl+shift+c copy_to_clipboard
map ctrl+shift+v paste_from_clipboard

# Défilement
map ctrl+shift+up scroll_line_up
map ctrl+shift+down scroll_line_down
map ctrl+shift+page_up scroll_page_up
map ctrl+shift+page_down scroll_page_down

# Zoom
map ctrl+shift+equal change_font_size all +2.0
map ctrl+shift+minus change_font_size all -2.0
map ctrl+shift+backspace change_font_size all 0

# Onglets
map ctrl+shift+t new_tab
map ctrl+shift+w close_tab
map ctrl+shift+right next_tab
map ctrl+shift+left previous_tab

# Splits (division fenêtre)
map f5 launch --location=hsplit  # Division horizontale
map f6 launch --location=vsplit  # Division verticale
map f7 layout_action rotate      # Rotation layout
```

#### Onglets avec style Powerline
```conf
# Style des onglets
active_tab_foreground   #001122    # Texte onglet actif
active_tab_background   #00FFFF    # Fond onglet actif
inactive_tab_foreground #81E6D9    # Texte onglets inactifs
inactive_tab_background #2D3748    # Fond onglets inactifs
tab_bar_background      #1A202C    # Fond barre onglets
tab_bar_style powerline            # Style moderne
tab_powerline_style round          # Coins arrondis
```

## 🐚 zsh + Oh My Zsh

### zsh - Shell moderne
**Avantages vs bash :**
- ✅ **Autocomplétion avancée** : Suggestions intelligentes
- ✅ **Correction automatique** : Détection erreurs de frappe
- ✅ **Expansion** : Wildcards puissants
- ✅ **Historique** : Recherche et partage améliorés
- ✅ **Thèmes** : Prompts personnalisables
- ✅ **Plugins** : Écosystème riche

### Oh My Zsh - Framework
**Fonctionnalités automatiques :**
- 📦 **300+ plugins** disponibles
- 🎨 **150+ thèmes** inclus
- 🔧 **Configuration simple** via .zshrc
- 🔄 **Mises à jour** automatiques
- 🛠️ **Outils** intégrés

### Configuration automatique
```bash
# Fichier : ~/.zshrc
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k/powerlevel10k"

# Plugins activés automatiquement
plugins=(
    git                    # Aliases et fonctions Git
    zsh-autosuggestions   # Suggestions basées sur l'historique
    zsh-syntax-highlighting # Coloration syntaxe
    sudo                   # Double ESC pour sudo
    extract               # Extraction archives universelle
    systemd               # Gestion services systemd
)
```

## ⚡ Powerlevel10k

### Thème de prompt ultra-rapide
- **Performance** : 10-100x plus rapide que autres thèmes
- **Informations** : Git, système, temps, etc.
- **Personnalisation** : Configuration assistant intégré
- **Icons** : Support Nerd Fonts complet

### Configuration Bleu Cyan personnalisée
```bash
# Fichier : ~/.p10k.zsh

# Éléments prompt gauche
typeset -g POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(
    os_icon              # Logo distribution
    dir                  # Répertoire courant  
    vcs                  # Status Git/SVN
    prompt_char          # Caractère prompt (❯)
)

# Éléments prompt droit
typeset -g POWERLEVEL9K_RIGHT_PROMPT_ELEMENTS=(
    status               # Code sortie dernière commande
    command_execution_time # Durée exécution
    time                 # Heure actuelle
)
```

#### Couleurs thème cyan
```bash
# Prompt character
typeset -g POWERLEVEL9K_PROMPT_CHAR_OK_{VIINS,VICMD,VIVIS,VIOWR}_FOREGROUND=cyan
typeset -g POWERLEVEL9K_PROMPT_CHAR_ERROR_{VIINS,VICMD,VIVIS,VIOWR}_FOREGROUND=red

# Directory
typeset -g POWERLEVEL9K_DIR_FOREGROUND=white
typeset -g POWERLEVEL9K_DIR_BACKGROUND=blue
typeset -g POWERLEVEL9K_DIR_ANCHOR_FOREGROUND=cyan

# Git status
typeset -g POWERLEVEL9K_VCS_CLEAN_FOREGROUND=black
typeset -g POWERLEVEL9K_VCS_CLEAN_BACKGROUND=green
typeset -g POWERLEVEL9K_VCS_MODIFIED_FOREGROUND=black
typeset -g POWERLEVEL9K_VCS_MODIFIED_BACKGROUND=red

# Time
typeset -g POWERLEVEL9K_TIME_FOREGROUND=cyan
typeset -g POWERLEVEL9K_TIME_BACKGROUND=black
```

### Assistant de configuration
```bash
# Relancer l'assistant pour personnaliser
p10k configure

# Options disponibles :
# - Style prompt (lean, classic, rainbow, pure)
# - Charset (Unicode, ASCII)
# - Couleurs
# - Icônes
# - Informations affichées
```

## ⚡ Fastfetch

### Affichage système moderne
**Amélioration vs neofetch :**
- 🚀 **Performance** : 3-5x plus rapide
- 🎨 **Personnalisation** : Configuration JSON
- 📊 **Modules** : Plus d'informations système
- 🌈 **Couleurs** : Support complet

### Configuration personnalisée
```bash
# Fichier : ~/.config/fastfetch/config.jsonc
```

#### Structure organisée par sections
```json
{
    "logo": {
        "source": "endeavouros",
        "padding": {"top": 1, "left": 3},
        "color": {"1": "cyan", "2": "blue"}
    },
    "display": {
        "separator": " ❯ ",
        "color": {
            "separator": "cyan",
            "keys": "blue", 
            "output": "cyan"
        }
    }
}
```

#### Modules affichés automatiquement
```json
"modules": [
    // 💻 SYSTÈME
    {"type": "os"},           // Distribution
    {"type": "host"},         // Modèle machine
    {"type": "kernel"},       // Version noyau
    {"type": "uptime"},       // Temps fonctionnement
    {"type": "packages"},     // Nombre paquets
    {"type": "shell"},        // Shell utilisé
    
    // ⚙️ HARDWARE  
    {"type": "cpu"},          // Processeur
    {"type": "gpu"},          // Carte graphique
    {"type": "memory"},       // RAM utilisée/totale
    {"type": "disk"},         // Espace disque
    
    // 🖥️ INTERFACE
    {"type": "de"},           // Environnement bureau
    {"type": "wm"},           // Gestionnaire fenêtres
    {"type": "terminal"},     // Terminal utilisé
    
    // 🎨 COULEURS
    {"type": "colors"}        // Palette couleurs
]
```

#### Intégration démarrage automatique
```bash
# Ajouté automatiquement à ~/.zshrc
if command -v fastfetch > /dev/null 2>&1; then
    if [[ $SHLVL -eq 1 ]]; then
        sleep 0.2  # Attendre chargement P10k
        fastfetch --config ~/.config/fastfetch/config.jsonc 2>/dev/null || fastfetch
        echo ""
    fi
fi
```

## 🛠️ Outils modernes installés

### exa - ls moderne
```bash
# Remplacement de ls avec couleurs et icônes
alias ls='exa --icons'
alias ll='exa -la --icons' 
alias tree='exa --tree --icons'

# Fonctionnalités :
# - Couleurs par type de fichier
# - Icônes pour dossiers/fichiers
# - Informations Git intégrées
# - Tri intelligent
```

### bat - cat avec coloration
```bash
# Remplacement de cat avec syntax highlighting
alias cat='bat --paging=never'

# Fonctionnalités :
# - Coloration syntaxique automatique
# - Numérotation lignes
# - Intégration Git (diff)
# - Thèmes personnalisables
```

### fd - find moderne
```bash
# Remplacement de find plus rapide et simple
alias find='fd'

# Fonctionnalités :
# - Syntaxe simplifiée
# - Couleurs automatiques
# - Gitignore respecté
# - Regex et glob patterns
```

### fzf - Fuzzy finder
```bash
# Recherche floue interactive
# Auto-installé avec Oh My Zsh

# Raccourcis automatiques :
# Ctrl+R : Recherche historique
# Ctrl+T : Recherche fichiers
# Alt+C  : Navigation dossiers
```

### ripgrep - grep ultra-rapide
```bash
# Recherche dans fichiers
rg "pattern" --type py  # Recherche dans fichiers Python
rg "TODO" -A 3 -B 3     # Contexte avant/après

# Fonctionnalités :
# - 10x plus rapide que grep
# - Support Unicode complet
# - Gitignore automatique
# - Formats multiples
```

## 🎨 Aliases et fonctions utiles

### Aliases système automatiques
```bash
# Navigation
alias ll='ls -alF'
alias la='ls -A'  
alias l='ls -CF'
alias ..='cd ..'
alias ...='cd ../..'

# Gestion paquets Arch
alias update='sudo pacman -Syu'
alias install='sudo pacman -S'
alias search='pacman -Ss'
alias remove='sudo pacman -Rns'
alias autoremove='sudo pacman -Rns $(pacman -Qtdq)'

# Git shortcuts
alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git push'
alias gl='git pull'
alias gd='git diff'
alias gb='git branch'
alias gco='git checkout'
```

### Fonction extract universelle
```bash
# Extraction automatique selon extension
extract() {
    if [ -f $1 ] ; then
        case $1 in
            *.tar.bz2)   tar xjf $1     ;;
            *.tar.gz)    tar xzf $1     ;;
            *.bz2)       bunzip2 $1     ;;
            *.rar)       unrar e $1     ;;
            *.gz)        gunzip $1      ;;
            *.tar)       tar xf $1      ;;
            *.tbz2)      tar xjf $1     ;;
            *.tgz)       tar xzf $1     ;;
            *.zip)       unzip $1       ;;
            *.Z)         uncompress $1  ;;
            *.7z)        7z x $1        ;;
            *)     echo "'$1' cannot be extracted" ;;
        esac
    fi
}
```

## 🔧 Personnalisation avancée

### Reconfiguration Powerlevel10k
```bash
# Relancer l'assistant de configuration
p10k configure

# Édition manuelle
nano ~/.p10k.zsh

# Réinitialisation complète
rm ~/.p10k.zsh
exec zsh  # P10k relancera l'assistant
```

### Modification thème Kitty
```bash
# Éditer la configuration
nano ~/.config/kitty/kitty.conf

# Test en temps réel (Ctrl+Shift+F5 dans Kitty)
# Les changements sont appliqués immédiatement
```

### Personnalisation Fastfetch
```bash
# Éditer la configuration
nano ~/.config/fastfetch/config.jsonc

# Test immédiat
fastfetch --config ~/.config/fastfetch/config.jsonc

# Autres logos disponibles
fastfetch --list-logos | head -20
```

### Ajout de plugins zsh
```bash
# Éditer .zshrc pour ajouter des plugins
nano ~/.zshrc

# Exemple d'ajout :
plugins=(
    git
    zsh-autosuggestions
    zsh-syntax-highlighting
    sudo
    extract
    systemd
    docker          # ← Nouveau plugin
    kubectl         # ← Nouveau plugin
)

# Recharger configuration
source ~/.zshrc
```

## 📊 Performance et optimisations

### Temps de démarrage terminal
```bash
# Mesurer temps de chargement zsh
time zsh -i -c exit

# Optimisations appliquées :
# - P10k instant prompt (démarrage <40ms)
# - Plugins essentiels seulement
# - Fastfetch conditionnel (SHLVL=1)
```

### Monitoring utilisation
```bash
# Utilisation mémoire terminal
ps aux | grep -E "(kitty|zsh)" | awk '{print $4, $11}'

# Cache et historique
du -sh ~/.oh-my-zsh
du -sh ~/.zsh_history
```

## 🆘 Dépannage terminal

### Problèmes courants

#### Police non trouvée
```bash
# Vérifier polices Nerd Font
fc-list | grep -i "nerd\|jetbrains"

# Réinstaller si nécessaire
sudo pacman -S ttf-jetbrains-mono-nerd
```

#### P10k ne s'affiche pas
```bash
# Vérifier chargement
echo $ZSH_THEME
which p10k

# Reconfigurer
p10k configure
```

#### zsh pas par défaut
```bash
# Vérifier shell actuel
echo $SHELL

# Changer si nécessaire
chsh -s $(which zsh)
# Redémarrer session
```

#### Fastfetch erreur
```bash
# Test direct
fastfetch --help

# Vérifier config
fastfetch --config ~/.config/fastfetch/config.jsonc
```

---

**💻 Terminal Ready !** Votre environnement terminal est maintenant moderne, performant et visuellement attrayant avec toutes les fonctionnalités avancées !