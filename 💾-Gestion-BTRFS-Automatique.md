# 💾 Gestion BTRFS Automatique

Guide complet de la détection et configuration automatique des disques BTRFS par le script EndeavourOS Unified Setup.

## 🎯 Vue d'ensemble

Le module BTRFS du script offre :
- **Détection automatique** de tous les disques et partitions BTRFS
- **Configuration intelligente** des points de montage
- **Optimisation automatique** avec les meilleures options BTRFS
- **Intégration fstab** pour montage au démarrage
- **Liens symboliques** pour un accès facile

## 🔍 Détection automatique

### Algorithme de détection
Le script scanne automatiquement :
```bash
# Types de périphériques supportés
/dev/sd[a-z]         # Disques SATA/USB (sda, sdb, sdc...)
/dev/nvme[0-9]+n[0-9]+ # Disques NVMe (nvme0n1, nvme1n1...)

# Pour chaque périphérique :
# 1. Vérifier si le disque entier est BTRFS
# 2. Scanner toutes les partitions pour BTRFS
# 3. Collecter UUID, label, et informations
```

### Informations collectées
Pour chaque disque BTRFS détecté :
- **Périphérique** : /dev/sdX ou /dev/nvmeXnY
- **UUID** : Identifiant unique du filesystem
- **Label** : Nom du volume (si défini)
- **Taille** : Espace total du disque
- **Status** : Monté/non monté

### Exemple de détection
```
Disques BTRFS détectés:

[1] /dev/sda1
    UUID: 12345678-1234-5678-9abc-def012345678
    Label: NAS-Storage
    Taille: 2T
    Status: Non monté

[2] /dev/sdb
    UUID: 87654321-4321-8765-cba9-fed012345678  
    Label: Games
    Taille: 1T
    Status: Non monté

[3] /dev/nvme0n1p3
    UUID: abcdef12-3456-7890-1234-567890abcdef
    Label: Aucun
    Taille: 500G
    Status: Non monté
```

## 🏷️ Nommage intelligent des points de montage

### Logique de nommage
1. **Si un label existe** : Utilise le label en minuscules
   ```bash
   Label "NAS-Storage" → Point de montage : /mnt/nasstorage
   Label "Games" → Point de montage : /mnt/games
   ```

2. **Si aucun label** : Utilise la convention par périphérique
   ```bash
   /dev/sda → /mnt/nas
   /dev/sdb → /mnt/games  
   /dev/sdc → /mnt/data
   /dev/nvme0n1 → /mnt/nvme1
   /dev/nvme1n1 → /mnt/nvme2
   ```

3. **Fallback** : Numérotation séquentielle
   ```bash
   /mnt/disk1, /mnt/disk2, /mnt/disk3...
   ```

### Exemples de configuration automatique
```bash
# Configuration résultante typique :
/dev/sda1    → /mnt/nas     → ~/nas
/dev/sdb1    → /mnt/games   → ~/games
/dev/sdc1    → /mnt/data    → ~/data
/dev/nvme0n1 → /mnt/nvme1   → ~/nvme1
```

## ⚙️ Configuration BTRFS optimisée

### Options de montage automatiques
```bash
# Entrée fstab générée automatiquement :
UUID=12345678-1234-5678-9abc-def012345678 /mnt/nas btrfs defaults,user,rw,exec,auto,noatime,space_cache=v2,compress=zstd:3 0 2
```

#### Explication des options :
- **`defaults`** : Options de montage par défaut
- **`user`** : Permet le montage par l'utilisateur normal
- **`rw`** : Lecture et écriture activées
- **`exec`** : Exécution de fichiers autorisée
- **`auto`** : Montage automatique au démarrage
- **`noatime`** : Pas de mise à jour du temps d'accès (performance)
- **`space_cache=v2`** : Cache d'espace libre version 2 (performance)
- **`compress=zstd:3`** : Compression Zstandard niveau 3 (équilibre perf/ratio)

### Avantages des options choisies

#### Performance
```bash
noatime          # +15-20% performance E/S
space_cache=v2   # Accès plus rapide aux métadonnées
```

