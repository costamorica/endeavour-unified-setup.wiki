# 🆘 Dépannage

Guide complet pour résoudre tous les problèmes courants du script EndeavourOS Unified Setup.

## 🎯 Diagnostic rapide

### Commandes de vérification essentielles
```bash
# Vérifier le log principal
tail -50 /tmp/endeavour_unified_setup.log

# État des services importants
systemctl status gamemode ufw bluetooth NetworkManager

# Vérifications système de base
df -h                    # Espace disque
free -h                  # Mémoire
ps aux | head -20        # Processus actifs
```

## 🔧 Problèmes d'installation

### ❌ Erreur : "Ce script ne doit pas être exécuté en tant que root"

**Symptômes :**
```bash
[ERROR] Ce script ne doit pas être exécuté en tant que root!
[WARNING] Utilisez votre compte utilisateur normal.
```

**Causes :**
- Script lancé avec `sudo` ou depuis le compte root
- Session utilisateur incorrect

**Solutions :**
```bash
# 1. Sortir du compte root
exit

# 2. Vérifier l'utilisateur actuel
whoami
echo $USER

# 3. Relancer avec compte utilisateur normal
./endeavour_unified_setup.sh

# 4. Si nécessaire, créer un utilisateur
sudo useradd -m -G wheel nouveluserateur
sudo passwd nouveluserateur
```

### ❌ Erreur de permissions sudo

**Symptômes :**
```bash
[ERROR] votre_user is not in the sudoers file
```

**Solutions :**
```bash
# 1. Se connecter en root
su -

# 2. Ajouter l'utilisateur au groupe wheel
usermod -aG wheel votre_utilisateur

# 3. Vérifier la configuration sudoers
visudo
# S'assurer que cette ligne n'est pas commentée :
# %wheel ALL=(ALL:ALL) ALL

# 4. Se reconnecter avec l'utilisateur
exit
su - votre_utilisateur

# 5. Tester sudo
sudo echo "Test sudo OK"
```

### ❌ Erreurs réseau et téléchargement

**Symptômes :**
```bash
[ERROR] Échec du téléchargement
curl: (6) Could not resolve host
wget: unable to resolve host address
```

**Solutions :**
```bash
# 1. Vérifier la connectivité
ping -c 3 8.8.8.8
ping -c 3 archlinux.org

# 2. Vérifier la résolution DNS
nslookup google.com

# 3. Reconfigurer DNS si nécessaire
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
echo "nameserver 8.8.4.4" | sudo tee -a /etc/resolv.conf

# 4. Redémarrer NetworkManager
sudo systemctl restart NetworkManager

# 5. Vérifier le firewall
sudo ufw status
# Si actif et bloquant, temporairement :
sudo ufw disable

# 6. Test de téléchargement manuel
curl -I https://github.com
wget --spider https://aur.archlinux.org
```

### ❌ Espace disque insuffisant

**Symptômes :**
```bash
[ERROR] No space left on device
df: /tmp: No space left on device
```

**Solutions :**
```bash
# 1. Vérifier l'espace disponible
df -h
du -sh /var/cache/pacman/pkg

# 2. Nettoyer le cache pacman
sudo pacman -Scc

# 3. Supprimer paquets orphelins
sudo pacman -Rns $(pacman -Qtdq)

# 4. Nettoyer /tmp si plein
sudo rm -rf /tmp/*
sudo systemctl restart systemd-tmpfiles-clean

# 5. Nettoyer journaux système
sudo journalctl --vacuum-time=7d
sudo journalctl --vacuum-size=500M

# 6. Vérifier les gros fichiers
du -sh /var/log/*
du -sh ~/.cache/*
```

### ❌ Conflit de paquets

**Symptômes :**
```bash
error: failed to commit transaction (conflicting files)
error: package exists in filesystem
```

**Solutions :**
```bash
# 1. Forcer l'installation (attention!)
sudo pacman -S --overwrite "*" nom_du_paquet

# 2. Supprimer le paquet conflictuel d'abord
sudo pacman -Rns paquet_en_conflit

# 3. Mettre à jour les bases de données
sudo pacman -Sy

# 4. Nettoyer complètement et réinstaller
sudo pacman -Rns paquet_problematique
sudo pacman -S paquet_problematique
```

## 🎮 Problèmes Gaming

### ❌ Steam ne se lance pas

