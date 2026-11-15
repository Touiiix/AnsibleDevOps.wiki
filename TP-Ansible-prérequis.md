# Guide d'installation d'Ansible (Windows, Linux et macOS)

avant de commencer :Ansible nécessite un environnement Linux ou macOS avec Python 3. Il ne s'installe pas nativement dans PowerShell ou l'invite de commandes Windows, mais s'exécute très facilement sur Windows grâce à WSL.

---

## 1. Installation sur Windows (via WSL 2 + Ubuntu)

### Étape 1 : Activer WSL 2 et installer Ubuntu
1. Allez dans powershell en tant qu'administateur.
2. Exécutez la commande suivante :
   ```powershell
   wsl --install -d Ubuntu
   ```
4. une fenêtre Ubuntu s'ouvre automatiquement : choisissez un **nom d'utilisateur Linux** et un **mot de passe**.

### Étape 2 : Se placer dans le répertoire Linux et mettre à jour Ubuntu
Dans le terminal Ubuntu, assurez-vous de travailler dans votre dossier personnel Linux (et non dans `/mnt/c/...`) :

```bash
cd ~
sudo apt update && sudo apt upgrade -y
```

### Étape 3 : Installer Ansible
Installez Ansible depuis le dépôt officiel :

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
```

*(Note : En cas d'erreur de virtualisation au démarrage d'Ubuntu, activez l'option **Intel VT-x** ou **AMD-V / SVM** dans le BIOS/UEFI de votre PC).*

---

## 2. Installation sur Linux

### Sur Ubuntu / Debian

* **Via le dépôt officiel PPA (Ubuntu) :**
  ```bash
  sudo apt update
  sudo apt install -y software-properties-common
  sudo add-apt-repository --yes --update ppa:ansible/ansible
  sudo apt install -y ansible
  ```

## 3. Installation sur macOS

### Option A — Via Homebrew (Méthode recommandée)
1. Ouvrez l'application **Terminal** (`Cmd + Espace`, puis tapez `Terminal`).
2. Si **Homebrew** n'est pas encore installé sur votre Mac, installez-le avec :
   ```bash
   /bin/bash -c "$(curl -fsSL [https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh](https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh))"
   ```
3. Installez Ansible :
   ```bash
   brew install ansible
   ```

### Option B — Via `pipx`
Si vous préférez isoler Ansible dans un environnement Python dédié :

```bash
brew install pipx
pipx ensurepath
source ~/.zshrc
pipx install --include-deps ansible
```

---

## 4. Vérifier que l'installation fonctionne (Tous systèmes)

Une fois l'installation terminée, exécutez ces deux commandes dans votre terminal (Ubuntu sous WSL, Linux ou macOS) :

1. **Vérifier la version installée :**
   ```bash
   ansible --version
   ```
   *Résultat attendu :* Affichage de la version `ansible [core 2.x.x]`, du chemin du fichier de configuration et de la version de Python.

2. **Tester le moteur Ansible en local :**
   ```bash
   ansible localhost -m ping
   ```
   *Résultat attendu :* Réponse en vert `localhost | SUCCESS => { "changed": false, "ping": "pong" }`.