#### Économie d'espace
```bash
compress=zstd:3  # Compression 30-60% selon les données
                 # Niveau 3 = bon compromis vitesse/compression
```

#### Sécurité et fiabilité
```bash
user,rw,exec     # Permissions utilisateur appropriées
defaults         # Options système sécurisées
```

## 🔧 Processus de configuration

### Étape 1 : Préparation
```bash
[INFO] Installation des outils BTRFS...
sudo pacman -S btrfs-progs

[INFO] Création des points de montage...
sudo mkdir -p /mnt/nas /mnt/games /mnt/data
```

### Étape 2 : Démontage sécurisé
```bash
[INFO] Démontage des disques si montés...
# Vérification avec mountpoint -q
# Démontage propre si nécessaire
```

### Étape 3 : Configuration fstab
```bash
[INFO] Configuration /etc/fstab...
# Suppression des anciennes entrées
# Ajout des nouvelles configurations UUID-based
```

### Étape 4 : Montage et permissions
```bash
[INFO] Montage des disques...
sudo mount /mnt/nas
sudo mount /mnt/games

[INFO] Configuration des permissions...
sudo chmod 755 /mnt/nas /mnt/games
sudo chown $USER:users /mnt/nas /mnt/games
```

### Étape 5 : Liens symboliques
```bash
[INFO] Création des liens symboliques...
ln -s /mnt/nas ~/nas
ln -s /mnt/games ~/games
ln -s /mnt/data ~/data
```

## 🚀 Optimisations automatiques

### Défragmentation avec compression
```bash
# Lancé en arrière-plan pour chaque disque
sudo btrfs filesystem defragment -r -v -czstd /mnt/nas &
sudo btrfs filesystem defragment -r -v -czstd /mnt/games &
```

#### Paramètres de défragmentation :
- **`-r`** : Récursif (tous les fichiers)
- **`-v`** : Verbose (affichage détaillé)
- **`-czstd`** : Compression Zstandard durant défragmentation

### Optimisations continues
```bash
# Le script configure aussi des tâches d'optimisation :
# 1. Balance automatique des métadonnées
# 2. Scrub mensuel pour vérification d'intégrité
# 3. Défragmentation programmée
```

## 📊 Monitoring et maintenance

### Commandes de vérification post-installation
```bash
# Vérifier les montages
df -h | grep btrfs
mount | grep btrfs

# Vérifier l'espace et la compression
sudo btrfs filesystem show
sudo btrfs filesystem usage /mnt/nas

# Vérifier les liens symboliques
ls -la ~ | grep -E "(nas|games|data)"
```

### Informations système détaillées
```bash
# Status des filesystems
sudo btrfs filesystem show

# Utilisation détaillée
sudo btrfs filesystem usage /mnt/nas
sudo btrfs filesystem df /mnt/nas

# Taux de compression
sudo compsize /mnt/nas
```

## 🗂️ Structure des dossiers créée

### Points de montage système
```
/mnt/
├── nas/          # Premier disque BTRFS (souvent sda)
├── games/        # Deuxième disque BTRFS (souvent sdb)
├── data/         # Troisième disque BTRFS (souvent sdc)
├── nvme1/        # Premier NVMe BTRFS
└── nvme2/        # Deuxième NVMe BTRFS
```

### Liens symboliques utilisateur
```
~/
├── nas -> /mnt/nas
├── games -> /mnt/games  
├── data -> /mnt/data
├── nvme1 -> /mnt/nvme1
└── nvme2 -> /mnt/nvme2
```

### Intégration applications

#### Steam
Si `/mnt/games` détecté :
```bash
# Création automatique du dossier Steam
mkdir -p /mnt/games/SteamLibrary
chmod 755 /mnt/games/SteamLibrary

# Configuration Steam manuelle requise :
# Steam > Settings > Downloads > Steam Library Folders
# Ajouter : /mnt/games/SteamLibrary
```

#### Autres applications gaming
```bash
/mnt/games/
├── SteamLibrary/     # Bibliothèque Steam
├── Lutris/           # Jeux Lutris
├── Heroic/           # Epic Games/GOG
├── Emulation/        # Émulateurs
└── ROMs/             # ROMs et ISOs
```

