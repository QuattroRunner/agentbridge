# Agent Bridge

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · **Français** · [Русский](README.ru.md) · [Deutsch](README.de.md)

Dans Cursor ou ChatGPT (Codex), gardez le modèle cloud de votre choix et faites participer un modèle de langage local (LLM) au développement dans la même conversation. Agent Bridge relie les deux modèles grâce à un service MCP sur votre ordinateur. Vous pouvez ainsi travailler avec les deux sans changer de modèle ni ouvrir une deuxième fenêtre de discussion.

[Télécharger l’application et le planificateur v1.5.0](https://github.com/QuattroRunner/agentbridge/releases/tag/v1.5.0) · [SHA-256](SHA256SUMS) · [Licence](LICENSE) · [Signaler un problème](https://github.com/QuattroRunner/agentbridge/issues)

![Vue d’ensemble de l’application avec Cursor et Codex reliés au planificateur et à Ollama via le serveur MCP local](docs/images/overview-fr.png)

*Les projets, appareils et tâches des captures d’écran sont fictifs.*

<details>
<summary>Voir les accès des agents et les autorisations par projet</summary>

![Sélection des projets accessibles à ChatGPT (Codex) avant de générer les instructions de configuration MCP](docs/images/access-fr.png)

</details>

## Le modèle cloud pilote le développement avec l’aide du modèle local

Le modèle cloud analyse les besoins, répartit le travail et définit les critères d’acceptation. Il peut confier une partie de la conception, des calculs ou de la revue de code au modèle local et avancer en parallèle sur d’autres tâches. Seul le contexte utile à la tâche est transmis. Les conclusions et les résultats des tests reviennent dans la conversation d’origine. Vous évitez ainsi de répéter certaines informations, ce qui peut réduire la consommation de tokens dans le cloud. Le modèle cloud vérifie les résultats au regard des objectifs initiaux du projet, corrige les éventuels malentendus et intègre les contributions retenues.

![Architecture d’Agent Bridge. Le modèle cloud de Cursor ou Codex délègue via le serveur MCP local. L’application lit les fichiers autorisés et exécute les tests. Le planificateur gère la file des projets, les appels au modèle local et les droits de recherche. Le rapport et les preuves reviennent dans la conversation initiale.](docs/images/architecture-fr.png)

Prenons l’exemple d’une nouvelle fonctionnalité qui permet de **reprendre un téléchargement interrompu**.

1. **Développer en parallèle.** Le modèle cloud définit l’interface et intègre l’indicateur de progression. À partir du code sélectionné, le modèle local conçoit la logique de reprise et propose les extraits de code essentiels ainsi que des cas de test.
2. **Vérifier la solution de façon indépendante.** Le modèle local peut mettre la solution du modèle cloud à l’épreuve avec un contre-exemple. Si le serveur ignore l’en-tête `Range` et renvoie le fichier entier, ajouter la réponse à la suite du fragment déjà téléchargé duplique des données. Le modèle local peut proposer un test parmi les scénarios préconfigurés et autorisés. L’application de bureau l’exécute sur votre machine et transmet les résultats.
3. **Valider dans la conversation d’origine.** Le modèle local renvoie ses recommandations et les éléments qui les étayent via une interface en lecture seule. Le modèle cloud vérifie la taille et le contenu du fichier, détermine les corrections et les tests complémentaires nécessaires, puis intègre les modifications validées au projet.

**Plusieurs projets peuvent partager un même service d’inférence.** Le planificateur met en file d’attente les requêtes d’inférence locale des différents projets et ordinateurs, puis les traite une par une. Pendant qu’un Mac exécute des tests pour un projet, le modèle local peut relire le code d’un autre projet sur un poste Windows. Les deux assistants cloud peuvent poursuivre leur travail dans leurs conversations respectives.

## Planificateur v1.5.0

Pour utiliser le GPU de votre ordinateur, lancez le planificateur directement sous Windows ou macOS et connectez-le à Ollama ou à llama.cpp sur la même machine. Le moteur d’inférence charge le modèle et gère l’accélération GPU. Le tableau de bord indique les appareils connectés, le nombre de requêtes en attente et la taille de contexte configurée.

![Inférence en cours avec Ollama, deux appareils connectés et deux requêtes en attente](docs/images/scheduler-fr.png)

<details>
<summary>Voir les paramètres du service et de la recherche web</summary>

Par défaut, le planificateur natif écoute sur `127.0.0.1:18420`. Vous pouvez le lancer à l’ouverture de session. Après un changement d’adresse ou de port, redémarrez-le et mettez à jour l’URL dans l’application de bureau. Avec Docker, réglez les ports et la politique de redémarrage dans Compose.

![Adresse et port d’écoute du service et option de démarrage à l’ouverture de session](docs/images/service-fr.png)

Vous pouvez autoriser la recherche séparément pour le modèle pilote et le modèle local connecté directement. Les deux options sont désactivées à la première installation. Choisissez DuckDuckGo, Wikipédia ou un serveur MCP de recherche déjà configuré. Limitez le nombre de recherches par tâche du modèle local. Rechargez MCP après toute modification des droits du modèle pilote.

![Exemple avec les deux autorisations activées et deux recherches par tâche au maximum sur DuckDuckGo pour le modèle local](docs/images/search-fr.png)

</details>

## Téléchargement et installation

Vous pouvez héberger cette version vous-même et l’utiliser gratuitement à titre personnel ou en interne dans votre entreprise. L’application de bureau et la console d’administration du planificateur sont disponibles en chinois simplifié, chinois traditionnel, anglais, japonais, français, russe et allemand. Vous pouvez choisir le thème clair, le thème sombre ou celui du système.

Installez l’application de bureau v1.5.0 sur chaque poste de développement. Choisissez une seule version du planificateur v1.5.0 pour la machine qui exécute le modèle. Plusieurs postes peuvent la partager. Vérifiez les fichiers avec [SHA256SUMS](SHA256SUMS).

| Composant | Plateforme | Téléchargement |
|---|---|---|
| Application de bureau | macOS · Apple Silicon | [Agent-Bridge-1.5.0-mac-arm64.dmg](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-mac-arm64.dmg) |
| Application de bureau | Windows · x64 | [Agent-Bridge-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-1.5.0-win-x64.zip) |
| Planificateur | macOS · Apple Silicon / Intel | [Agent-Bridge-Scheduler-1.5.0-mac-universal.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-mac-universal.zip) |
| Planificateur | Windows · x64 | [Agent-Bridge-Scheduler-1.5.0-win-x64.zip](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-win-x64.zip) |
| Planificateur | Linux Docker · x86-64 | [Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz) |
| Planificateur | Linux Docker · ARM64 | [Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz](https://github.com/QuattroRunner/agentbridge/releases/download/v1.5.0/Agent-Bridge-Scheduler-1.5.0-linux-arm64.tar.gz) |

### Démarrer le planificateur

#### Windows · macOS

1. Préparez un modèle local et lancez Ollama (port par défaut `11434`) ou `llama-server` de llama.cpp (port par défaut `8080`).
2. Décompressez toute l’archive ZIP du planificateur. Double-cliquez sur `Agent-Bridge-Scheduler.exe` sous Windows ou sur `Start.command` sous macOS. Gardez le terminal ouvert.
3. Connectez-vous au [tableau de bord](http://127.0.0.1:18420/) avec le jeton affiché sous `Admin token` dans le terminal. Sélectionnez le moteur, actualisez la liste des modèles, choisissez un modèle et enregistrez-le. Cliquez sur « Ajouter un appareil » pour émettre un jeton distinct par poste.

#### Linux · Docker

Téléchargez ou clonez ce dépôt. Placez l’archive de l’image dans le même répertoire que [docker-compose.yml](docker-compose.yml) et [.env.example](.env.example). Les commandes suivantes s’appliquent à Linux x86-64 avec une version de Docker Compose v2 prenant en charge `--wait`. Sur ARM64, remplacez `amd64` par `arm64` dans le nom du fichier image. Avant de démarrer le service, ouvrez `.env` et réglez `SCHEDULER_ARCH` sur `arm64`.

```sh
docker load -i Agent-Bridge-Scheduler-1.5.0-linux-amd64.tar.gz
test -e .env || cp .env.example .env
chmod 600 .env
docker compose up -d --wait
docker compose exec scheduler scheduler admin-token
```

Sur l’hôte Docker, ouvrez la [console d’administration du planificateur](http://127.0.0.1:18420/). Connectez-vous avec le jeton d’administration affiché dans le terminal, puis créez un jeton d’appareil distinct pour chaque ordinateur. Par défaut, seul l’hôte local peut accéder au service. Pour connecter d’autres ordinateurs, ouvrez `.env` et définissez `LISTEN_IP` et `PUBLIC_URL`. Relancez `docker compose up -d --wait` et mettez à jour l’adresse d’accès des clients dans la console.

Le réglage par défaut `BACKEND=mock` permet de tester le déroulement des tâches. Pour connecter le modèle, suspendez la réception des tâches et attendez la fin de l’inférence. Dans `.env`, réglez `BACKEND` sur `ollama`, `llama_direct` ou `qwen4_mcp`. Renseignez `BACKEND_URL` avec une adresse accessible depuis le conteneur et `MODEL` avec le nom du modèle. Relancez `docker compose up -d --wait`, vérifiez la connexion et réactivez la réception des tâches. [Guide de déploiement du planificateur (en chinois simplifié)](docs/DEPLOY.md)

### Connecter votre assistant de programmation

1. **Installez l’application de bureau.** Sous macOS, ouvrez le DMG et faites glisser l’application dans « Applications ». Sous Windows, extrayez l’intégralité du ZIP et lancez `Install.cmd`. Dans « Paramètres », saisissez le nom de l’appareil, l’URL du planificateur et le jeton de l’appareil. Cliquez sur « Tester la connexion », puis sur « Enregistrer et appliquer ». [Installation et mise à jour (en chinois simplifié)](docs/INSTALL.md)
2. **Configurez MCP.** Dans « Accès agent », choisissez Cursor, ChatGPT (Codex), QoderCN, Qoder, Cline ou un client MCP générique. Générez les instructions de connexion et suivez-les pour intégrer les nouveaux paramètres à la configuration du client, puis rechargez MCP. [Connexion et délégation de tâches (en chinois simplifié)](docs/MCP.md)
3. **Vérifiez la connexion.** Exécutez `tools/list`, puis déclarez le fournisseur et le nom exact du modèle qui pilote la session avec `bridge_identify`. Appelez `bridge_info` pour vérifier le profil de connexion, les projets autorisés et le service d’inférence.
4. **Essayez une tâche en texte seul.** Demandez à l’assistant cloud de transmettre une question au modèle local via `bridge_submit`. Pour lire des fichiers ou exécuter des tests, importez le projet et précisez quels fichiers et scénarios de test sont autorisés. [Configuration des projets (en chinois simplifié)](docs/PROJECTS.md)

## Tâches et données

- **File d’attente.** Son état est conservé en mémoire. Après un redémarrage du planificateur, l’assistant à l’origine de la tâche examine les résultats disponibles et décide s’il faut la soumettre à nouveau.
- **Fichiers et tests.** L’application de bureau lit uniquement le contenu explicitement sélectionné dans les projets autorisés. Elle exécute les tests selon les scénarios enregistrés sur la machine. Le contenu sélectionné et les résumés des résultats de test sont transmis au planificateur et au service d’inférence configuré.
- **Recherche web.** Lorsque la recherche est activée, le planificateur transmet les requêtes au moteur de recherche sélectionné ou au serveur MCP externe. Utilisez uniquement des mots-clés et des URL que vous pouvez rendre publics.
- **Journaux.** Les journaux de test de l’application et les journaux de diagnostic du planificateur sont chacun limités à 7 jours et à 512 MiB. L’historique des tâches, les justificatifs des tests et la configuration obéissent à des règles de conservation distinctes.

## Modèles autorisés et licence

Ce projet soutient l’[initiative MITNC](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE) et utilise sa propre [licence propriétaire Agent Bridge Freeware License 1.0](LICENSE). Elle autorise l’usage personnel et interne en entreprise, l’auto-hébergement et le partage gratuit des distributions officielles complètes et intactes. Elle précise les restrictions relatives à la revente, aux modifications, à l’hébergement commercial et aux modèles utilisés.

La connexion aux modèles d’Anthropic et de ses sociétés affiliées, y compris la gamme Claude, est interdite. L’assistant qui pilote la session doit déclarer le fournisseur réel et le nom exact de son modèle. Agent Bridge et le planificateur contrôlent chacun cette déclaration et la conservent uniquement en mémoire pendant 168 heures. Tout changement de modèle exige une nouvelle déclaration. Ce mécanisme repose sur l’exactitude des informations fournies par le client.

## Retours et suggestions

Posez vos questions et déposez vos suggestions dans les [Issues](https://github.com/QuattroRunner/agentbridge/issues). Si le problème concerne des identifiants ou la sécurité, consultez d’abord les [instructions de signalement (en chinois simplifié)](SECURITY.md).

[Historique des versions (en chinois simplifié)](CHANGELOG.md) · [Mentions relatives aux composants tiers](THIRD-PARTY-NOTICES.txt)
