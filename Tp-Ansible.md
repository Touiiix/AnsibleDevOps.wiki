# TP Ansible : Déploiement automatisé d'un portail Intranet

**Objectif :** Mettre en pratique les concepts fondamentaux d'Ansible (inventaire, configuration, modules, variables, *facts*, *handlers* et idempotence) en automatisant le déploiement d'un serveur web sur un port personnalisé.

---

## Travail demandé

### 1. Initialiser l'espace de travail
* Créez un dossier nommé `tp-ansible` dans votre répertoire personnel (`~/tp-ansible`) et placez-vous à l'intérieur.
* Créez un fichier `inventory.ini` contenant un groupe `[intranet]` avec votre machine locale (`localhost ansible_connection=local`).
* Créez un fichier `ansible.cfg` qui pointe automatiquement vers `inventory.ini`.

### `ansible.cfg`
```ini
[defaults]
inventory = inventory.ini
interpreter_python = auto_silent
deprecation_warnings = False
```

### `inventory.ini`
```ini
[intranet]
localhost ansible_connection=local
```

### 2. Créer le playbook `tp_intranet.yml`
Le playbook doit cibler le groupe `intranet`, s'exécuter avec les droits administrateur (`become: true`) et définir trois variables :
* `nom_entreprise`: `"TechNova"`
* `contact_support`: `"support@technova.local"`
* `port_web`: `8080`

### 3. Implémenter les 5 tâches suivantes
* **Tâche 1 — Paquets :** Installer en une seule tâche les paquets `nginx` et `curl` (avec mise à jour du cache `apt`).
* **Tâche 2 — Répertoire :** Créer le dossier `/var/www/intranet` avec les permissions `"0755"` (module `ansible.builtin.file`).
* **Tâche 3 — Page web :** Générer le fichier `/var/www/intranet/index.html` (module `ansible.builtin.copy`) affichant :
  * Le nom de l'entreprise (via votre variable `nom_entreprise`),
  * Le nom d'hôte et la distribution de la machine (via les *facts* Ansible `ansible_hostname` et `ansible_distribution`),
  * L'adresse mail du support (via votre variable `contact_support`).
* **Tâche 4 — Configuration Nginx :** Créer le fichier `/etc/nginx/conf.d/intranet.conf` avec le contenu ci-dessous, en utilisant votre variable `{{ port_web }}` :
  ```nginx
  server {
      listen {{ port_web }};
      root /var/www/intranet;
      index index.html;
      location / {
          try_files $uri$uri/ =404;
      }
  }
  ```
  *Contrainte :* Cette tâche doit déclencher un **handler** nommé `Redemarrer Nginx` uniquement lorsque ce fichier est créé ou modifié.
* **Tâche 5 — Service :** Vérifier que le service `nginx` est bien démarré (`state: started`).

### 4. Valider votre travail (Critères de réussite)
1. Vérifier la syntaxe avec `ansible-playbook tp_intranet.yml --syntax-check`.
2. Exécuter `ansible-playbook tp_intranet.yml` (ajoutez `-K` si votre système demande votre mot de passe `sudo`) et vérifier que le bilan affiche `failed=0`.
3. Vérifier que le portail répond sur **`http://localhost:8080`** (via votre navigateur ou `curl http://localhost:8080`).
4. **Test d'idempotence :** Relancer une deuxième fois `ansible-playbook tp_intranet.yml` et vérifier que le récapitulatif affiche **`changed=0`**.

---