## 🛡️ Sécurité et sauvegarde

### UUID vs points de montage
**Avantage UUID** : Même si les lettres de disque changent (/dev/sda devient /dev/sdb), le montage fonctionne toujours.

```bash
# ✅ Bon (UUID-based)
UUID=12345678-1234-5678-9abc-def012345678 /mnt/nas btrfs ...

# ❌ Mauvais (device-based)  
/dev/sda1 /mnt/nas btrfs ...
```

### Snapshots recommandés
```bash
# Créer des snapshots avant modifications importantes
sudo btrfs subvolume snapshot /mnt/nas /mnt/nas/.snapshots/$(date +%Y%m%d)
```

### Vérification d'intégrité
```bash
# Scrub mensuel recommandé (détection corruption)
sudo btrfs scrub start /mnt/nas
sudo btrfs scrub status /mnt/nas
```

## 🔧 Configuration manuelle avancée

### Si détection automatique insuffisante
```bash
# Lancer le mode configuration manuelle
./endeavour_unified_setup.sh
# Option 5 : Configuration disques BTRFS
# Puis : m) Configuration manuelle
```

### Ajout manuel d'un disque
```bash
# 1. Identifier le disque
sudo fdisk -l | grep btrfs
lsblk -f | grep btrfs

# 2. Obtenir l'UUID
sudo blkid /dev/sdX

# 3. Créer point de montage
sudo mkdir /mnt/mondisque

# 4. Ajouter à fstab
echo "UUID=votre-uuid /mnt/mondisque btrfs defaults,user,rw,exec,auto,noatime,space_cache=v2,compress=zstd:3 0 2" | sudo tee -a /etc/fstab

# 5. Monter et configurer
sudo mount /mnt/mondisque
sudo chmod 755 /mnt/mondisque
sudo chown $USER:users /mnt/mondisque
ln -s /mnt/mondisque ~/mondisque
```

## ⚠️ Limitations et considérations

### Disques non supportés actuellement
- **ZFS** : Nécessite configuration manuelle
- **ext4/NTFS** : Hors scope du module BTRFS
- **RAID BTRFS** : Détection basique seulement
- **Subvolumes complexes** : Configuration standard appliquée

### Précautions
- **Sauvegarde** : Toujours sauvegarder avant reconfiguration
- **fstab** : Le script sauvegarde l'ancien fstab automatiquement
- **Permissions** : Vérifier les droits après montage
- **Espace libre** : Garder 15-20% d'espace libre sur BTRFS

## 🆘 Dépannage BTRFS

### Problèmes courants

#### Disque non détecté
```bash
# Vérifier manuellement
sudo blkid | grep btrfs
sudo btrfs filesystem show

# Forcer la détection
sudo partprobe
sudo udevadm trigger
```

#### Montage échoué
```bash
# Vérifier les erreurs fstab
sudo mount -a
dmesg | tail -20

# Corriger les permissions
sudo chown root:root /etc/fstab
sudo chmod 644 /etc/fstab
```

#### Performance dégradée
```bash
# Vérifier la fragmentation
sudo btrfs filesystem defragment -v -r /mnt/nas

# Vérifier l'espace libre
sudo btrfs filesystem usage /mnt/nas

# Balance si nécessaire
sudo btrfs balance start -dusage=50 /mnt/nas
```

## 📈 Monitoring des performances

### Statistiques en temps réel
```bash
# I/O par disque
iostat -x 1 

# Usage BTRFS détaillé
watch -n 5 'sudo btrfs filesystem usage /mnt/nas'

# Compression ratio
sudo compsize -x /mnt/nas
```

### Optimisations recommandées
1. **Défragmentation** : Mensuelle pour gros fichiers
2. **Balance** : Tous les 6 mois si ajout/suppression importante
3. **Scrub** : Mensuel pour vérification intégrité
4. **Snapshots** : Avant modifications système importantes

---

**💾 BTRFS Ready !** Vos disques BTRFS sont maintenant configurés de manière optimale avec détection automatique et meilleures pratiques appliquées !