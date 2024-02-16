# Création d'une Base de Données Azure SQL

## Étapes

1. **Connexion à Azure Portal :** Connectez-vous à votre compte Azure Portal.

2. **Création d'une ressource SQL Database :** Dans le portail Azure, sélectionnez "+ Créer une ressource" dans le coin supérieur gauche, puis recherchez "Azure SQL Database". Cliquez sur "Azure SQL Database" dans les résultats de la recherche, puis sur "Créer".

3. **Configuration de la nouvelle base de données :** Remplissez les détails de base, comme l'abonnement, le groupe de ressources, le nom de la base de données, et la région. Choisissez également un serveur existant ou créez un nouveau serveur.

Dans notre cas:
Serveur: cocktail-wizard-bd
Base de donnée: CocktailWizardBD

4. **Configuration du serveur :** Configurez les détails du serveur, comme le nom du serveur, le nom d'utilisateur, et le mot de passe. Vous pouvez également choisir l'option "Configurer le pare-feu" pour autoriser l'accès au serveur.

5. **Options de base de données :** Configurez les options de base de données, telles que la tarification, les règles de rétention des sauvegardes, et les options de mise à l'échelle. Cliquez sur "Suivant : Réseau" une fois terminé.

6. **Réseau :** Configurez les paramètres réseau de la base de données, y compris la configuration du réseau virtuel, les règles de pare-feu, et la connectivité publique. Cliquez sur "Vérifier + Créer" une fois terminé.

7. **Validation et Création :** Vérifiez les détails de configuration, puis cliquez sur "Créer" pour déployer la base de données.

8. **Accès à la base de données :** Une fois le déploiement terminé, vous pouvez accéder à la base de données via le portail Azure ou en utilisant des outils de gestion de bases de données SQL.



## Attribution de l'accès administrateur à la base de données :

1. **Accès à la base de données :** Dans le portail Azure, accédez à la ressource de la base de données Azure SQL Database que vous souhaitez partager avec votre équipe.

2. **Gestion de l'accès :** Sous "Paramètres", sélectionnez "Autorisations" ou "Contrôle d'accès (IAM)" pour accéder aux options de gestion des autorisations.

3. **Attribution de l'accès administrateur :** Ajoutez les membres de votre équipe en tant qu'administrateurs de la base de données. Vous pouvez leur attribuer le rôle "Administrateur de la base de données" pour leur accorder un accès administratif complet.

4. **Enregistrement des modifications :** Cliquez sur "Enregistrer" ou "Appliquer" pour enregistrer les modifications apportées aux autorisations de la base de données.
