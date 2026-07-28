Hi! This is a repository hosting the core dataset used in my UC COSMOS Merced final project and poster presentation. I am taking Cluster 4: AI At Scale. 

This model detects whether a sentence in Ainu (a language isolate spoken in Hokkaido, the Kurile islands, and Sakhalin) is grammatical or ungrammatical. For the base model, it takes trigrams and bigrams and calculates a final log sum, which, if < -2.65, renders the sentence as ungrammatical. 

This specific core model achieves ~69% accuracy (65% for grammatical sentences, ~74% for ungrammatical). There are quite a few false positives/negatives, but the overall accuracy is certainly high for the dataset size (~1500 sentences).

The model learns approximately 347 Bigrams, 2335 Trigrams, 4793 Quad grams, and 5045 Pentagrams with ~1500 sentences.

Next steps include:

→ Experimentation with more advanced models (BERT).

→ Discussion with language experts to improve dataset robustness.

→ Conversation with cultural leaders to ensure ethical data usage and synthetic data creation.

You can contact me at zacharia.bahcivan@gmail.com