**Symptômes :**
```bash
Steam ne démarre pas
Erreur "Unable to load steamui.so"
```

**Solutions :**
```bash
# 1. Vérifier multilib activé
grep -A1 "\[multilib\]" /etc/pacman.conf

# 2. Réactiver multilib si nécessaire
sudo sed -i '/\[multilib\]/,/Include/s/^#//' /etc/pacman.conf
sudo pacman -Sy

# 3. Réinstaller Steam
sudo pacman -Rns steam
sudo pacman -S steam

# 4. Supprimer configuration corrompue
rm -rf ~/.steam ~/.local/share/Steam

# 5. Lancer Steam en mode debug
steam --debug
```

### ❌ MangoHud ne s'affiche pas

**Symptômes :**
- Overlay MangoHud invisible dans les jeux
- Erreur de chargement bibliothèque

**Solutions :**
```bash
# 1. Vérifier installation MangoHud
pacman -Q mangohud lib32-mangohud

# 2. Test direct MangoHud
mangohud glxgears

# 3. Vérifier configuration
ls -la ~/.config/MangoHud/
cat ~/.config/MangoHud/MangoHud.conf

# 4. Recréer configuration si corrompue
rm ~/.config/MangoHud/MangoHud.conf
# Relancer le script option 6 ou 10

# 5. Variables d'environnement
echo $LD_PRELOAD
# Doit contenir libMangoHud.so
```

### ❌ GameMode non actif

**Symptômes :**
```bash
gamemoded not running
GameMode not active
```

**Solutions :**
```bash
# 1. Vérifier service GameMode
systemctl --user status gamemode
sudo systemctl status gamemode

# 2. Démarrer si arrêté
sudo systemctl enable --now gamemode

# 3. Vérifier groupe utilisateur
groups $USER | grep gamemode

# 4. Ajouter au groupe si manquant
sudo usermod -aG gamemode $USER

# 5. Test GameMode
gamemoded -t
gamemoded -s

# 6. Redémarrer session si changement de groupe
# Déconnexion/reconnexion nécessaire
```

### ❌ Manettes non détectées

**Symptômes :**
- Manette Xbox/PlayStation non reconnue
- Pas d'input dans les jeux

**Solutions :**
```bash
# 1. Vérifier détection système
lsusb | grep -E "(Xbox|Sony)"
ls /dev/input/

# 2. Test détection manette
jstest /dev/input/js0

# 3. Pour manettes Xbox, installer xpadneo
yay -S xpadneo-dkms

# 4. Redémarrer Bluetooth si manette sans fil
sudo systemctl restart bluetooth
sudo modprobe -r btusb
sudo modprobe btusb

# 5. Test avec antimicrox
antimicrox
```

## 💻 Problèmes Terminal

### ❌ Kitty ne se lance pas

**Symptômes :**
```bash
command not found: kitty
Kitty crashes au démarrage
```

**Solutions :**
```bash
# 1. Vérifier installation
pacman -Q kitty

# 2. Réinstaller si nécessaire
sudo pacman -S kitty

# 3. Test avec configuration par défaut
kitty --config NONE

# 4. Vérifier configuration
kitty --debug-config

# 5. Supprimer config corrompue
mv ~/.config/kitty ~/.config/kitty.backup
# Relancer le script option 7
```

### ❌ Police Nerd Font manquante

**Symptômes :**
- Caractères �� dans le terminal
- Icônes non affichées dans P10k

**Solutions :**
```bash
# 1. Vérifier polices installées
fc-list | grep -i "nerd\|jetbrains"

# 2. Réinstaller polices Nerd Font
sudo pacman -S ttf-jetbrains-mono-nerd ttf-meslo-nerd

# 3. Mise à jour cache polices
fc-cache -fv

# 4. Redémarrer Kitty
# 5. Vérifier config Kitty
grep font_family ~/.config/kitty/kitty.conf
```

### ❌ zsh ne démarre pas par défaut

**Symptômes :**
- Toujours dans bash après installation
- `echo $SHELL` retourne `/bin/bash`

**Solutions :**
```bash
# 1. Vérifier shell actuel
echo $SHELL
chsh -l

# 2. Changer shell par défaut
chsh -s $(which zsh)

# 3. Si erreur permissions :
sudo chsh -s $(which zsh) votre_utilisateur

# 4. Redémarrer session complètement
# Déconnexion/reconnexion ou reboot

# 5. Vérifier changement
echo $SHELL
ps -p $
```

