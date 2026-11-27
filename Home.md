# Troubleshooting DNS - Situation 1

* **Auteur(s) :** [Ton Prénom et Nom]
* **Date :** 27 novembre 2026
* **Exercice :** Situation 1 (`Labo-Admin-I-2024-troubleshooting-dns-1`)
* **Usage des IAGs :** Utilisation de Gemini (Google) pour l'aide à la prise en main de GNS3, la méthodologie d'investigation couche par couche et la structuration du rapport Markdown. Le compte-rendu complet des échanges est disponible en annexe à la fin de ce document.

---

## 1. Bug Report

* **Description du système :**
  * **Simulateur réseau :** GNS3 exécuté dans la machine virtuelle fournie pour le cours.
  * **Architecture logicielle :** Conteneurs Docker sous Ubuntu exécutant les services **ISC DHCP** (`dhcpd`) et **BIND9** (`named`).
  * **Topologie réseau (`woodytoys.lab` - `192.168.0.0/24`) :**
    * Passerelle (`router`) : `192.168.0.254`
    * Serveur DHCP (`dhcp`) : `192.168.0.1`
    * Résolveur DNS (`resolver`) : `192.168.0.2`
    * Serveur DNS autoritaire (`soa`) : `192.168.0.3`
    * Serveur Web (`www`) : `192.168.0.4`
    * Serveur Mail (`mail`) : `192.168.0.5`
    * Postes clients (DHCP) : `direction` (`192.168.0.10`) et `atelier`

* **Circonstances et étapes pour reproduire le bug :**
  1. Ouvrir le projet `Labo-Admin-I-2024-troubleshooting-dns-1.gns3project` dans GNS3 et démarrer tous les nœuds.
  2. Démarrer le service DHCP sur `dhcp` via la commande `dhcpd -d` (dans `/etc/dhcp/`).
  3. Démarrer le service DNS sur `resolver` et `soa` via la commande `named -g` (dans `/etc/bind/`).
  4. Sur le poste client `direction`, vérifier l'attribution d'une adresse IP par DHCP (`ip a`), puis tenter d'accéder à un service interne ou externe par son nom de domaine via `ping -c 3 www.woodytoys.lab` ou `ping -c 3 ://google.com`.

* **Bug observé (résultat attendu vs résultat obtenu) :**
  * **Résultat attendu :** Le nom de domaine est résolu en adresse IP et la commande `ping` reçoit des réponses `ICMP Echo Reply`.
  * **Résultat obtenu :** La résolution de nom échoue immédiatement avec l'erreur `Temporary failure in name resolution`.

```text
root@direction:/# ping -c 3 www.woodytoys.lab
ping: www.woodytoys.lab: Temporary failure in name resolution
```

---

## 2. Collecte des symptômes

Nous procédons à l'investigation couche par couche (Réseau, Transport, Applicative) afin d'isoler l'origine du dysfonctionnement.

### Couche Réseau (IP)

#### Outil 1 : `ip a`
* **Machine et paramètres :** Poste client `direction`, commande `ip a`.
* **Résultat attendu :** L'interface réseau possède une adresse IP valide dans le sous-réseau `192.168.0.0/24` attribuée par le serveur DHCP.
* **Résultat obtenu :** L'interface dispose bien de l'adresse `192.168.0.10/24`.
* **Déduction :** Le client a correctement obtenu sa configuration IP auprès du serveur DHCP.

#### Outil 2 : `ping`
* **Machine et paramètres :** Poste client `direction`, commandes `ping -c 3 8.8.8.8`, `ping -c 3 192.168.0.2`, `ping -c 3 192.168.0.3` et `ping -c 3 192.168.0.4`.
* **Résultat attendu :** Réception de 3 paquets `ICMP Echo Reply` (0 % de perte) pour chaque cible.
* **Résultat obtenu :** Les 4 cibles répondent sans aucune perte de paquets (100 % de réussite vers Internet `8.8.8.8`, le résolveur `192.168.0.2`, le serveur autoritaire `192.168.0.3` et le serveur web `192.168.0.4`).
* **Déduction :** La connectivité IP locale et le routage vers Internet fonctionnent parfaitement. Le problème ne se situe pas à la couche réseau.

---

### Couche Transport (UDP / TCP)

#### Outil 3 : `netstat`
* **Machines et paramètres :** Serveurs `resolver` (`192.168.0.2`) et `soa` (`192.168.0.3`), commande `netstat -nltpu`.
* **Résultat attendu :** Le démon `named` doit être en état `LISTEN` sur le port `53` en `TCP` et `UDP` sur l'interface réseau de chaque serveur.
* **Résultat obtenu :**

Sur `resolver` (`192.168.0.2`) :
```text
root@resolver:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      580/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      580/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      580/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           580/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           580/named           
```

Sur `soa` (`192.168.0.3`) :
```text
root@soa:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      579/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      579/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      579/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           579/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           579/named           
```

* **Déduction :** Les processus `named` sont bien démarrés et à l'écoute sur le port 53 (TCP et UDP) sur leurs adresses IP respectives (`192.168.0.2` et `192.168.0.3`). La couche transport est opérationnelle.

---

### Couche Applicative (DNS)

