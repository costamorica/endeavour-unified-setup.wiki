<html><head></head><body><h1>🚀 Guide d'Installation</h1>
<p>Ce guide vous accompagne dans l'installation du <strong>EndeavourOS Unified Setup</strong> avec toutes les méthodes disponibles.</p>
<h2>🔧 Prérequis</h2>
<h3>Système requis</h3>
<ul>
<li><strong>OS</strong> : EndeavourOS, Arch Linux (recommandé)</li>
<li><strong>Utilisateur</strong> : Compte non-root avec droits <code>sudo</code></li>
<li><strong>Internet</strong> : Connexion active et stable</li>
<li><strong>Espace disque</strong> : 5-10 GB libres (plus selon les options)</li>
</ul>
<h3>Vérifications préliminaires</h3>
<pre><code class="language-bash"># Vérifier les droits sudo
sudo echo "Droits sudo OK"

# Vérifier la connexion Internet
ping -c 3 archlinux.org

# Vérifier l'espace disque
df -h /
</code></pre>
<h2>🌐 Méthode 1 : Installation directe (Recommandée)</h2>
<h3>Installation complète</h3>
<pre><code class="language-bash"># Téléchargement et exécution automatique
curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh | bash
</code></pre>
<h3>Installation avec options</h3>
<pre><code class="language-bash"># Télécharger d'abord pour inspection
curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh -o setup.sh

# Vérifier le contenu (optionnel)
less setup.sh

# Rendre exécutable et lancer
chmod +x setup.sh
./setup.sh
</code></pre>
<h2>📁 Méthode 2 : Clone Git</h2>
<h3>Clone complet</h3>
<pre><code class="language-bash"># Cloner le dépôt
git clone https://github.com/costamorica/endeavour-unified-setup.git
cd endeavour-unified-setup

# Vérifier l'intégrité (optionnel)
git log --oneline -5
git status

# Lancer l'installation
chmod +x endeavour_unified_setup.sh
./endeavour_unified_setup.sh
</code></pre>
<h3>Clone minimal</h3>
<pre><code class="language-bash"># Clone shallow (plus rapide)
git clone --depth=1 https://github.com/costamorica/endeavour-unified-setup.git
cd endeavour-unified-setup
chmod +x endeavour_unified_setup.sh
./endeavour_unified_setup.sh
</code></pre>
<h2>⚡ Méthode 3 : Installation sélective</h2>
<h3>Gaming seulement</h3>
<pre><code class="language-bash">curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh -o setup.sh
chmod +x setup.sh
./setup.sh
# Puis sélectionner l'option 2 dans le menu
</code></pre>
<h3>Terminal seulement</h3>
<pre><code class="language-bash">curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh -o setup.sh
chmod +x setup.sh
./setup.sh
# Puis sélectionner l'option 3 dans le menu
</code></pre>
<h2>🎛️ Options du menu principal</h2>

Option | Description | Durée | Recommandé pour
-- | -- | -- | --
1 | 🚀 Installation COMPLÈTE | 30-60 min | Nouveaux utilisateurs
2 | 🎮 Setup GAMING complet | 15-30 min | Gamers
3 | 💻 Setup TERMINAL complet | 10-15 min | Développeurs
4 | 📦 Post-installation système | 10-20 min | Installation de base
5 | 💾 Configuration BTRFS | 5-10 min | Utilisateurs BTRFS
6 | 🎯 Gaming seulement | 15-25 min | Gaming uniquement
7 | 🖥️ Kitty seulement | 5-10 min | Terminal Kitty
8 | 🐚 zsh seulement | 5-10 min | Shell zsh
9 | ⚡ Fastfetch seulement | 2-5 min | Affichage système
10 | 🔧 Optimisations | 5-10 min | Performance
11 | 🧹 Nettoyage | 2-5 min | Maintenance


