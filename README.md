# DREZIGN Connect — Moteur de Recherche IA Multimodal pour le Sourcing Textile B2B

> ⚠️ **Note sur la confidentialité** : Ce projet a été réalisé en tant qu'AI/Data Engineer chez **FabricGard Consulting** pour le compte de **DREZIGN Connect**, une plateforme B2B de sourcing textile. Le code source est **propriétaire** et ne peut pas être publié pour des raisons de confidentialité contractuelle. Ce dépôt présente uniquement l'architecture, la démarche technique et les résultats du projet.

## 🎯 Contexte

DREZIGN Connect est une plateforme B2B permettant à des acheteurs de sourcer des articles textiles (tissus, matières) auprès de fournisseurs, avec une recherche intelligente multimodale (texte, image, voix) sur un catalogue de **12 050 articles textiles** répartis en 5 familles (denim, knit, doublure/lining, PFD, technique).

## 👤 Mon rôle

**Lead AI/Data Engineer** — responsable de la conception et du développement du pipeline de recherche IA de bout en bout.

## 🏗️ Architecture technique

- **Backend** : FastAPI (4 endpoints : recherche texte, image, voix, réindexation admin)
- **Base de données vectorielle** : PostgreSQL + pgvector, indexation HNSW, infrastructure self-hosted (WSL2 + PostgreSQL)
- **Embeddings multilingues** : BAAI/bge-m3 (1024 dimensions), sélectionné après benchmarking comparatif face à all-MiniLM sur la qualité de retrieval
- **Séparation des données** : logique public/admin garantissant que les informations fournisseurs sensibles ne sont jamais exposées via l'API publique
- **Scoring multi-critères** : système de scoring (identité, directionnel, degré, conditionnel) assurant la traçabilité et la discrimination des résultats de recherche

## 🔧 Contributions clés

- Conception du moteur de recherche multimodal (texte, image, voix) et développement des 4 endpoints FastAPI associés
- Correction de bugs NLP critiques (ex. requêtes matières recyclées/organiques retournant zéro résultat par manque de mapping des certifications)
- Normalisation d'un vocabulaire contrôlé pour les finitions (mapping de 31 valeurs brutes)
- Résolution de désalignements FR/EN entre les valeurs stockées en base et les sorties du LLM de parsing
- Diagnostic et correction de problèmes d'indexation (embeddings manquants sur de nouveaux imports)
- Évaluation de la performance de la recherche par image, mise en évidence de limites de discrimination des embeddings et recommandation d'intégration d'un Vision Language Model (VLM)

## 📊 Stack technique

`Python` · `FastAPI` · `PostgreSQL` · `pgvector` · `BAAI/bge-m3` · `Docker` · `Alembic` · `Git`

## 🔒 Pourquoi pas de code ici ?

Ce projet a été développé pour un client dans le cadre d'une mission de consulting. Par accord contractuel, le code source, les données et les prompts internes ne peuvent pas être rendus publics. Ce README a pour but de documenter mon travail et mes compétences techniques de manière transparente, dans le respect de cet engagement.

---
📩 Pour toute question sur ce projet : omrani.doua@gmail.com
