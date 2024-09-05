Définir les arguments d'entraînement

        training_args = TrainingArguments(
            output_dir='./results',          # Répertoire de sortie pour les résultats de l'entraînement
            num_train_epochs=20,             # Nombre d'époques d'entraînement
            per_device_train_batch_size=16,  # Taille de lot par device (GPU/CPU)
            warmup_steps=1000,               # Nombre de pas d'échauffement pour le planificateur de taux d'apprentissage
            weight_decay=0.05,               # Décroissance de poids pour l'optimiseur
            logging_dir='./logs',            # Répertoire de sortie pour les journaux
            logging_steps=100,               # Fréquence d'enregistrement des journaux
            learning_rate=1e-5,              # Taux d'apprentissage initial
            fp16=True,                       # Utilisation de la précision mixte (fp16) si disponible
            evaluation_strategy="steps",     # Stratégie d'évaluation (évaluation tous les quelques steps)
            eval_steps=500,                  # Fréquence d'évaluation
            save_steps=500,                  # Fréquence de sauvegarde du modèle
            save_total_limit=2,              # Limite du nombre total de checkpoints à conserver
        )

Les paramètres de la classe TrainingArguments définissent les configurations pour l'entraînement d'un modèle en utilisant la bibliothèque Transformers de Hugging Face. Voici une explication détaillée de chaque paramètre que vous avez mentionné:

### 1. `output_dir='./results'`

**Description**: Spécifie le répertoire où les résultats de l'entraînement seront stockés. Cela inclut les checkpoints du modèle (sauvegardes périodiques de l'état du modèle), les journaux d'entraînement, et d'autres fichiers de sortie.

**Importance**: Permet de sauvegarder les modèles entraînés et les logs pour un suivi et une utilisation ultérieure.


### 2.` num_train_epochs=20`

**Description**: Définit le nombre total d'époques d'entraînement. Une époque correspond à un passage complet sur l'ensemble des données d'entraînement.

**Importance**: Un nombre plus élevé d'époques permet au modèle d'apprendre plus longuement, mais peut également entraîner un surapprentissage (overfitting) si le modèle devient trop spécifique aux données d'entraînement.


### 3. `per_device_train_batch_size=16`

**Description**: Spécifie la taille du lot (batch size) pour chaque périphérique (GPU ou CPU) utilisé durant l'entraînement. Un lot est un sous-ensemble des données d'entraînement qui est utilisé pour calculer une mise à jour du modèle.

**Importance**: Une taille de lot plus grande permet de bénéficier d'un meilleur parallélisme sur le GPU, mais nécessite plus de mémoire. Une taille de lot trop petite peut rendre l'entraînement instable.


### 4. `warmup_steps=1000`

**Description**: Définit le nombre de pas de chauffe (warmup steps) pour le planificateur de taux d'apprentissage. Pendant cette phase initiale, le taux d'apprentissage est progressivement augmenté jusqu'à atteindre sa valeur maximale.

**Importance**: Un échauffement (warmup) permet de stabiliser l'entraînement, surtout lorsque l'on utilise des taux d'apprentissage élevés. Cela évite que le modèle fasse de grands ajustements des poids trop tôt.


### 5. `weight_decay=0.05`

**Description**: Coefficient de décroissance de poids (weight decay) utilisé pour l'optimisation. C'est une régularisation qui pénalise les poids de grande amplitude pour réduire le surapprentissage.

**Importance**: Aide à régulariser le modèle en ajoutant une pénalité sur la somme des carrés des poids du modèle, favorisant des poids plus petits.


### 6. `logging_dir='./logs'`

**Description**: Spécifie le répertoire où les journaux (logs) de TensorBoard sont sauvegardés.

**Importance**: Permet de suivre l'entraînement en temps réel à l'aide de TensorBoard, ce qui est utile pour visualiser la progression et ajuster les hyperparamètres.


### 7. `logging_steps=100`

**Description**: Définit la fréquence (en nombre de pas) à laquelle les journaux sont enregistrés.

**Importance**: Enregistre les métriques de performance du modèle (comme la perte et l'exactitude) à des intervalles réguliers pour suivre l'entraînement.


### 8. `learning_rate=1e-5`

**Description**: Taux d'apprentissage initial utilisé par l'optimiseur. C'est la taille des pas de mise à jour des poids du modèle lors de la descente de gradient.

**Importance**: Un taux d'apprentissage trop élevé peut rendre l'entraînement instable, tandis qu'un taux trop bas peut rendre l'entraînement très lent. Ce paramètre doit être ajusté pour un bon compromis entre rapidité et stabilité.


### 9. `fp16=True`

**Description**: Active l'entraînement en demi-précision (16 bits, ou float16) si le matériel le supporte (comme certains GPU NVIDIA avec Tensor Cores).

**Importance**: Permet d'accélérer l'entraînement et de réduire la consommation de mémoire, tout en gardant une précision suffisante, ce qui est utile pour entraîner des modèles sur de grands ensembles de données ou des architectures complexes.


### 10. `evaluation_strategy="steps"`

**Description**: Stratégie d'évaluation à utiliser pendant l'entraînement. steps signifie que l'évaluation du modèle sur le jeu de validation se fait à intervalles réguliers définis par eval_steps.

**Importance**: Permet de surveiller la performance du modèle à des intervalles réguliers pendant l'entraînement, ce qui peut être utilisé pour un arrêt précoce si les performances ne s'améliorent pas.


### 11.` eval_steps=500`

**Description**: Définit la fréquence (en nombre de pas) à laquelle l'évaluation sur le jeu de validation est effectuée.

**Importance**: Permet de mesurer la performance du modèle à intervalles réguliers, ce qui est utile pour ajuster les hyperparamètres ou décider d'un arrêt précoce.


### 12. `save_steps=500`

**Description**: Spécifie la fréquence (en nombre de pas) à laquelle un checkpoint du modèle est sauvegardé.

**Importance**: Sauvegarder les checkpoints permet de reprendre l'entraînement en cas d'interruption et de revenir à un modèle antérieur si les modifications ne donnent pas les résultats escomptés.


### 13. `save_total_limit=2`

**Description**: Définit le nombre maximum de checkpoints à conserver. Les checkpoints les plus anciens sont supprimés lorsque cette limite est dépassée.

**Importance**: Gère l'espace disque utilisé pour sauvegarder les modèles en supprimant les checkpoints les plus anciens, permettant de conserver les modèles les plus récents et les plus pertinents.


***


Ces paramètres permettent un contrôle précis de l'entraînement du modèle, en ajustant des aspects critiques comme la durée, la précision, la stabilité et la gestion des ressources.