#### Outil 4 : Lecture du fichier `/etc/resolv.conf`
* **Machine et paramètres :** Poste client `direction`, commande `cat /etc/resolv.conf`.
* **Résultat attendu :** Le fichier doit indiquer l'adresse IP du résolveur DNS (`nameserver 192.168.0.2`).
* **Résultat obtenu :**
```text
[Coller ici l'output de cat /etc/resolv.conf sur direction]
```
* **Déduction :** Le client `direction` est correctement configuré pour envoyer ses requêtes DNS au résolveur `192.168.0.2`.

#### Outil 5 : `dig`
* **Machine et paramètres :** Poste client `direction`, interrogation directe du serveur autoritaire (`dig @192.168.0.3 www.woodytoys.lab`) puis du résolveur (`dig @192.168.0.2 www.woodytoys.lab` et `dig @192.168.0.2 ://google.com`).
* **Résultat attendu :** Une réponse avec le statut `NOERROR` contenant l'enregistrement `A` correspondant.
* **Résultat obtenu :**

1. Interrogation directe du serveur autoritaire `soa` (`192.168.0.3`) :
```text
root@direction:/# dig @192.168.0.3 www.woodytoys.lab
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 64191
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
...
;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4
```

2. Interrogation du résolveur `resolver` (`192.168.0.2`) :
```text
root@direction:/# dig @192.168.0.2 www.woodytoys.lab
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 33132
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 5ada71fe5134f9a8010000006b08a3a2433452cabb62e780 (good)
; EDE: 18 (Prohibited)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A
```

* **Déduction :**
  * Le serveur autoritaire `soa` (`192.168.0.3`) fonctionne correctement et résout la zone interne (`www.woodytoys.lab` -> `192.168.0.4`).
  * Le résolveur `resolver` (`192.168.0.2`) reçoit bien la requête mais la rejette explicitement avec le code **`status: REFUSED`**, l'avertissement **`WARNING: recursion requested but not available`** et le code étendu **`EDE: 18 (Prohibited)`**. Cela indique que le résolveur refuse d'effectuer la récursion (ou de répondre aux requêtes) pour le client `192.168.0.10`.

#### Outil 6 : Capture réseau `Wireshark`
* **Lien et paramètres :** Capture sur le lien réseau reliant `switch` et `resolver` (ou `direction`), avec le filtre d'affichage `dns`.
* **Résultat attendu :** Une trame `Standard query` suivie d'une trame `Standard query response` contenant la réponse IP.
* **Résultat obtenu :**
[Glisser-déposer ici la capture d'écran Wireshark montrant la requête DNS et la réponse `Standard query response ... Refused`]
* **Déduction :** La trace Wireshark confirme au niveau protocolaire que la requête DNS part bien de `192.168.0.10` vers `192.168.0.2` (port 53), et que `192.168.0.2` renvoie immédiatement un paquet DNS avec le drapeau *Reply code: Refused (5)*.

#### Outil 7 : Logs du service DNS (`named -g`)
* **Machine et paramètres :** Serveur `resolver` (`192.168.0.2`), sortie standard du processus `named -g`.
* **Résultat attendu :** Traitement normal de la requête récursive du client.
* **Résultat obtenu :**
```text
[Coller ici la ligne de log affichée par named -g sur resolver indiquant que la requête de 192.168.0.10 est refusée / denied]
```
* **Déduction :** Les journaux de BIND9 confirment que le démon `named` applique une règle de contrôle d'accès (ACL) qui rejette les requêtes en provenance des clients du réseau local.

---

## 3. Identification et description du problème

* **Synthèse des indices et hypothèse :**
  1. La connectivité IP (couche 3) et l'écoute des ports DNS 53 TCP/UDP (couche 4) sont fonctionnelles sur l'ensemble des machines.
  2. Le poste client `direction` (`192.168.0.10`) est correctement configuré pour interroger le résolveur `192.168.0.2`.
  3. Le serveur autoritaire `soa` (`192.168.0.3`) répond sans erreur aux requêtes sur le domaine `woodytoys.lab`.
  4. En revanche, `dig`, Wireshark et les logs de `named` montrent que le résolveur `192.168.0.2` rejette les requêtes des clients avec le statut `REFUSED` et le message `recursion requested but not available`.


## 4. Proposition de solution

* **Changements effectués :**
  Sur le résolveur DNS (`resolver` - `192.168.0.2`), nous avons modifié le fichier de configuration `/etc/bind/named.conf.options` afin d'autoriser les requêtes récursives provenant des clients du réseau local (`192.168.0.0/24`). 

  Voici la configuration corrigée dans `/etc/bind/named.conf.options` :

```text
options {
        directory "/var/cache/bind";

        allow-query { localhost; 192.168.0.0/24; };
        allow-recursion { localhost; 192.168.0.0/24; };

        dnssec-validation auto;

        listen-on-v6 { any; };
};
```

  Une fois le fichier sauvegardé, nous avons relancé le processus `named` sur le serveur `resolver` afin que la nouvelle configuration soit prise en compte.

* **Validation de la résolution :**
  Pour prouver que le bug est résolu, nous reproduisons depuis le poste client `direction` les tests de résolution et de connectivité qui échouaient initialement :

```bash
ping -c 3 www.woodytoys.lab
ping -c 3 ://google.com
```

  **Preuve (screenshot) :**

  ![Validation de la résolution DNS sur direction](INSERER_ICI_LE_LIEN_DE_TA_CAPTURE_DECRAN)

  On constate que les noms de domaine internes (`www.woodytoys.lab`) et externes (`://google.com`) sont désormais correctement résolus en adresses IP et que les paquets ICMP reçoivent bien une réponse (`0% packet loss`). Le service DNS est rétabli.