<h2>📋 Processus d'installation détaillé</h2>
<h3>Phase 1 : Vérifications</h3>
<pre><code>[INFO] Vérification des privilèges utilisateur
[INFO] Création du fichier de log : /tmp/endeavour_unified_setup.log
[INFO] Détection automatique des disques BTRFS...
</code></pre>
<h3>Phase 2 : Menu interactif</h3>
<ul>
<li>Affichage des disques BTRFS détectés</li>
<li>Présentation des options disponibles</li>
<li>Sélection de la configuration souhaitée</li>
</ul>
<h3>Phase 3 : Installation (Option 1)</h3>
<ol>
<li>
<p><strong>Système de base</strong> (10-15 min)</p>
<ul>
<li>Mise à jour système</li>
<li>Pilotes NVIDIA (si détecté)</li>
<li>Paquets essentiels</li>
<li>Installation yay</li>
</ul>
</li>
<li>
<p><strong>Gaming</strong> (10-15 min)</p>
<ul>
<li>Steam, Lutris, Heroic</li>
<li>MangoHud, GameMode</li>
<li>Optimisations gaming</li>
</ul>
</li>
<li>
<p><strong>Terminal</strong> (10-15 min)</p>
<ul>
<li>Kitty avec thème personnalisé</li>
<li>zsh + Oh My Zsh + Powerlevel10k</li>
<li>Plugins et outils modernes</li>
</ul>
</li>
<li>
<p><strong>Fastfetch</strong> (2-5 min)</p>
<ul>
<li>Configuration personnalisée</li>
<li>Intégration au démarrage</li>
</ul>
</li>
<li>
<p><strong>BTRFS et Optimisations</strong> (5-15 min)</p>
<ul>
<li>Détection et montage automatique</li>
<li>Optimisations système</li>
<li>Nettoyage final</li>
</ul>
</li>
</ol>
<h2>📊 Monitoring de l'installation</h2>
<h3>Suivi en temps réel</h3>
<pre><code class="language-bash"># Dans un autre terminal
tail -f /tmp/endeavour_unified_setup.log
</code></pre>
<h3>Vérification de l'état</h3>
<pre><code class="language-bash"># Vérifier les processus actifs
ps aux | grep -E "(pacman|yay|git)"

# Vérifier l'utilisation réseau
netstat -i

# Vérifier l'espace disque
df -h
</code></pre>
<h2>⚠️ Gestion des erreurs</h2>
<h3>Erreurs communes et solutions</h3>
<h4>❌ Erreur de permissions</h4>
<pre><code class="language-bash"># Problème
[ERROR] Ce script ne doit pas être exécuté en tant que root!

# Solution
exit  # Sortir du compte root
su votre_utilisateur
./endeavour_unified_setup.sh
</code></pre>
<h4>❌ Erreur réseau</h4>
<pre><code class="language-bash"># Problème
[ERROR] Échec du téléchargement

# Solutions
# 1. Vérifier la connexion
ping -c 3 8.8.8.8

# 2. Changer de DNS
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf

# 3. Relancer l'installation
./endeavour_unified_setup.sh
</code></pre>
<h4>❌ Espace disque insuffisant</h4>
<pre><code class="language-bash"># Problème
[ERROR] No space left on device

# Solutions
# 1. Vérifier l'espace
df -h

# 2. Nettoyer le cache
sudo pacman -Scc

# 3. Supprimer des paquets orphelins
sudo pacman -Rns $(pacman -Qtdq)
</code></pre>
<h2>🔄 Post-installation</h2>
<h3>Vérifications recommandées</h3>
<pre><code class="language-bash"># Vérifier les services
systemctl status gamemode
systemctl status ufw

# Vérifier les montages BTRFS
df -h | grep btrfs

