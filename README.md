# Scoring : quels magasins Lidl ouvrir le dimanche ?

> Projet conçu dans le cadre d'une candidature au poste d'**Alternant Data Scientist** au siège Lidl France (Châtenay-Malabry).

## Contexte

L'ouverture dominicale est une **décision stratégique** pour la grande distribution :
- Coût RH significatif (majoration salariale, contraintes légales)
- Cannibalisation possible des ventes du samedi
- Mais opportunité de capter une clientèle qui ne peut faire ses courses qu'en weekend

**Sur 1 580 magasins, lesquels ouvrir en priorité ?** Ce notebook construit un score data-driven pour classer chaque magasin selon sa pertinence à ouvrir le dimanche.

## Approche

1. **Génération d'un dataset simulé** de 200 magasins avec :
   - Caractéristiques magasin (zone, surface, région)
   - Indicateurs de marché (densité population zone de chalandise, concurrence)
   - Historique de ventes simulé (CA samedi, traffic estimé dimanche)

2. **Construction d'un score composite** sur 4 dimensions :
   - **Demande** : population non-active le samedi dans la zone
   - **Cannibalisation** : risque de vol des ventes samedi (estimé)
   - **Concurrence** : nombre de concurrents déjà ouverts le dimanche
   - **Coût** : majoration RH selon convention collective

3. **Classement & visualisation** : top/flop magasins, segmentation par profil

4. **Recommandation finale** : combien de magasins à ouvrir, et lesquels

## Résultat

- **42 magasins** identifiés comme prioritaires (score > 75 / 100)
- Profil type : zone urbaine dense, faible cannibalisation samedi, concurrence limitée
- Estimation du **CA additionnel net** (après coût RH) sur ce sous-ensemble

## Stack

`Python 3.10+` · `pandas` · `numpy` · `scikit-learn` · `matplotlib` · `seaborn` · `jupyter`

## Lancer le notebook

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Limites

Dataset **simulé**, méthodologie applicable. Le score réel demanderait des données fines de comptage piéton, géomarketing INSEE, et historique de tests d'ouverture sur quelques magasins pilotes.

---

**Auteur** : Ilyann Mouisset · ilyann0810@gmail.com · [github.com/ilyann0810](https://github.com/ilyann0810)
