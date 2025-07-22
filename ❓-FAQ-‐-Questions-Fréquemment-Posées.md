# ❓ FAQ - Questions Fréquemment Posées

Réponses aux questions les plus courantes sur le EndeavourOS Unified Setup.

## 🔄 Questions Mise à jour

### ❓ Comment mettre à jour le script vers une nouvelle version ?

**Méthode Git (recommandée) :**
```bash
cd endeavour-unified-setup
git pull origin main
chmod +x endeavour_unified_setup.sh
./endeavour_unified_setup.sh
```

**Méthode téléchargement direct :**
```bash
# Sauvegarder ancienne version
mv endeavour_unified_setup.sh endeavour_unified_setup.sh.old

# Télécharger nouvelle version
curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh -o endeavour_unified_setup.sh
chmod +x endeavour_unified_setup.sh
```

### ❓ Mes configurations personnelles seront-elles écrasées ?

**Sauvegardes automatiques :**
- `.zshrc` → `.zshrc.backup.YYYYMMDD_HHMMSS`
- `/etc/fstab` → Sauvegarde avant modification

**Configurations préservées :**
- Aliases personnalisés ajoutés manuellement
- Plugins zsh supplémentaires
- Thèmes personnalisés

**⚠️ Écrasées :**
- Configuration Kitty
- Configuration Fastfetch  
- Configuration P10k de base

### ❓ Comment vérifier si une nouvelle version est disponible ?

**Vérification manuelle :**
```bash
# Version actuelle du script
head -10 endeavour_unified_setup.sh | grep "Version:"

# Dernière version GitHub
curl -s https://api.github.com/repos/costamorica/endeavour-unified-setup/releases/latest | grep "tag_name"
```

**Notification automatique :** Prévue dans futures versions

## 🛡️ Questions Sécurité

### ❓ Est-il sûr d'exécuter le script avec curl | bash ?

**Avantages :**
- ✅ Toujours la dernière version
- ✅ Pas de téléchargement local
- ✅ Exécution automatique

**Inconvénients sécurité :**
- ⚠️ Pas d'inspection du code avant exécution
- ⚠️ Dépendance connexion Internet
- ⚠️ Risque modification malveillante

**Méthode sécurisée recommandée :**
```bash
# 1. Télécharger d'abord
curl -fsSL https://raw.githubusercontent.com/costamorica/endeavour-unified-setup/main/endeavour_unified_setup.sh -o setup.sh

# 2. Inspecter (optionnel)
less setup.sh
head -50 setup.sh

# 3. Vérifier intégrité (optionnel)
sha256sum setup.sh

# 4. Exécuter
chmod +x setup.sh && ./setup.sh
```

### ❓ Quelles données le script collecte-t-il ?

**❌ Aucune donnée collectée :**
- Pas de télémétrie
- Pas d'envoi d'informations externes
- Pas de tracking utilisateur
- Pas de connexions suspectes

**📊 Données utilisées localement :**
- Détection matériel (GPU, disques)
- Informations système (distribution, architecture)
- Configuration utilisateur existante
- **Tout reste sur votre machine**

### ❓ Le script peut-il compromettre mon système ?

**🔒 Protections intégrées :**
- Refuse exécution en root
- Vérifications avant modifications
- Sauvegardes configurations importantes
- Pas de modifications bootloader/kernel

**⚠️ Privilèges nécessaires :**
- Installation paquets (`sudo pacman`)
- Modification fichiers système (`/etc/fstab`)
- Configuration services (`systemctl`)

**💡 Recommandation :** Comme tout script système, inspectez le code si vous avez des doutes.

## 📊 Questions Performance

### ❓ Le script ralentit-il mon système ?

**Impact pendant installation :**
- ⚡ Utilisation CPU élevée (compilation yay)
- 💾 Utilisation réseau (téléchargements)
- 💿 Écritures disque (installations)

**Impact après installation :**
- ✅ **Terminal** : Démarrage <100ms avec optimisations P10k
- ✅ **Gaming** : GameMode améliore les performances
- ✅ **BTRFS** : Compression économise l'espace
- ⚠️ **RAM** : +200-500MB pour nouvelles applications

