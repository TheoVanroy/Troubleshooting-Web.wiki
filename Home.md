
# Toubshooting-Web 

- Auteur(s) :  Théo Vanroy 
- Date : 05-01-2026
- Usage des IAGs : 

Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème, ...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).  


## Rapport d’incident – Serveur Web Woodytoys

### 1. Présentation de l’infrastructure

Le réseau de l’entreprise **Woodytoys** est composé des éléments suivants :

* un serveur **DHCP** basé sur *dhcpd* ;
* un serveur **DNS résolveur** ;
* un **serveur de noms interne (NS)** ;
* un **serveur web** hébergeant les services HTTP ;
* deux postes clients configurés en DHCP : **Direction** et **Atelier**.

Le serveur web héberge deux sites distincts :

* **[[www.woodytoys.lab](http://www.woodytoys.lab/)](http://www.woodytoys.lab)** : site principal de l’entreprise ;
* **blog.woodytoys.lab** : blog associé.

---

### 2. Description de l’anomalie

Suite à une opération de maintenance récente réalisée par un stagiaire, un dysfonctionnement a été signalé.

**Symptôme principal :**
Lorsque l’on accède à l’adresse **blog.woodytoys.lab**, c’est le site principal qui s’affiche au lieu du blog.

L’objectif est donc d’identifier la cause de ce comportement et d’y remédier.

---

### 3. Analyse et vérifications effectuées

#### 3.1 Fonctionnement du DHCP

Sur le poste **Direction**, la commande suivante est exécutée :

```bash
ip a
```

➡️ Le poste reçoit correctement une adresse IP dans le bon réseau.
👉 Le service DHCP est opérationnel.

---

#### 3.2 Résolution DNS

Test de résolution du nom du site principal :

```bash
ping www.woodytoys.lab
```

➡️ La résolution DNS aboutit correctement.
👉 Le service DNS fonctionne comme attendu.

---

#### 3.3 Accès au site principal

Test HTTP du site principal :

```bash
links http://www.woodytoys.lab
```

➡️ Le site principal s’affiche normalement.
👉 Le serveur web est bien fonctionnel.

---

#### 3.4 Accès au blog

Test HTTP du blog :

```bash
links http://blog.woodytoys.lab
```

➡️ Le site principal s’affiche à la place du blog.
❌ Le comportement observé est incorrect.

---

#### 3.5 Analyse des ports en écoute

Sur le serveur web, la commande suivante est lancée :

```bash
netstat -nltpu
```

➡️ Les ports **80** et **8000** sont ouverts.
⚠️ Le port 8000 n’est pas destiné à un accès utilisateur classique.

---

#### 3.6 Test du blog sur le port 8000

```bash
links http://blog.woodytoys.lab:8000
```

➡️ Le blog s’affiche correctement uniquement via le port 8000.
❌ Cette solution n’est pas acceptable pour un usage normal.

---

### 4. Outils utilisés lors du diagnostic

| Outil       | Utilisation                         | Objectif                             |
| ----------- | ----------------------------------- | ------------------------------------ |
| Wireshark   | Analyse du trafic réseau            | Vérifier les échanges client/serveur |
| ping        | Test de connectivité et DNS         | Validation de la résolution de noms  |
| ip a        | Vérification de la configuration IP | Adresse correcte via DHCP            |
| netstat     | Inspection des ports ouverts        | Identifier les services actifs       |
| links       | Test d’accès HTTP                   | Vérifier le site affiché             |
| Logs Apache | Analyse des erreurs serveur         | Contrôle des VirtualHosts            |

---

### 5. Diagnostic

**Constat principal :**

* Le blog est accessible uniquement lorsqu’on précise le port **8000**.

**Analyse :**

* Le serveur Apache utilise une **virtualisation par port** au lieu d’une **virtualisation par nom**.
* Or, le protocole HTTP standard repose sur le **port 80** avec des VirtualHosts différenciés par le nom de domaine.

---

### 6. Solution mise en œuvre

Le fichier de configuration Apache suivant a été modifié :

```text
/etc/apache2/sites-available/blog-woodytoys-lab.conf
```

**Correction appliquée :**

* Remplacement du port **8000** par le port **80** dans la directive `<VirtualHost>`.

Cette modification permet à Apache de distinguer correctement les sites en fonction du nom de domaine.

---

### 7. Vérification après correction

Test final :

```bash
links http://blog.woodytoys.lab
```

➡️ Le blog s’affiche correctement sans préciser de port.
✅ Le problème est résolu.

---

### 8. Conclusion

Le dysfonctionnement provenait d’une **mauvaise configuration des VirtualHosts Apache**, basée sur une virtualisation par port.

La correction apporte :

* un accès standard via le port 80 ;
* une meilleure transparence pour les utilisateurs ;
* une configuration conforme aux bonnes pratiques du service HTTP.

---

Si tu veux, je peux aussi :

* simplifier encore le texte,
* le rendre plus **académique**,
* ou l’adapter pour un **rapport d’examen ou de labo**.