# Tester le terminal
kitty --version
zsh --version
fastfetch
</code></pre>
<h3>Redémarrage</h3>
<pre><code class="language-bash"># Redémarrage recommandé après l'installation complète
sudo reboot
</code></pre>
<h2>📝 Logs et diagnostic</h2>
<h3>Fichiers importants</h3>
<pre><code>/tmp/endeavour_unified_setup.log    # Log principal
~/.zshrc                           # Configuration zsh
~/.config/kitty/kitty.conf         # Configuration Kitty
~/.config/fastfetch/config.jsonc   # Configuration Fastfetch
/etc/fstab                         # Points de montage BTRFS
</code></pre>
<h3>Commandes de diagnostic</h3>
<pre><code class="language-bash"># Vérifier l'installation
fastfetch
neofetch

# État des disques BTRFS
sudo btrfs filesystem show

# Vérifier les aliases et fonctions
alias | head -20
</code></pre>
<h2>🎯 Installation personnalisée</h2>
<p>Pour une installation sur mesure, consultez le guide <a href="https://claude.ai/chat/Customization">Personnalisation</a>.</p>
<hr>
<p><strong>💡 Conseil :</strong> Pour une première installation, utilisez l'<strong>Option 1</strong> (Installation complète) qui configure automatiquement tout le système de manière optimale.</p></body></html># 🚀 Guide d'Installation

Ce guide vous accompagne dans l'installation du **EndeavourOS Unified Setup** avec toutes les méthodes disponibles.

## 🔧 Prérequis

### Système requis
- **OS** : EndeavourOS, Arch Linux (recommandé)
- **Utilisateur** : Compte non-root avec droits `sudo`
- **Internet** : Connexion active et stable
- **Espace disque** : 5-10 GB libres (plus selon les options)

### Vérifications préliminaires
```bash
# Vérifier les droits sudo
sudo echo "Droits sudo OK"

# Vérifier la connexion Internet
ping -c 3 archlinux.org

# Vérifier l'espace disque
df -h /
```

## 🌐 Méthode 1 : Installation directe (Recommandée)

### Installation complète
```bash
# Téléchargement et exécution automatique
curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh | bash
```

### Installation avec options
```bash
# Télécharger d'abord pour inspection
curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh -o setup.sh

# Vérifier le contenu (optionnel)
less setup.sh

# Rendre exécutable et lancer
chmod +x setup.sh
./setup.sh
```

## 📁 Méthode 2 : Clone Git

### Clone complet
```bash
# Cloner le dépôt
git clone https://github.com/costamorica/endeavour-unified-setup.git
cd endeavour-unified-setup

# Vérifier l'intégrité (optionnel)
git log --oneline -5
git status

# Lancer l'installation
chmod +x endeavour_unified_setup.sh
./endeavour_unified_setup.sh
```

### Clone minimal
```bash
# Clone shallow (plus rapide)
git clone --depth=1 https://github.com/costamorica/endeavour-unified-setup.git
cd endeavour-unified-setup
chmod +x endeavour_unified_setup.sh
./endeavour_unified_setup.sh
```

## ⚡ Méthode 3 : Installation sélective

### Gaming seulement
```bash
curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh -o setup.sh
chmod +x setup.sh
./setup.sh
# Puis sélectionner l'option 2 dans le menu
```

### Terminal seulement
```bash
curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh -o setup.sh
chmod +x setup.sh
./setup.sh
# Puis sélectionner l'option 3 dans le menu
```

## 🎛️ Options du menu principal

| Option | Description | Durée | Recommandé pour |
|--------|-------------|-------|-----------------|
| **1** | 🚀 Installation COMPLÈTE | 30-60 min | Nouveaux utilisateurs |
| **2** | 🎮 Setup GAMING complet | 15-30 min | Gamers |
| **3** | 💻 Setup TERMINAL complet | 10-15 min | Développeurs |
| **4** | 📦 Post-installation système | 10-20 min | Installation de base |
| **5** | 💾 Configuration BTRFS | 5-10 min | Utilisateurs BTRFS |
| **6** | 🎯 Gaming seulement | 15-25 min | Gaming uniquement |
| **7** | 🖥️ Kitty seulement | 5-10 min | Terminal Kitty |
| **8** | 🐚 zsh seulement | 5-10 min | Shell zsh |
| **9** | ⚡ Fastfetch seulement | 2-5 min | Affichage système |
| **10** | 🔧 Optimisations | 5-10 min | Performance |
| **11** | 🧹 Nettoyage | 2-5 min | Maintenance |

