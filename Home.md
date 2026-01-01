
# Toubshooting-Web 

- Auteur(s) :  Théo Vanroy 
- Date : 05-01-2026
- Usage des IAGs : correction orthographe


## Rapport d’incident – Serveur Web Woodytoys

### 1. Présentation du problème

Le serveur web héberge deux sites distincts :

* **[[www.woodytoys.lab](http://www.woodytoys.lab/)](http://www.woodytoys.lab)** : site principal de l’entreprise ;
* **blog.woodytoys.lab** : blog associé.

---

### 2. Description de l’anomalie

Suite à une opération de maintenance récente réalisée par un stagiaire, un dysfonctionnement a été signalé.

**Problème principal :**
Lorsque l’on accède à l’adresse **blog.woodytoys.lab**, c’est le site principal qui s’affiche au lieu du blog.

L’objectif est donc d’identifier la cause du problème et de trouver les solutions pour y remédier.

---

### 3. Analyse et vérifications effectuées

#### 3.1 Fonctionnement du DHCP

Sur le poste **Direction**, la commande suivante est exécutée :

```bash
ip a
```
<img width="899" height="612" alt="image" src="https://github.com/user-attachments/assets/65b6d90f-bffa-49d2-bc9f-609d51248789" />

Le poste reçoit correctement une adresse IP dans le bon réseau.
Le service DHCP est opérationnel.

---

#### 3.2 Résolution DNS

Test de résolution du nom du site principal :

```bash
ping www.woodytoys.lab
```
<img width="657" height="206" alt="image" src="https://github.com/user-attachments/assets/4871627d-b93c-4006-a461-7a1994f07905" />

La résolution DNS aboutit correctement.
Le service DNS fonctionne comme attendu.

---

#### 3.3 Accès au site principal

Test HTTP du site principal :

```bash
links http://www.woodytoys.lab
```
<img width="797" height="539" alt="image" src="https://github.com/user-attachments/assets/d755714c-be0d-4445-870a-1cf84dbecda0" />


Le site principal s’affiche normalement.
Le serveur web est bien fonctionnel.

---

Test HTTP du blog :

```bash
links http://blog.woodytoys.lab
```
<img width="819" height="562" alt="image" src="https://github.com/user-attachments/assets/5699d981-eb51-432f-b9c5-504f63f2327e" />

Le site principal s’affiche à la place du blog.
Le comportement observé est incorrect.

---

#### 3.5 Analyse des ports en écoute

Sur le serveur web, la commande suivante est lancée :

```bash
netstat -nltpu
```
<img width="754" height="171" alt="image" src="https://github.com/user-attachments/assets/6e13c78b-ffc0-474d-82a3-bb3cdf8aac20" />

Les ports **80** et **8000** sont ouverts.
Le port 8000 n’est pas destiné à un accès utilisateur classique.

---

#### 3.6 Test du blog sur le port 8000

```bash
links http://blog.woodytoys.lab:8000
```
<img width="806" height="457" alt="image" src="https://github.com/user-attachments/assets/f224ae33-347b-419a-8f96-d740ed69533e" />

Le blog s’affiche correctement uniquement via le port 8000.
Cette solution n’est pas acceptable pour un usage normal.

---

### 4. Outils utilisés lors du diagnostic

| Outil       | Utilisation                         | Objectif                             |
| ----------- | ----------------------------------- | ------------------------------------ |
| ping        | Test de connectivité et DNS         | Validation de la résolution de noms  |
| ip a        | Vérification de la configuration IP | Adresse correcte via DHCP            |
| netstat     | Inspection des ports ouverts        | Identifier les services actifs       |
| links       | Test d’accès HTTP                   | Vérifier le site affiché             |

---

### 5. Diagnostic

**Constat principal :**

* Le blog est accessible uniquement lorsqu’on précise le port **8000**.

**Analyse :**

* Le serveur Apache utilise une **virtualisation par port** au lieu d’une **virtualisation par nom**.
* Or, le protocole HTTP standard repose sur le **port 80** avec des VirtualHosts différenciés par le nom de domaine.

---

### 6. Solution mise en œuvre et vérification

Le fichier de configuration Apache suivant a été modifié :

```text
/etc/apache2/sites-available/blog-woodytoys-lab.conf
```

**Correction appliquée :**

* Remplacement du port **8000** par le port **80** dans la directive `<VirtualHost>`.

Cette modification permet à Apache de distinguer correctement les sites en fonction du nom de domaine.

---

Test final :

```bash
links http://blog.woodytoys.lab
```

Le blog s’affiche correctement sans préciser de port.
Le problème est résolu.

---

### 7. Conclusion

Le dysfonctionnement provenait d’une **mauvaise configuration des VirtualHosts Apache**, basée sur une virtualisation par port.

La correction apporte :

* un accès standard via le port 80 ;
* une meilleure transparence pour les utilisateurs ;
* une configuration conforme aux bonnes pratiques du service HTTP.