### ❌ Powerlevel10k ne s'affiche pas

**Symptômes :**
- Prompt bash/zsh basique
- Pas d'icônes ni couleurs P10k

**Solutions :**
```bash
# 1. Vérifier thème dans .zshrc
grep ZSH_THEME ~/.zshrc

# 2. Vérifier installation P10k
ls ~/.oh-my-zsh/custom/themes/powerlevel10k

# 3. Réinstaller P10k si manquant
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
    ~/.oh-my-zsh/custom/themes/powerlevel10k

# 4. Reconfigurer P10k
p10k configure

# 5. Recharger zsh
exec zsh
```

### ❌ Fastfetch erreur au démarrage

**Symptômes :**
```bash
fastfetch: command not found
JSON parse error in config
```

**Solutions :**
```bash
# 1. Vérifier installation
which fastfetch
pacman -Q fastfetch

# 2. Installer depuis AUR si manquant
yay -S fastfetch

# 3. Test config
fastfetch --config ~/.config/fastfetch/config.jsonc

# 4. Utiliser config par défaut si erreur JSON
fastfetch --config none

# 5. Recréer configuration
rm ~/.config/fastfetch/config.jsonc
# Relancer script option 9
```

## 💾 Problèmes BTRFS

### ❌ Disques BTRFS non détectés

**Symptômes :**
```bash
[WARNING] Aucun disque BTRFS détecté
Disques visibles dans lsblk mais pas détectés
```

**Solutions :**
```bash
# 1. Vérification manuelle
sudo blkid | grep btrfs
lsblk -f | grep btrfs
sudo btrfs filesystem show

# 2. Forcer détection périphériques
sudo partprobe
sudo udevadm trigger
sudo udevadm settle

# 3. Si BTRFS corrompu, réparer
sudo btrfs check --repair /dev/sdX

# 4. Réinstaller outils BTRFS
sudo pacman -S btrfs-progs

# 5. Test montage manuel
sudo mkdir /mnt/test
sudo mount /dev/sdX /mnt/test
df -h | grep test
sudo umount /mnt/test
```

### ❌ Erreur de montage BTRFS

**Symptômes :**
```bash
mount: /mnt/nas: mount(2) system call failed
wrong fs type, bad option, bad superblock
```

**Solutions :**
```bash
# 1. Vérifier filesystem
sudo btrfs check /dev/sdX

# 2. Si erreurs détectées, réparer (ATTENTION: sauvegarde!)
sudo btrfs check --repair /dev/sdX

# 3. Vérifier fstab
sudo grep btrfs /etc/fstab

# 4. Test montage manuel avec options différentes
sudo mount -t btrfs -o defaults /dev/sdX /mnt/test

# 5. Vérifier permissions point de montage
ls -ld /mnt/nas
sudo chmod 755 /mnt/nas
```

### ❌ Performance BTRFS dégradée

**Symptômes :**
- Lenteur accès fichiers
- Latence écriture élevée

**Solutions :**
```bash
# 1. Vérifier fragmentation
sudo btrfs filesystem defragment -v /mnt/nas

# 2. Balance si nécessaire
sudo btrfs balance start -dusage=50 /mnt/nas

# 3. Vérifier espace libre (garder 15-20%)
sudo btrfs filesystem usage /mnt/nas

# 4. Activer compression si pas fait
sudo mount -o remount,compress=zstd:3 /mnt/nas

# 5. Scrub pour vérifier intégrité
sudo btrfs scrub start /mnt/nas
sudo btrfs scrub status /mnt/nas
```

## 🔧 Problèmes système généraux

### ❌ Services systemd non actifs

**Symptômes :**
```bash
Failed to start service
Unit not found
```

**Solutions :**
```bash
# 1. Vérifier status détaillé
systemctl status nom_service
journalctl -u nom_service

# 2. Réactiver service
sudo systemctl daemon-reload
sudo systemctl enable --now nom_service

# 3. Pour services utilisateur
systemctl --user enable nom_service
systemctl --user start nom_service

# 4. Services importants du script
sudo systemctl enable gamemode bluetooth NetworkManager ufw
```

### ❌ Variables d'environnement manquantes

**Symptômes :**
- Optimisations gaming non actives
- Applications ne trouvent pas bibliothèques