### ❓ Comment optimiser davantage les performances ?

**Optimisations système supplémentaires :**
```bash
# 1. Précharge applications fréquentes
sudo systemctl enable preload  # Si disponible

# 2. Optimiser SSD
sudo systemctl enable fstrim.timer

# 3. Ajuster swappiness selon usage
echo 'vm.swappiness=1' | sudo tee -a /etc/sysctl.d/99-performance.conf

# 4. Optimiser scheduler I/O pour gaming
echo 'mq-deadline' | sudo tee /sys/block/sda/queue/scheduler
```

**Optimisations spécifiques :**
- **Gaming** : Utiliser GameMode pour tous les jeux
- **Terminal** : Désactiver Fastfetch si trop lent
- **BTRFS** : Balance régulier pour gros volumes

## 🎯 Questions Utilisation Avancée

### ❓ Puis-je utiliser le script sur plusieurs machines ?

**✅ Parfaitement adapté :**
- Détection automatique matériel différent
- Adaptation configuration selon système
- Pas de dépendance configuration précédente

**Conseils multi-machines :**
```bash
# 1. Forker le dépôt pour vos modifications
# 2. Personnaliser selon vos besoins
# 3. Utiliser votre fork sur toutes machines

git clone https://github.com/VOTRE-USERNAME/endeavour-unified-setup.git
```

### ❓ Comment automatiser l'installation sans interaction ?

**Mode non-interactif :** Pas encore implémenté, mais prévu.

**Workaround actuel :**
```bash
# Utiliser expect pour automatiser
expect -c "
spawn ./endeavour_unified_setup.sh
expect \"Votre choix\"
send \"1\r\"
expect eof
"
```

### ❓ Comment adapter le script pour mon environnement d'entreprise ?

**Modifications courantes :**
1. **Proxy** : Configurer git et curl
2. **Paquets** : Adapter liste selon politique
3. **Sécurité** : Désactiver certaines optimisations
4. **Réseau** : Utiliser miroirs internes

**Exemple adaptation proxy :**
```bash
# Avant lancement du script
export http_proxy=http://proxy.entreprise.com:8080
export https_proxy=http://proxy.entreprise.com:8080
git config --global http.proxy $http_proxy
```

## 🤝 Questions Communauté

### ❓ Où discuter du projet avec d'autres utilisateurs ?

**Plateformes officielles :**
- 💬 **GitHub Discussions** : Questions et discussions
- 🐛 **GitHub Issues** : Bugs et demandes fonctionnalités
- 📧 **Email** : Contact direct développeur

**Communautés liées :**
- 🏠 **Forum EndeavourOS** : Support distribution
- 🏛️ **Forum Arch Linux** : Support technique Arch
- 💬 **Reddit** : r/EndeavourOS, r/archlinux

### ❓ Comment suggérer de nouvelles fonctionnalités ?

**Process de suggestion :**
1. **Vérifier** si déjà demandé (Issues GitHub)
2. **Créer Issue** avec template "Feature Request"
3. **Décrire** cas d'usage et bénéfices
4. **Discuter** avec communauté
5. **Implémenter** si approuvé (ou contribuer)

**Fonctionnalités les plus demandées :**
- Mode installation silencieux
- Support distributions supplémentaires
- Interface graphique (GUI)
- Profiles de configuration prédéfinis

### ❓ Le projet accepte-t-il les donations ?

**Actuellement :** Pas de système donation configuré.

**Meilleures contributions :**
- ⭐ **Star** le projet GitHub
- 🐛 **Reports** de bugs avec détails
- 📖 **Documentation** améliorée
- 🔧 **Code** et corrections
- 💬 **Partage** avec communauté

## 🔮 Questions Futures

### ❓ Quelles fonctionnalités sont prévues ?

**Roadmap v2.1 :**
- Mode installation silencieux/automatique
- Profiles configuration (gaming, development, media)
- Support Flatpak étendu
- GUI simple pour configuration

**Roadmap v2.2 :**
- Support Manjaro officiel
- Templates configuration personnalisés
- Sauvegarde/restauration configurations
- Tests automatisés CI/CD

