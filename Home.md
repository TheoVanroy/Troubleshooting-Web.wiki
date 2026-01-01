
# <TroubleShooting 1>

- Auteur(s) :  Théo Vanroy
- Date : 26-11-2025
- Usage des IAGs : 

Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème, ...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).  


## 1. Bug Report

Le problème rencontré par le client dans la première situation est l’impossibilité de ping google (ping [www.google.com](http://www.google.com/) =>Temporary failure in name resolution)

<img width="1078" height="69" alt="image" src="https://github.com/user-attachments/assets/b9fcba06-9a9b-49d8-bff0-86404175d4ae" />

 
## 2. Collecte des symptômes

Lorsqu’on effectuait un ping vers [www.google.com](http://www.google.com/)
, aucune communication ne sortait réellement du réseau local. On pouvait clairement s’en rendre compte grâce à une capture réalisée avec Wireshark, qui montrait qu’aucun paquet n’était émis vers l’extérieur et qu’aucune réponse ne revenait non plus. Cela indiquait que la machine n’arrivait pas à atteindre Internet à cause d’un problème de configuration en amont.

<img width="1031" height="342" alt="image" src="https://github.com/user-attachments/assets/24ce4103-4cf0-4330-ac01-0a291df73f80" />


De plus, lorsque l’on exécutait la commande dig google.com, une erreur apparaissait systématiquement. Le message indiquait que la récursion n’était pas disponible — “;; WARNING: recursion requested but not available” — ce qui confirmait que le résolveur n’était pas en mesure d’interroger d’autres serveurs DNS pour obtenir la réponse.

Outils principaux: 

- Wireshark,
- named -g,
- ping,

## 3. Identification et description du problème 

L’erreur provenait du fichier de configuration **/etc/bind/named.conf** utilisé par le résolveur DNS. En l’examinant attentivement, on s’est rendu compte qu’une adresse IP renseignée à l’intérieur du fichier était incorrecte. Le réseau avait été défini avec l’adresse **192.168.1.0**, ce qui ne correspondait pas à la réalité de l’infrastructure. En effet, l’adresse correcte du réseau local est **192.168.0.0**, et cette incohérence entraînait un dysfonctionnement du service DNS. Une fois l’adresse corrigée, la configuration du résolveur a pu fonctionner normalement.


## 4. Proposition de solution 

Pour corriger ce problème, il faut d’intervenir directement dans le fichier de configuration /etc/bind/named.conf, utilisé par le résolveur DNS. Plus précisément, il faut modifier la première adresse indiquée dans l’option allow-recursion, car celle-ci contenait une IP incorrecte. Il suffit de remplacer l’adresse 192.168.1.0, qui avait été renseignée par erreur, par l’adresse correcte 192.168.0.0, correspondant réellement au réseau utilisé.

<img width="1042" height="737" alt="image" src="https://github.com/user-attachments/assets/f84a44ac-31c2-41b3-a4a6-9f0b652b0e2c" />

<img width="786" height="366" alt="image" src="https://github.com/user-attachments/assets/b7e0b3cc-46ba-4df1-a32b-a05c37c3b74a" />


Une fois la modification effectuée, il est indispensable d’enregistrer les changements dans le fichier, par exemple en utilisant le raccourci Ctrl + O si l’on édite avec nano. Après la sauvegarde, il faut terminer le processus associé à named.conf afin de redémarrer immédiatement le service named, ce qui permet au résolveur DNS de prendre en compte la nouvelle configuration et de fonctionner correctement.

<img width="957" height="617" alt="image" src="https://github.com/user-attachments/assets/44f606ee-8d4e-4c7e-96cc-7ff2e2ac13a8" />