## 📋 Processus d'installation détaillé

### Phase 1 : Vérifications
```
[INFO] Vérification des privilèges utilisateur
[INFO] Création du fichier de log : /tmp/endeavour_unified_setup.log
[INFO] Détection automatique des disques BTRFS...
```

### Phase 2 : Menu interactif
- Affichage des disques BTRFS détectés
- Présentation des options disponibles
- Sélection de la configuration souhaitée

### Phase 3 : Installation (Option 1)
1. **Système de base** (10-15 min)
   - Mise à jour système
   - Pilotes NVIDIA (si détecté)
   - Paquets essentiels
   - Installation yay

2. **Gaming** (10-15 min)
   - Steam, Lutris, Heroic
   - MangoHud, GameMode
   - Optimisations gaming

3. **Terminal** (10-15 min)
   - Kitty avec thème personnalisé
   - zsh + Oh My Zsh + Powerlevel10k
   - Plugins et outils modernes

4. **Fastfetch** (2-5 min)
   - Configuration personnalisée
   - Intégration au démarrage

5. **BTRFS et Optimisations** (5-15 min)
   - Détection et montage automatique
   - Optimisations système
   - Nettoyage final

## 📊 Monitoring de l'installation

### Suivi en temps réel
```bash
# Dans un autre terminal
tail -f /tmp/endeavour_unified_setup.log
```

### Vérification de l'état
```bash
# Vérifier les processus actifs
ps aux | grep -E "(pacman|yay|git)"

# Vérifier l'utilisation réseau
netstat -i

# Vérifier l'espace disque
df -h
```

## ⚠️ Gestion des erreurs

### Erreurs communes et solutions

#### ❌ Erreur de permissions
```bash
# Problème
[ERROR] Ce script ne doit pas être exécuté en tant que root!

# Solution
exit  # Sortir du compte root
su votre_utilisateur
./endeavour_unified_setup.sh
```

#### ❌ Erreur réseau
```bash
# Problème
[ERROR] Échec du téléchargement

# Solutions
# 1. Vérifier la connexion
ping -c 3 8.8.8.8

# 2. Changer de DNS
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf

# 3. Relancer l'installation
./endeavour_unified_setup.sh
```

#### ❌ Espace disque insuffisant
```bash
# Problème
[ERROR] No space left on device

# Solutions
# 1. Vérifier l'espace
df -h

# 2. Nettoyer le cache
sudo pacman -Scc

# 3. Supprimer des paquets orphelins
sudo pacman -Rns $(pacman -Qtdq)
```

## 🔄 Post-installation

### Vérifications recommandées
```bash
# Vérifier les services
systemctl status gamemode
systemctl status ufw

# Vérifier les montages BTRFS
df -h | grep btrfs

# Tester le terminal
kitty --version
zsh --version
fastfetch
```

### Redémarrage
```bash
# Redémarrage recommandé après l'installation complète
sudo reboot
```

## 📝 Logs et diagnostic

### Fichiers importants
```
/tmp/endeavour_unified_setup.log    # Log principal
~/.zshrc                           # Configuration zsh
~/.config/kitty/kitty.conf         # Configuration Kitty
~/.config/fastfetch/config.jsonc   # Configuration Fastfetch
/etc/fstab                         # Points de montage BTRFS
```

### Commandes de diagnostic
```bash
# Vérifier l'installation
fastfetch
neofetch

# État des disques BTRFS
sudo btrfs filesystem show

# Vérifier les aliases et fonctions
alias | head -20
```

## 🎯 Installation personnalisée

Pour une installation sur mesure, consultez le guide [[Personnalisation](https://claude.ai/chat/Customization)](Customization).

---

**💡 Conseil :** Pour une première installation, utilisez l'**Option 1** (Installation complète) qui configure automatiquement tout le système de manière optimale.