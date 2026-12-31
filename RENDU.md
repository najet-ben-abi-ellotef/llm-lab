# Rapport de réalisation — LLM Lab

**Étudiante :** Najet Ben Abi Lotef  
**Dépôt GitHub :** [najet-ben-abi-ellotef/llm-lab](https://github.com/najet-ben-abi-ellotef/llm-lab)  
**Région AWS :** `us-east-1`

> Les captures proviennent du document de preuves fourni. Elles sont intégrées sous les étapes correspondantes. Les captures répétées ou peu lisibles sont conservées dans le dossier `captures/` mais les preuves principales sont présentées dans le rapport.

## Sommaire

1. [Lab 4 — Infrastructure AWS](#lab-4--infrastructure-aws-avec-cloudformation)
2. [Questions de synthèse](#questions-de-synthèse)
3. [Lab 5 — CI/CD](#lab-5--automatisation-cicd-avec-github-actions)
4. [Lab 6 — Modèle spécialisé et RAG](#lab-6--spécialisation-et-évaluation-du-modèle)
5. [Registre S3 et versionnement](#évaluation--registre-s3-et-versionnement-des-modèles)
6. [Déploiement V1, V2 et rollback](#déploiement-v2-et-rollback)
7. [Bilan](#bilan)

## Captures complémentaires

![Vérification de la disponibilité du type d’instance EC2 t3.large dans la région us-east-1.](captures/capture-001.png)
*Vérification de la disponibilité du type d’instance EC2 t3.large dans la région us-east-1.*

## Lab 4 — Infrastructure AWS avec CloudFormation

![Déploiement de la pile llm-lab avec AWS CloudFormation depuis CloudShell.](captures/capture-002.png)
*Déploiement de la pile llm-lab avec AWS CloudFormation depuis CloudShell.*

![Récupération des sorties CloudFormation : identifiant de l’instance EC2 et URL de l’application.](captures/capture-003.png)
*Récupération des sorties CloudFormation : identifiant de l’instance EC2 et URL de l’application.*

![Téléchargement et installation du modèle Llama 3.2 avec Ollama.](captures/capture-004.png)
*Téléchargement et installation du modèle Llama 3.2 avec Ollama.*

![Vérification des sorties CloudFormation avant l’ouverture de l’application.](captures/capture-005.png)
*Vérification des sorties CloudFormation avant l’ouverture de l’application.*

![Première vérification de l’interface web déployée sur l’instance EC2.](captures/capture-006.png)
*Première vérification de l’interface web déployée sur l’instance EC2.*

![Connexion à l’instance EC2 avec AWS Systems Manager et vérification de Docker Compose.](captures/capture-007.png)
*Connexion à l’instance EC2 avec AWS Systems Manager et vérification de Docker Compose.*

![Démarrage des conteneurs Docker de l’application et du serveur Ollama.](captures/capture-008.png)
*Démarrage des conteneurs Docker de l’application et du serveur Ollama.*

![Validation du code d’accès et premier échange avec le chatbot.](captures/capture-009.png)
*Validation du code d’accès et premier échange avec le chatbot.*

![Vérification du statut CREATE_COMPLETE de la pile CloudFormation.](captures/capture-010.png)
*Vérification du statut CREATE_COMPLETE de la pile CloudFormation.*

![Test du chatbot avec une question sur l’intelligence artificielle dans l’éducation.](captures/capture-011.png)
*Test du chatbot avec une question sur l’intelligence artificielle dans l’éducation.*

![Affichage de la réponse générée par le chatbot dans l’interface web.](captures/capture-012.png)
*Affichage de la réponse générée par le chatbot dans l’interface web.*

![Inspection du template CloudFormation et de ses paramètres.](captures/capture-013.png)
*Inspection du template CloudFormation et de ses paramètres.*

![Vérification de l’instance EC2 et de ses informations réseau.](captures/capture-014.png)
*Vérification de l’instance EC2 et de ses informations réseau.*

![Présentation des ressources définies dans le template CloudFormation.](captures/capture-015.png)
*Présentation des ressources définies dans le template CloudFormation.*

![Questions de synthèse relatives au déploiement CloudFormation.](captures/capture-016.png)
*Questions de synthèse relatives au déploiement CloudFormation.*

![Historique des exécutions réussies du pipeline CI/CD.](captures/capture-028.png)
*Historique des exécutions réussies du pipeline CI/CD.*

![Ressources AWS créées par CloudFormation : instance EC2 et groupe de sécurité.](captures/capture-029.png)
*Ressources AWS créées par CloudFormation : instance EC2 et groupe de sécurité.*

![Consultation des sorties CloudFormation fournissant l’identifiant EC2 et l’URL.](captures/capture-030.png)
*Consultation des sorties CloudFormation fournissant l’identifiant EC2 et l’URL.*

![Consultation des paramètres de la pile, dont le code d’accès masqué par NoEcho.](captures/capture-031.png)
*Consultation des paramètres de la pile, dont le code d’accès masqué par NoEcho.*

![Liste des événements de création de la pile CloudFormation.](captures/capture-032.png)
*Liste des événements de création de la pile CloudFormation.*

![Détail des événements CloudFormation et de leur progression.](captures/capture-033.png)
*Détail des événements CloudFormation et de leur progression.*

![Historique chronologique de création des ressources AWS.](captures/capture-034.png)
*Historique chronologique de création des ressources AWS.*

![Vérification du statut final CREATE_COMPLETE avec AWS CLI.](captures/capture-035.png)
*Vérification du statut final CREATE_COMPLETE avec AWS CLI.*

![Vérification des conteneurs Docker de l’application et d’Ollama.](captures/capture-036.png)
*Vérification des conteneurs Docker de l’application et d’Ollama.*

![Consultation des journaux FastAPI montrant des réponses HTTP 200 OK.](captures/capture-037.png)
*Consultation des journaux FastAPI montrant des réponses HTTP 200 OK.*

![Test de l’application LLM depuis le navigateur.](captures/capture-038.png)
*Test de l’application LLM depuis le navigateur.*

![Récupération de la dernière modification GitHub sur l’instance EC2.](captures/capture-039.png)
*Récupération de la dernière modification GitHub sur l’instance EC2.*

![Vérification du code de l’application après synchronisation avec GitHub.](captures/capture-040.png)
*Vérification du code de l’application après synchronisation avec GitHub.*

![Historique des exécutions GitHub Actions après une modification du projet.](captures/capture-041.png)
*Historique des exécutions GitHub Actions après une modification du projet.*

![Échec du job de test avant correction de la vérification de la page d’accueil.](captures/capture-042.png)
*Échec du job de test avant correction de la vérification de la page d’accueil.*

## Lab 5 — Automatisation CI/CD avec GitHub Actions

![Passage à l’utilisateur ec2-user pour installer le runner GitHub Actions.](captures/capture-017.png)
*Passage à l’utilisateur ec2-user pour installer le runner GitHub Actions.*

![Préparation du dossier et téléchargement du package GitHub Actions Runner.](captures/capture-018.png)
*Préparation du dossier et téléchargement du package GitHub Actions Runner.*

![Extraction du package GitHub Actions Runner sur l’instance EC2.](captures/capture-019.png)
*Extraction du package GitHub Actions Runner sur l’instance EC2.*

![Lancement de la configuration du runner auprès du dépôt GitHub.](captures/capture-020.png)
*Lancement de la configuration du runner auprès du dépôt GitHub.*

![Enregistrement du runner self-hosted et définition de ses paramètres.](captures/capture-021.png)
*Enregistrement du runner self-hosted et définition de ses paramètres.*

![Installation du runner GitHub Actions comme service systemd.](captures/capture-022.png)
*Installation du runner GitHub Actions comme service systemd.*

![Vérification du service runner et de son état actif.](captures/capture-023.png)
*Vérification du service runner et de son état actif.*

![Runner self-hosted visible dans les paramètres GitHub avec le statut Idle.](captures/capture-024.png)
*Runner self-hosted visible dans les paramètres GitHub avec le statut Idle.*

![Présentation du workflow GitHub Actions déclenché lors des commits.](captures/capture-025.png)
*Présentation du workflow GitHub Actions déclenché lors des commits.*

![Historique des premières exécutions du pipeline GitHub Actions.](captures/capture-026.png)
*Historique des premières exécutions du pipeline GitHub Actions.*

![Exécution du workflow avec les jobs de test et de déploiement.](captures/capture-027.png)
*Exécution du workflow avec les jobs de test et de déploiement.*

![Relance du workflow pour revenir à une version précédente.](captures/capture-043.png)
*Relance du workflow pour revenir à une version précédente.*

![Réussite du redéploiement de l’ancienne version par GitHub Actions.](captures/capture-044.png)
*Réussite du redéploiement de l’ancienne version par GitHub Actions.*

## Lab 6 — Spécialisation et évaluation du modèle

![Test du modèle existant avant son remplacement par le modèle spécialisé.](captures/capture-045.png)
*Test du modèle existant avant son remplacement par le modèle spécialisé.*

![Téléchargement du fichier GGUF du modèle EPS Assistant sur EC2.](captures/capture-046.png)
*Téléchargement du fichier GGUF du modèle EPS Assistant sur EC2.*

![Vérification de l’état des conteneurs Docker avant l’installation du modèle.](captures/capture-047.png)
*Vérification de l’état des conteneurs Docker avant l’installation du modèle.*

![Transfert du fichier GGUF dans le conteneur Ollama.](captures/capture-048.png)
*Transfert du fichier GGUF dans le conteneur Ollama.*

![Vérification de la présence du modèle de base Llama 3.2 3B.](captures/capture-049.png)
*Vérification de la présence du modèle de base Llama 3.2 3B.*

![Création du modèle eps-assistant dans Ollama à partir du fichier GGUF.](captures/capture-050.png)
*Création du modèle eps-assistant dans Ollama à partir du fichier GGUF.*

![Premier test manuel du modèle spécialisé avec des questions sur Polytechnique Sousse.](captures/capture-051.png)
*Premier test manuel du modèle spécialisé avec des questions sur Polytechnique Sousse.*

![Vérification des réponses produites par eps-assistant.](captures/capture-052.png)
*Vérification des réponses produites par eps-assistant.*

![Lancement de l’évaluation automatique du modèle spécialisé.](captures/capture-053.png)
*Lancement de l’évaluation automatique du modèle spécialisé.*

![Résultats de l’évaluation sur 58 questions : rappel moyen de 88,3 %.](captures/capture-054.png)
*Résultats de l’évaluation sur 58 questions : rappel moyen de 88,3 %.*

![Comparaison des performances du modèle spécialisé avec le modèle de base.](captures/capture-055.png)
*Comparaison des performances du modèle spécialisé avec le modèle de base.*

![Vérification de l’activation du système RAG et de l’indexation documentaire.](captures/capture-056.png)
*Vérification de l’activation du système RAG et de l’indexation documentaire.*

![Test du système RAG depuis l’interface web.](captures/capture-057.png)
*Test du système RAG depuis l’interface web.*

![Deuxième test fonctionnel du chatbot avec le RAG activé.](captures/capture-058.png)
*Deuxième test fonctionnel du chatbot avec le RAG activé.*

![Exemple de question posée au chatbot connecté à la base documentaire.](captures/capture-059.png)
*Exemple de question posée au chatbot connecté à la base documentaire.*

![Réponse du chatbot lors du test fonctionnel RAG.](captures/capture-060.png)
*Réponse du chatbot lors du test fonctionnel RAG.*

![Analyse qualitative d’une réponse du modèle spécialisé.](captures/capture-061.png)
*Analyse qualitative d’une réponse du modèle spécialisé.*

![Identification d’une réponse incomplète ou d’une information non retrouvée.](captures/capture-062.png)
*Identification d’une réponse incomplète ou d’une information non retrouvée.*

![Exemple d’hallucination détectée pendant l’évaluation qualitative.](captures/capture-063.png)
*Exemple d’hallucination détectée pendant l’évaluation qualitative.*

![Vérification de l’exécution du pipeline CI/CD après les modifications.](captures/capture-064.png)
*Vérification de l’exécution du pipeline CI/CD après les modifications.*

![Contrôle du job de test GitHub Actions.](captures/capture-065.png)
*Contrôle du job de test GitHub Actions.*

![Relance des vérifications avec le compte utilisateur approprié.](captures/capture-066.png)
*Relance des vérifications avec le compte utilisateur approprié.*

![Préparation du registre S3 destiné au stockage des modèles.](captures/capture-067.png)
*Préparation du registre S3 destiné au stockage des modèles.*

![Création du bucket S3 pour centraliser les versions des modèles.](captures/capture-068.png)
*Création du bucket S3 pour centraliser les versions des modèles.*

## Évaluation — Registre S3 et versionnement des modèles

![Activation du versioning sur le bucket S3.](captures/capture-069.png)
*Activation du versioning sur le bucket S3.*

![Vérification de la configuration du registre de modèles S3.](captures/capture-070.png)
*Vérification de la configuration du registre de modèles S3.*

![Dépôt du modèle V1 dans le registre S3.](captures/capture-071.png)
*Dépôt du modèle V1 dans le registre S3.*

![Vérification de l’objet modèle stocké dans S3.](captures/capture-072.png)
*Vérification de l’objet modèle stocké dans S3.*

![Contrôle des versions disponibles dans le registre S3.](captures/capture-073.png)
*Contrôle des versions disponibles dans le registre S3.*

![Configuration du déploiement du modèle depuis le registre S3.](captures/capture-074.png)
*Configuration du déploiement du modèle depuis le registre S3.*

![Téléchargement du modèle depuis S3 vers l’instance EC2.](captures/capture-075.png)
*Téléchargement du modèle depuis S3 vers l’instance EC2.*

![Vérification de l’empreinte SHA-256 du modèle téléchargé.](captures/capture-076.png)
*Vérification de l’empreinte SHA-256 du modèle téléchargé.*

![Création et disponibilité du tag eps-assistant:v1 dans Ollama.](captures/capture-077.png)
*Création et disponibilité du tag eps-assistant:v1 dans Ollama.*

## Déploiement du modèle V1

![Vérification de l’utilisation du modèle V1 par l’application.](captures/capture-078.png)
*Vérification de l’utilisation du modèle V1 par l’application.*

![Préparation de l’envoi du modèle personnel V2 vers S3.](captures/capture-079.png)
*Préparation de l’envoi du modèle personnel V2 vers S3.*

## Déploiement V2 et rollback

![Transfert du modèle V2 vers le stockage S3.](captures/capture-080.png)
*Transfert du modèle V2 vers le stockage S3.*

![Confirmation de la fin du transfert du modèle V2.](captures/capture-081.png)
*Confirmation de la fin du transfert du modèle V2.*

![Vérification de la présence du modèle V2 sur l’instance AWS.](captures/capture-082.png)
*Vérification de la présence du modèle V2 sur l’instance AWS.*

![Création du modèle V2 dans Ollama.](captures/capture-083.png)
*Création du modèle V2 dans Ollama.*

![Mise à jour de la configuration de l’application pour sélectionner V2.](captures/capture-084.png)
*Mise à jour de la configuration de l’application pour sélectionner V2.*

![Vérification des paramètres de déploiement du modèle V2.](captures/capture-085.png)
*Vérification des paramètres de déploiement du modèle V2.*

![Bascule de l’application vers eps-assistant:v2.](captures/capture-086.png)
*Bascule de l’application vers eps-assistant:v2.*

![Vérification du démarrage de l’application avec le modèle V2.](captures/capture-087.png)
*Vérification du démarrage de l’application avec le modèle V2.*

![Test de fonctionnement du modèle V2 dans le chatbot.](captures/capture-088.png)
*Test de fonctionnement du modèle V2 dans le chatbot.*

![Réponse du modèle V2 à une question sur Polytechnique Sousse.](captures/capture-089.png)
*Réponse du modèle V2 à une question sur Polytechnique Sousse.*

![Vérification de l’affichage de la version V2 dans l’interface.](captures/capture-090.png)
*Vérification de l’affichage de la version V2 dans l’interface.*

![Test complémentaire des réponses du modèle V2.](captures/capture-091.png)
*Test complémentaire des réponses du modèle V2.*

![Exemple de conversation avec le modèle V2 déployé.](captures/capture-092.png)
*Exemple de conversation avec le modèle V2 déployé.*

![Déclenchement du rollback de V2 vers V1.](captures/capture-093.png)
*Déclenchement du rollback de V2 vers V1.*

![Exécution du workflow de retour à la version V1.](captures/capture-094.png)
*Exécution du workflow de retour à la version V1.*

![Confirmation du retour à eps-assistant:v1.](captures/capture-095.png)
*Confirmation du retour à eps-assistant:v1.*

![Vérification de la disponibilité de V1 après le rollback.](captures/capture-096.png)
*Vérification de la disponibilité de V1 après le rollback.*

![Réactivation du déploiement de la version V2.](captures/capture-097.png)
*Réactivation du déploiement de la version V2.*

![Relance du workflow de déploiement V2 après le rollback.](captures/capture-098.png)
*Relance du workflow de déploiement V2 après le rollback.*

![Vérification du résultat des jobs de test et de déploiement.](captures/capture-099.png)
*Vérification du résultat des jobs de test et de déploiement.*

![Correction du test de la page d’accueil après le changement de titre.](captures/capture-100.png)
*Correction du test de la page d’accueil après le changement de titre.*

![Nouvelle exécution du pipeline après correction du test.](captures/capture-101.png)
*Nouvelle exécution du pipeline après correction du test.*

![Validation du job de test GitHub Actions.](captures/capture-102.png)
*Validation du job de test GitHub Actions.*

![Validation du job de déploiement GitHub Actions.](captures/capture-103.png)
*Validation du job de déploiement GitHub Actions.*

![Confirmation du pipeline CI/CD réussi.](captures/capture-104.png)
*Confirmation du pipeline CI/CD réussi.*

![Interface du chatbot affichant la version V2 déployée.](captures/capture-105.png)
*Interface du chatbot affichant la version V2 déployée.*

![Dernière preuve de fonctionnement de l’assistant dans le navigateur.](captures/capture-106.png)
*Dernière preuve de fonctionnement de l’assistant dans le navigateur.*

## Questions de synthèse

### 1. Pourquoi le template n’a-t-il pas créé de rôle IAM ?

L’environnement AWS Learner Lab fournit déjà un rôle IAM (`LabRole`) associé au profil d’instance `LabInstanceProfile`. Le template réutilise ce profil avec `IamInstanceProfile` au lieu de créer un nouveau rôle, ce qui respecte les permissions disponibles dans l’environnement.

### 2. À quoi sert `NoEcho: true` ?

`NoEcho: true` masque la valeur du paramètre dans certains affichages CloudFormation. Cela réduit le risque d’exposition accidentelle du code d’accès, mais ne chiffre pas la valeur et ne garantit pas sa confidentialité dans tous les contextes.

### 3. Quels sont les avantages de CloudFormation par rapport à une installation manuelle ?

CloudFormation décrit l’infrastructure sous forme de code. Il automatise la création et la configuration des ressources, améliore la reproductibilité, réduit les erreurs humaines, fait gagner du temps et centralise le suivi des opérations dans les événements de la pile.

### 4. Pourquoi utiliser `until docker compose exec -T ollama ollama list` ?

Cette boucle attend que le service Ollama soit opérationnel. Elle répète la commande tant qu’elle échoue, avec une pause entre les tentatives. L’option `-T` désactive l’allocation d’un pseudo-terminal. Le script ne poursuit donc pas les étapes dépendantes avant que le service soit prêt.

## Bilan

Le travail présenté couvre le déploiement de l’infrastructure AWS avec CloudFormation, l’installation de Docker et Ollama, la configuration d’un runner GitHub Actions, l’automatisation CI/CD, la création et l’évaluation d’un modèle spécialisé, l’activation du RAG ainsi que le versionnement et le déploiement des modèles depuis S3. Les captures associées constituent les preuves visuelles des étapes réalisées.

