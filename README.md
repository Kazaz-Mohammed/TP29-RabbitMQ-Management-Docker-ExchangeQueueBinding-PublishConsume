# TP 29 - RabbitMQ (Management) avec Docker + Exchange/Queue/Binding + Publish/Consume

## Objectif

Mettre en place RabbitMQ via Docker (image management), puis manipuler l'interface web pour créer un exchange, une queue, effectuer un binding, publier un message et lire les messages depuis la queue.

## Prérequis

- Docker installé (Docker Desktop sous Windows, ou Docker Engine sous Linux)
- Accès à Internet (pour télécharger l'image)
- Navigateur web

---

## Étape 1 — Identifier la bonne image Docker

**Objectif :** Ouvrir la page Docker Hub de RabbitMQ pour repérer les tags disponibles.

**Action :**
- Accéder à la page Docker Hub de RabbitMQ
- Repérer le tag `3.12.9-management` (version stable utilisée)

![Étape 1 - Docker Hub RabbitMQ](images/cap1.png)

---

## Étape 2 — Télécharger l'image (docker pull)

**Commande à exécuter :**
```bash
docker pull rabbitmq:3.12.9-management
```

**Remarque :** Le téléchargement peut prendre un peu de temps selon la connexion.

![Étape 2 - Téléchargement de l'image](images/cap2.png)

---

## Étape 3 — Lancer le conteneur (docker run)

**Commande à exécuter :**
```bash
docker run -d --hostname rabbit --name rabbit-server -p 15672:15672 -p 5672:5672 rabbitmq:3.12.9-management
```

**Explication des paramètres :**
- `-d` : exécution en arrière-plan (mode détaché)
- `--hostname rabbit` : nom d'hôte interne du serveur RabbitMQ
- `--name rabbit-server` : nom du conteneur (visible dans Docker Desktop)
- `-p 15672:15672` : port UI (machine hôte → conteneur)
- `-p 5672:5672` : port broker AMQP (applications clientes → RabbitMQ)

![Étape 3 - Lancement du conteneur](images/cap3.png)

---

## Étape 4 — Vérifier que le conteneur tourne

**Actions :**
1. Ouvrir Docker Desktop
2. Vérifier que `rabbit-server` est en état **Running**
3. Vérifier les ports exposés (15672 et 5672)

![Étape 4 - Vérification du conteneur](images/cap4.png)

---

## Étape 5 — Accéder à l'interface web

**Actions :**
1. Ouvrir le navigateur
2. Accéder à : `http://localhost:15672`
3. S'authentifier avec :
   - **Username :** `guest`
   - **Password :** `guest`

![Étape 5 - Interface web RabbitMQ](images/cap5.png)

**Remarque :** L'utilisateur `guest` est généralement autorisé uniquement depuis localhost. Pour un accès distant, créer un utilisateur dédié (Admin → Users).

---

## Étape 6 — Comprendre la page d'accueil (Overview)

Après connexion, la page **Overview** affiche :
- Les compteurs (Connections, Channels, Exchanges, Queues, Consumers)
- L'état du nœud RabbitMQ (mémoire, uptime, etc.)

![Étape 6 - Page Overview](images/cap6.png)

---

## Étape 7 — Créer un Exchange : 2iteExchange

**Actions :**
1. Aller dans l'onglet **Exchanges**
2. Descendre vers **Add a new exchange**
3. Renseigner :
   - **Name :** `2iteExchange`
   - **Type :** `direct`
   - **Durability :** `Durable`
4. Laisser le reste par défaut, puis cliquer **Add exchange**

![Étape 7 - Création de l'exchange](images/cap7.png)

---

## Étape 8 — Ouvrir la page de l'exchange 2iteExchange

**Actions :**
1. Dans la liste, cliquer sur `2iteExchange`
2. Observer :
   - Type = `direct`
   - durable = `true`
   - Sections : Bindings, Publish message, etc.

---

## Étape 9 — Créer une Queue : 2iteQueue

**Actions :**
1. Aller dans **Queues and Streams**
2. Dans **Add a new queue** :
   - **Type :** `Classic`
   - **Name :** `2iteQueue`
   - **Durability :** `Durable`
3. Cliquer **Add queue**

---

## Étape 10 — Faire le binding (lier l'exchange à la queue)

**Objectif :** Faire en sorte que l'exchange `2iteExchange` envoie des messages vers la queue `2iteQueue`.

**Actions :**
1. Retourner dans **Exchanges** → cliquer `2iteExchange`
2. Aller à la section **Bindings**
3. Dans **Add binding from this exchange** :
   - **To queue :** sélectionner/saisir `2iteQueue`
   - **Routing key :** laisser vide (comme sur les captures) ou définir une clé
4. Cliquer **Bind**

**Remarque importante (pour un exchange direct) :**
- Si **Routing key** est vide lors du binding, alors la publication doit se faire avec une routing key vide aussi
- Si une clé est définie (ex : `rk.2ite`), la même clé doit être utilisée lors de **Publish message**

---

## Étape 11 — Publier un message dans l'exchange

**Actions :**
1. Toujours dans **Exchange: 2iteExchange**
2. Ouvrir **Publish message**
3. Renseigner :
   - **Routing key :** vide (si binding vide) ou la clé choisie
   - **Payload :** 
     ```
     Hi I'm Oussama from RabbitMQ WebUI
     ```
4. Cliquer **Publish message**

---

## Étape 12 — Vérifier l'arrivée des messages dans la queue

**Actions :**
1. Aller dans **Queues and Streams**
2. Cliquer sur `2iteQueue`
3. Vérifier :
   - **Ready > 0** (messages en attente)
   - Graphes (queued messages, message rates)

---

## Étape 13 — Lire un message (Get messages)

**Actions :**
1. Dans la page de `2iteQueue`, descendre à **Get messages**
2. Paramètres typiques :
   - **Ack Mode :**
     - `Ack message` : consomme (supprime) le message
     - `Nack message requeue true` : remet le message dans la queue (pratique pour tester sans vider)
   - **Encoding :** `Auto string` / `base64`
   - **Messages :** `1`
3. Cliquer **Get Message(s)**
4. Observer le **Payload** affiché

**Remarque :** L'interface indique que "getting messages from a queue is a destructive action". Pour éviter de vider la queue pendant un test, utiliser **Nack + requeue true**.

---

## Résumé des commandes Docker

```bash
# Télécharger l'image
docker pull rabbitmq:3.12.9-management

# Lancer le conteneur
docker run -d --hostname rabbit --name rabbit-server -p 15672:15672 -p 5672:5672 rabbitmq:3.12.9-management

# Vérifier le statut
docker ps

# Arrêter le conteneur
docker stop rabbit-server

# Redémarrer le conteneur
docker start rabbit-server

# Supprimer le conteneur
docker rm rabbit-server
```

---

## Accès à l'interface web

- **URL :** http://localhost:15672
- **Username :** `guest`
- **Password :** `guest`

---

## Éléments créés dans ce TP

- **Exchange :** `2iteExchange` (type: direct, durable)
- **Queue :** `2iteQueue` (type: classic, durable)
- **Binding :** `2iteExchange` → `2iteQueue` (routing key: vide)

---

## Notes importantes

1. **Ports exposés :**
   - `15672` : Interface web de management
   - `5672` : Port AMQP pour les applications clientes

2. **Exchange Direct :**
   - Les messages sont routés vers les queues dont la routing key correspond exactement
   - Si la routing key est vide lors du binding, elle doit aussi être vide lors de la publication

3. **Durabilité :**
   - Les exchanges et queues durables survivent au redémarrage du serveur RabbitMQ
   - Les messages non persistants sont perdus en cas de redémarrage

---

## Auteur

Kazaz Mohammed

---

## Date

2026-01-01