**Solutions :**
```bash
# 1. Vérifier variables actuelles
env | grep -E "(WINE|DXVK|GL_SHADER)"

# 2. Source manuel du bashrc
source ~/.bashrc

# 3. Ajouter à .zshrc si manquant
echo 'source ~/.bashrc' >> ~/.zshrc

# 4. Redémarrer session
exec zsh
```

## 📊 Outils de diagnostic avancés

### Collecte d'informations système
```bash
#!/bin/bash
# Script de diagnostic automatique

echo "=== DIAGNOSTIC SYSTÈME ==="
echo "Date: $(date)"
echo "Utilisateur: $USER"
echo "Shell: $SHELL"
echo ""

echo "=== DISTRIBUTION ==="
cat /etc/os-release | head -5
echo ""

echo "=== MATÉRIEL ==="
lscpu | head -10
lsmem | head -5
lspci | grep -E "(VGA|Audio)"
echo ""

echo "=== STOCKAGE ==="
df -h
lsblk -f
echo ""

echo "=== RÉSEAU ==="
ip addr show | grep -E "(inet |state UP)"
ping -c 1 8.8.8.8 >/dev/null 2>&1 && echo "Internet: OK" || echo "Internet: ERREUR"
echo ""

echo "=== SERVICES ==="
systemctl is-active NetworkManager bluetooth gamemode ufw
echo ""

echo "=== GAMING ==="
which steam lutris 2>/dev/null || echo "Clients gaming non installés"
pacman -Q | grep -E "(mangohud|gamemode)" 2>/dev/null || echo "Outils performance non installés"
echo ""

echo "=== TERMINAL ==="
which kitty zsh fastfetch 2>/dev/null || echo "Terminal moderne non installé"
echo ""

echo "=== BTRFS ==="
sudo btrfs filesystem show 2>/dev/null || echo "Pas de BTRFS détecté"
echo ""

echo "=== LOG RÉCENT ==="
tail -10 /tmp/endeavour_unified_setup.log 2>/dev/null || echo "Pas de log trouvé"
```

### Script de réparation d'urgence
```bash
#!/bin/bash
# Réparation automatique problèmes courants

echo "=== RÉPARATION D'URGENCE ==="

# Réparer permissions
sudo chown $USER:users $HOME -R 2>/dev/null
chmod 755 $HOME

# Nettoyer caches
sudo pacman -Scc --noconfirm
yay -Ycc --noconfirm 2>/dev/null

# Reconfigurer services
sudo systemctl daemon-reload
sudo systemctl enable NetworkManager bluetooth

# Recréer liens symboliques cassés
find $HOME -type l -! -exec test -e {} \; -delete 2>/dev/null

# Réinstaller paquets critiques
sudo pacman -S --noconfirm base-devel git curl wget

echo "Réparation terminée. Redémarrez si nécessaire."
```

## 🆘 Support communautaire

### Où obtenir de l'aide
1. **GitHub Issues** : [[Signaler un bug spécifique](https://github.com/costamorica/endeavour-unified-setup/issues)](https://github.com/costamorica/endeavour-unified-setup/issues)
2. **GitHub Discussions** : [[Questions générales et discussion](https://github.com/costamorica/endeavour-unified-setup/discussions)](https://github.com/costamorica/endeavour-unified-setup/discussions)
3. **EndeavourOS Forum** : [[Support communauté EndeavourOS](https://forum.endeavouros.com/)](https://forum.endeavouros.com)
4. **Arch Linux Wiki** : [[Documentation technique](https://wiki.archlinux.org/)](https://wiki.archlinux.org)

### Informations à fournir pour le support
```bash
# Exécuter et partager la sortie :
uname -a
cat /etc/os-release
tail -50 /tmp/endeavour_unified_setup.log
systemctl status --failed
```

### Template de rapport de bug
```markdown
**Description du problème :**
[Description claire du problème]

**Étapes pour reproduire :**
1. 
2. 
3. 

**Comportement attendu :**
[Ce qui devrait se passer]

**Comportement actuel :**
[Ce qui se passe réellement]

**Informations système :**
- Distribution : [EndeavourOS/Arch]
- Kernel : [uname -r]
- Option du script utilisée : [1-13]

**Log d'erreur :**
```
[Coller le log pertinent]
```
```

---

**🛠️ La plupart des problèmes ont une solution !** N'hésitez pas à consulter les logs et tester les solutions proposées. La communauté est là pour vous aider si nécessaire.