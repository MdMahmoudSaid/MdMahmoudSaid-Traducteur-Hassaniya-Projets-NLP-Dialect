# 🇲🇷 Traducteur Automatique : Arabe Standard ↔ Dialecte Hassaniya

<div align="center">
  <a href="https://huggingface.co/spaces/hamoud-7/Traducteur-Hassaniya">
    <img src="https://huggingface.co/datasets/huggingface/badges/resolve/main/open-in-hf-spaces-xl.svg" alt="Open in Hugging Face Spaces">
  </a>
</div>

<br>

Ce projet implémente un système de traduction automatique neuronal (NMT) bidirectionnel entre l'**Arabe Standard** et le **Hassaniya**, un dialecte arabe principalement parlé en Mauritanie, au Sahara occidental, au Mali et au Sénégal. 

En raison de la nature "Low-Resource" (faibles ressources) du Hassaniya et de l'absence de norme orthographique standard, ce projet met en place un pipeline complet incluant un prétraitement linguistique poussé (Normalisation) et le fine-tuning du modèle **AraT5-base**.

---

## ✨ Fonctionnalités
- **Traduction Bidirectionnelle** : Arabe → Hassaniya et Hassaniya → Arabe.
- **Pipeline de Normalisation en 5 étapes** : Traitement avancé du texte pour gérer la diglossie, l'anarchie orthographique (notamment le son /g/ ڨ/گ/ق), et le code-switching fréquent (français/arabe/lettres latines comme "4G" ou "WiFi").
- **Fine-Tuning AraT5** : Entraînement du modèle Seq2Seq `UBC-NLP/AraT5-base` sur un dataset personnalisé de 14 900 paires de phrases.
- **Interface Interactive** : Déploiement d'une application web avec Gradio, hébergée sur Hugging Face Spaces.

---

## 🛠️ Architecture du Pipeline

1. **Nettoyage et Normalisation (Preprocessing)** :
   - Normalisation Unicode NFC.
   - Standardisation des caractères arabes (Harmonisation des Alifs, Hamzas, suppression du Tashkeel).
   - Standardisation spécifique au Hassaniya (Règles Regex pour les pronoms, les démonstratifs et les sons spécifiques).
   - Application d'un dictionnaire de cohérence orthographique.
   - Gestion des termes techniques et étrangers (ex: "connexion" → "كونيكسيون").

2. **Entraînement du Modèle (Fine-Tuning)** :
   - **Modèle de base** : `AraT5-base` (220M paramètres).
   - **Hyperparamètres** : 10 époques, Batch size de 8, Learning rate de 5e-5, utilisation de l'Early Stopping.

3. **Évaluation** :
   - Calcul des métriques **SacreBLEU** et **chrF++** (la métrique chrF++ étant plus pertinente pour les langues morphologiquement riches et les dialectes).

---

## 🚀 Démo Interactive

Vous pouvez tester le modèle directement dans votre navigateur via notre espace Hugging Face :

👉 **[Tester le Traducteur Hassaniya](https://huggingface.co/spaces/hamoud-7/Traducteur-Hassaniya)**

---

## 📂 Structure du Dépôt

- `FR_HSN_Translation_Pipeline.ipynb` : Le notebook Jupyter complet contenant l'intégralité du pipeline (de la normalisation à l'évaluation en passant par l'entraînement).
- `exp1_ar_hsn_training_pairs.csv` : Le jeu de données utilisé pour l'entraînement (si la taille permet son hébergement direct).
- `README.md` : Ce fichier de présentation.

---

## 💻 Comment utiliser le code localement

1. Clonez ce dépôt :
   ```bash
   git clone https://github.com/votre_nom_utilisateur/Traducteur-Hassaniya.git
   ```

2. Installez les dépendances requises :
   ```bash
   pip install transformers torch datasets pyarabic evaluate sacrebleu gradio
   ```

3. Exécutez le Notebook `FR_HSN_Translation_Pipeline.ipynb` via Jupyter ou Google Colab. *Assurez-vous d'avoir accès à un GPU (T4 ou supérieur) pour l'entraînement.*

---

## 📊 Résultats et Améliorations Futures
Les premières itérations montrent une excellente capacité du modèle à saisir la syntaxe hassaniya et à adapter le vocabulaire. 
*Les améliorations futures incluent :*
- L'enrichissement du dataset avec de nouvelles données annotées humainement.
- L'expérimentation avec des modèles plus grands (AraT5-v2, mBART).
- La création d'une API dédiée pour l'intégration mobile.

---
**Développé avec ❤️ pour la préservation et l'intégration du dialecte Hassaniya dans les technologies du langage (NLP).**