**Roadmap v3.0 :**
- Interface graphique complète
- Support multi-distributions
- Plugin system pour extensions
- Configuration cloud sync

### ❓ Comment suivre l'évolution du projet ?

**Notifications GitHub :**
- ⭐ **Star** : Marquer intérêt
- 👀 **Watch** : Notifications toutes activités  
- 🔔 **Watch Releases** : Notifications nouvelles versions

**Réseaux sociaux :** À venir selon croissance projet.

---

## 📞 Support Rapide

**❓ Question non listée ?**
1. 🔍 **Rechercher** dans les [[Issues GitHub](https://github.com/costamorica/endeavour-unified-setup/issues)](https://github.com/costamorica/endeavour-unified-setup/issues)
2. 💬 **Poser** dans [[Discussions GitHub](https://github.com/costamorica/endeavour-unified-setup/discussions)](https://github.com/costamorica/endeavour-unified-setup/discussions)
3. 🐛 **Signaler bug** avec template approprié
4. 📖 **Consulter** autres pages du wiki

**🚨 Problème urgent ?**
- Consultez d'abord la page [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)
- Utilisez les scripts de diagnostic fournis
- Incluez logs complets dans votre demande

---

**💡 Cette FAQ est mise à jour régulièrement selon vos questions !** N'hésitez pas à contribuer en posant de nouvelles questions ou en suggérant des améliorations.🚀 Questions générales

### ❓ Le script est-il compatible avec ma distribution ?

**✅ Supporté officiellement :**
- **EndeavourOS** : Testé et optimisé
- **Arch Linux** : Support complet natif

**⚠️ Support partiel :**
- **Manjaro** : Fonctionne mais quelques adaptations manuelles possibles
- **Autres dérivés Arch** : Non testé officiellement mais devrait fonctionner

**❌ Non supporté :**
- Ubuntu, Debian, Fedora, openSUSE
- Distributions non basées sur Arch Linux

### ❓ Combien de temps prend l'installation complète ?

**Durées typiques :**
- **Installation complète (Option 1)** : 30-60 minutes
- **Setup gaming (Option 2)** : 15-30 minutes  
- **Setup terminal (Option 3)** : 10-15 minutes
- **Modules individuels** : 2-20 minutes

**Facteurs influençant la durée :**
- Vitesse connexion Internet (téléchargements)
- Performance du disque (SSD vs HDD)
- Nombre de disques BTRFS à configurer
- Première installation vs réinstallation

### ❓ Puis-je interrompre et reprendre l'installation ?

**✅ Oui, partiellement :**
- Le script peut être relancé sans problème
- Les paquets déjà installés sont ignorés
- Configuration fichiers écrasée si relancée

**⚠️ Recommandations :**
- Éviter l'interruption pendant les téléchargements
- Laisser finir complètement pour cohérence
- Si interruption forcée, relancer depuis le début

### ❓ Le script modifie-t-il des configurations système importantes ?

**Modifications système :**
- ✅ `/etc/fstab` : Ajout montages BTRFS (sauvegarde auto)
- ✅ `/etc/pacman.conf` : Couleurs + ParallelDownloads
- ✅ `/etc/sysctl.d/` : Optimisations performance
- ✅ Services systemd : Activation services utiles

**Modifications utilisateur :**
- ✅ `~/.zshrc` : Configuration shell (sauvegarde auto)
- ✅ `~/.config/` : Configurations applications
- ✅ Shell par défaut changé vers zsh

**❌ Ne touche PAS :**
- Bootloader (GRUB/systemd-boot)
- Partitionnement disques
- Configurations réseau existantes
- Mots de passe utilisateur

## 💾 Questions BTRFS

### ❓ Le script peut-il endommager mes données BTRFS ?

**🛡️ Sécurités intégrées :**
- Lecture seule pendant détection
- Montage standard sans formatage
- Sauvegarde automatique de `/etc/fstab`
- Pas de modification des données existantes

**✅ Opérations sûres effectuées :**
- Montage avec UUID (plus stable)
- Optimisation compression (réversible)
- Défragmentation non destructive

**⚠️ Recommandation :**
Comme toujours avec des outils système, **sauvegardez vos données importantes** avant utilisation.

### ❓ Que se passe-t-il si mes disques ont déjà des points de montage ?

**Le script :**
1. **Détecte** les montages existants
2. **Démonte proprement** si nécessaire
3. **Recrée** les points de montage optimisés
4. **Conserve** toutes les données

**Cas particuliers :**
- Points de montage dans `/mnt/` : Écrasés par la nouvelle config
- Montages ailleurs : Conservés intacts
- Entrées fstab existantes : Supprimées et recréées

### ❓ Puis-je choisir les noms des points de montage ?

**Configuration automatique :**
- Détection des labels existants utilisée
- Convention par défaut : `/mnt/nas`, `/mnt/games`, etc.

**Configuration manuelle :**
```bash
./endeavour_unified_setup.sh
# Option 5 : Configuration disques BTRFS
# Puis : m) Configuration manuelle
# Saisir vos noms personnalisés
```

### ❓ Comment supprimer la configuration BTRFS du script ?

**Suppression complète :**
```bash
# 1. Démonter les disques
sudo umount /mnt/nas /mnt/games /mnt/data

# 2. Supprimer des fstab
sudo sed -i '/btrfs/d' /etc/fstab

# 3. Supprimer points de montage
sudo rmdir /mnt/nas /mnt/games /mnt/data

# 4. Supprimer liens symboliques
rm ~/nas ~/games ~/data

# 5. Vérifier
mount | grep btrfs
df -h | grep btrfs
```

## 🎮 Questions Gaming

### ❓ Les jeux Steam Windows fonctionnent-ils automatiquement ?

**Configuration automatique :**
- ✅ **Proton activé** par défaut pour tous les jeux
- ✅ **Wine** et dépendances installées
- ✅ **Bibliothèques 32-bit** présentes

**À faire manuellement dans Steam :**
1. Settings → Steam Play → Enable Steam Play for all other titles
2. Sélectionner Proton version récente
3. Pour jeux spécifiques : Options de lancement → `mangohud gamemoderun %command%`

### ❓ ProtonDB indique que mon jeu ne fonctionne pas, que faire ?

**Solutions par ordre de priorité :**

1. **Installer Proton-GE** (version communauté) :
   - Utiliser ProtonUp-Qt installé par le script
   - Télécharge automatiquement dernière version

2. **Essayer different runners Lutris** :
   - Lutris installé avec plusieurs versions Wine
   - Scripts d'installation communautaires

3. **Vérifier WineTricks** :
   - Installer bibliothèques Windows manquantes
   - Visual C++, DirectX, .NET Framework

### ❓ MangoHud ralentit mes jeux, comment l'optimiser ?

**Optimisations MangoHud :**
```bash
# Éditer ~/.config/MangoHud/MangoHud.conf

# Version performance (minimal)
fps
cpu_temp
gpu_temp

# Version équilibrée (recommandée - installée par défaut)
fps
cpu_stats
gpu_stats
ram

# Version complète (toutes métriques)
full
```

**Désactiver temporairement :**
```bash
# Dans options de lancement Steam
gamemoderun %command%  # Sans mangohud
```

### ❓ Mes manettes ne vibrent pas dans les jeux

**Solutions par type :**

**Manettes Xbox :**
```bash
# Vérifier xpadneo installé
yay -Q xpadneo-dkms

# Si non installé
yay -S xpadneo-dkms

# Test vibrations
fftest /dev/input/event*
```

**Manettes PlayStation :**
```bash
# Vérifier ds4drv ou dualsense support
sudo pacman -S libevdev
```

## 💻 Questions Terminal

### ❓ Puis-je revenir à bash après installation ?

**✅ Oui, facilement :**
```bash
# 1. Changer shell par défaut
chsh -s /bin/bash

# 2. Redémarrer session
# 3. bash sera à nouveau par défaut

# Pour garder les aliases utiles :
echo 'source ~/.zshrc' >> ~/.bashrc  # (optionnel)
```

**Garder le meilleur des deux :**
- zsh pour utilisation interactive
- bash pour scripts (compatibilité)

### ❓ Comment personnaliser davantage Powerlevel10k ?

**Assistant de configuration :**
```bash
p10k configure
# Interface graphique complète pour personnaliser :
# - Style (lean, classic, rainbow)
# - Couleurs et icônes
# - Informations affichées
# - Position éléments
```

**Modification manuelle :**
```bash
nano ~/.p10k.zsh
# Fichier configuration complète P10k
# Centaines d'options disponibles
```

### ❓ Fastfetch est trop lent au démarrage, comment l'optimiser ?

**Optimisations déjà appliquées :**
- Chargement conditionnel (`SHLVL=1`)
- Configuration JSON optimisée
- Modules essentiels seulement

**Si encore trop lent :**
```bash
# 1. Désactiver temporairement
# Commenter dans ~/.zshrc :
# fastfetch --config ~/.config/fastfetch/config.jsonc

# 2. Version minimale
fastfetch --config none --logo small

# 3. Chargement asynchrone
(fastfetch &) 2>/dev/null
```

### ❓ Comment ajouter mes propres aliases ?

**Méthode recommandée :**
```bash
# Éditer ~/.zshrc
nano ~/.zshrc

# Ajouter à la fin :
# Mes aliases personnalisés
alias mon_alias='ma_commande'
alias ll='exa -la --icons --git'
alias grep='rg'

# Recharger
source ~/.zshrc
```

**Ou créer fichier dédié :**
```bash
# Créer ~/.my_aliases
echo "alias test='echo Hello'" > ~/.my_aliases

# Sourcer dans ~/.zshrc
echo "source ~/.my_aliases" >> ~/.zshrc
```

## 🔧 Questions Système

### ❓ Le script a installé des paquets que je ne veux pas, comment les supprimer ?

**Supprimer paquets spécifiques :**
```bash
# Gaming
sudo pacman -Rns steam lutris heroic-games-launcher
sudo pacman -Rns mangohud gamemode

# Terminal
sudo pacman -Rns kitty
# Attention : garder zsh si utilisé

# Applications
sudo pacman -Rns firefox vlc libreoffice-fresh gimp
```

**Supprimer tout ce qui a été installé :**
```bash
# Voir historique installations
grep "installed" /var/log/pacman.log | tail -50

# Supprimer paquets orphelins
sudo pacman -Rns $(pacman -Qtdq)
```

### ❓ Comment sauvegarder ma configuration avant de relancer le script ?

**Sauvegarde complète :**
```bash
# Créer dossier sauvegarde
mkdir ~/backup_config_$(date +%Y%m%d)

# Sauvegarder configurations importantes
cp ~/.zshrc ~/backup_config_*/
cp ~/.p10k.zsh ~/backup_config_*/
cp -r ~/.config/kitty ~/backup_config_*/
cp -r ~/.config/fastfetch ~/backup_config_*/
cp /etc/fstab ~/backup_config_*/

# Compresser
tar -czf ~/backup_config_$(date +%Y%m%d).tar.gz ~/backup_config_*/
```

### ❓ Le script peut-il être adapté pour d'autres distributions ?

**Modifications nécessaires pour adaptation :**

**Ubuntu/Debian :**
- Remplacer `pacman` par `apt`
- Adapter noms des paquets
- Gérer PPA pour certaines applications

**Fedora :**
- Remplacer `pacman` par `dnf`
- Adapter noms des paquets
- Utiliser Flathub pour AUR

**⚠️ Limitation :** AUR (yay) spécifique à Arch, alternatives nécessaires.

### ❓ Comment contribuer au projet ?

**Types de contributions appréciées :**
1. **Rapports de bugs** avec logs détaillés
2. **Suggestions d'améliorations**
3. **Corrections de code** (Pull Requests)
4. **Documentation** et traductions
5. **Tests** sur différentes configurations

**Processus :**
1. Fork le dépôt GitHub
2. Créer branche pour votre contribution
3. Tester vos modifications
4. Soumettre Pull Request

##