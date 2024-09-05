La classe IntentPredictionPipeline implémente un pipeline de bout en bout pour la prédiction d'intentions basé sur le modèle DeBERTa de Hugging Face. Voici une explication détaillée de chaque composant et de la manière dont ils interagissent pour réaliser la tâche de classification de séquences.

`Phrase: 'Bonjour' - Prédiction: 'greetings'`
`Phrase: 'Salut ma gueule !' - Prédiction: 'greetings'`
`Phrase: 'Wesh ma gueule !' - Prédiction: 'greetings'`
`Phrase: 'Comment ça va ?' - Prédiction: 'health_status'`
`Phrase: 'La forme ?' - Prédiction: 'health_status'`
`Phrase: 'Tu devrais ralentir ici.' - Prédiction: 'backseat'`
`Phrase: 'Tu dois aller par là.' - Prédiction: 'backseat'`
`Phrase: 'Vas à gauche.' - Prédiction: 'bad'`
`Phrase: 'C'est vraiment nul ce que tu fais.' - Prédiction: 'bad'`
`Phrase: 't'es nul.' - Prédiction: 'bad'`