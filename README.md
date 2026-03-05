# Résolution du Sac à Dos 0/1 par Programmation Dynamique

## 📋 Description du projet
Ce projet propose une implémentation interactive et pédagogique de l'algorithme de programmation dynamique pour résoudre le problème classique du Sac à Dos 0/1 (0/1 Knapsack Problem). Développé dans un notebook Google Colab, il offre une interface riche permettant de visualiser pas à pas la construction de la solution optimale, le backtracking, et d'analyser les performances de l'algorithme.

**Auteurs** : Basma HAIMER, Aya SABRI, Saida ELMASSAOUDI

**Encadrant** : M. KASMI

**Master** : ISI (Ingénierie des Systèmes d'Information)

**Année** : 2025/2026

## ✨ Fonctionnalités
### 3 modes de saisie :

**Manuel** : saisie personnalisée des objets (noms, poids, valeurs)

**Prédéfini** : exemple classique (4 objets, capacité 7)

**Aléatoire** : génération automatique avec paramètres ajustables

### Visualisations interactives :

1. Affichage formaté du résumé statistique (valeur optimale, poids, sélection)
2. Tableau détaillé des objets avec cumuls
3. Trace textuelle du backtracking
4. Comparaison DP 2D vs DP 1D (compromis espace-temps)
5. Graphiques d'analyse (matplotlib) : distribution des valeurs, poids, ratios, camembert
6. Construction pas-à-pas de la table DP avec slider interactif
7. Heatmap du backtracking avec chemin surligné

### Analyse et validation :

1. Benchmark comparatif DP vs Force Brute
2. Batterie de 10 tests exhaustifs (100% réussite)
3. Analyse de l'impact du nombre d'objets (n) et de la capacité (W)

## 🛠️ Outils et technologies utilisés
<table>
    <tr>
        <th>Technologie</th>
        <th>tilisation</th>
    </tr>
    <tr>
        <td>Python 3</td>
        <td>Langage de programmation principal</td>
    </tr>  
    <tr>
        <td>Google Colab</td>
        <td>Environnement d'exécution interactif</td>
    </tr> 
    <tr>
        <td>NumPy</td>
        <td>Calculs matriciels et manipulation de données</td>
    </tr> 
    <tr>
        <td>Matplotlib</td>
        <td>Création de graphiques (barres, courbes, camemberts)</td>
    </tr> 
    <tr>
        <td>Seaborn</td>
        <td>Génération de heatmaps pour visualiser les tables DP</td>
    </tr> 
    <tr>
        <td>IPywidgets</td>
        <td>Éléments interactifs (sliders, boutons, champs de texte)</td>
    </tr> 
    <tr>
        <td>IPython.display</td>
        <td>Affichage HTML/CSS enrichi</td>
    </tr> 
    <tr>
        <td>Tabulate</td>
        <td>Formatage de tableaux</td>
    </tr> 
    <tr>
        <td>Random / Time</td>
        <td>Génération de données aléatoires et mesures de performance</td>
    </tr>
</table> 

## 🚀 Comment exécuter le projet
### Méthode 1 : Exécution directe sur Google Colab (recommandée)
1. Accéder au notebook :

Cliquez sur le lien suivant : https://colab.research.google.com/drive/17X8-OXTJHtnzc8yzyseYrMbHq3H6v6cK?usp=sharing

Ou téléchargez le fichier .ipynb depuis le dépôt et importez-le sur https://colab.research.google.com/

2. Exécuter toutes les cellules :

Menu → Exécution → Tout exécuter
Ou utilisez le raccourci Ctrl+F9

3. Lancer l'interface :

Après exécution, une cellule affichera le message :
```text
Moteur et interface chargés !
Exécutez la cellule ci-dessous pour lancer l'application.
```
Exécutez la cellule suivante contenant lancer_interface()

4. Interagir avec l'interface :

Choisissez un mode de saisie (Manuel, Prédéfini, Aléatoire)
Entrez vos données ou utilisez l'exemple
Sélectionnez les options de visualisation souhaitées
Cliquez sur "Lancer la résolution"

### Méthode 2 : Exécution en local (Jupyter Notebook)
1. **Prérequis** :

Python 3.7 ou supérieur installé

Jupyter Notebook ou JupyterLab

2. **Installer les dépendances** :

```bash
pip install numpy matplotlib seaborn ipywidgets tabulate
```

3. **Activer les widgets (nécessaire pour l'interactivité)** :

```bash
jupyter nbextension enable --py widgetsnbextension
```

4. **Lancer le notebook** :

```bash
jupyter notebook
```

Puis ouvrez le fichier du projet.

## 📁 Structure du code
```text
├── Fonctions algorithmiques
│   ├── sac_a_dos_01()      # Version 2D avec backtracking
│   └── sac_a_dos_1D()      # Version optimisée (mémoire 1D)
│
├── Fonctions de visualisation
│   ├── render_solution()     # Affichage HTML structuré
│   ├── render_charts()       # Graphiques matplotlib
│   ├── render_stepbystep()   # Visualisation pas-à-pas avec slider
│   └── render_backtracking() # Heatmap du backtracking
│
├── Fonctions d'analyse
│   ├── render_tests()        # Batterie de tests
│   └── render_benchmark()    # Analyse comparative
│
└── Interface principale
    └── lancer_interface()    # Orchestrateur
```

## 📊 Exemple d'utilisation
**Données test** :

Livre (p=2, v=3)

Radio (p=3, v=4)

Téléphone (p=4, v=5)

Ordinateur (p=5, v=6)

Capacité : W = 7

**Résultat obtenu** :

Valeur optimale : 9

Objets sélectionnés : Radio + Téléphone

Poids total : 7 (100% capacité utilisée)

## 🧪 Tests et validation
Le projet inclut une batterie de **10 tests exhaustifs** couvrant :

<ul>
    <li>Cas classiques</li>
    <li>Cas prédéfini</li>
    <li>Capacité nulle</li>
    <li>Objets trop lourds</li>
    <li>Objet unique - pris </li>
    <li>Objet unique - trop lourd</li>
    <li>Tous ideniques </li>
    <li>Poids unitaires</li>
    <li>Capacité exacte</li>
    <li>Grand nombre d'objets</li>
</ul>

**Taux de réussite : 100%**

## 📈 Résultats de performance
**Complexité temporelle** : O(n × W)

**Complexité spatiale** :

Version 2D : O(n × W)

Version 1D : O(W)

**Comparatif DP vs Force Brute** (n=20) :

DP : 0,52 ms

Force Brute : 18,5 s (35 000× plus lent)

## 🔮 Perspectives d'amélioration
<ul>
    <li>Gestion des poids et valeurs réels (flottants)</li>
    <li>Implémentation d'autres variantes (sac fractionnaire, multi-objectifs)</li>
    <li>Fonctionnalités d'export (PDF, images)</li>
    <li>Intégration de méthodes complémentaires (branch and bound, algorithmes génétiques)</li>
    <li>Version web standalone (Streamlit, Dash)</li>
    <li>Extension à d'autres problèmes d'optimisation</li>










