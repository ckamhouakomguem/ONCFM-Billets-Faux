Détection de Faux Billets – Analyse & Modélisation Interprétable
📌 Contexte du projet

Ce projet a pour objectif de détecter automatiquement les faux billets à partir de mesures physiques (longueur, marges, hauteurs, diagonale), en combinant :

une analyse exploratoire des données (EDA) approfondie

une modélisation interprétable via Dataiku DSS

Le projet a été conçu dans une logique métier, en mettant l’accent sur la compréhension des variables, la qualité des données et la lisibilité des résultats.

📂 Données

1500 billets

7 variables :

is_genuine (cible : vrai / faux billet)

diagonal

height_left

height_right

margin_low

margin_up

length

📌 Données majoritairement complètes (quelques valeurs manquantes sur margin_low).

📊 Analyse Exploratoire des Données (EDA)

L’analyse exploratoire a été réalisée à l’aide de Python (Pandas, Seaborn, Matplotlib) directement dans Dataiku DSS, afin de comprendre la structure des données et d’identifier les variables discriminantes pour la détection des faux billets.

🔹 Chargement des données
import dataiku
import pandas as pd

df = dataiku.Dataset("billets_1_").get_dataframe()
df.head()

🔹 Structure et types des données
df.info()


Constats :

1500 observations

7 variables

1 variable cible (is_genuine)

6 variables numériques continues

Valeurs manquantes uniquement sur margin_low (37 lignes)

🔹 Statistiques descriptives
df.describe()


Cette étape permet de :

Comprendre les plages de valeurs

Vérifier la cohérence des mesures physiques

Détecter d’éventuelles anomalies

🔹 Analyse des valeurs manquantes
df.isnull().sum()


➡️ Les valeurs manquantes étant peu nombreuses, elles ont été exclues pour certaines analyses visuelles.

📈 Visualisations exploratoires
Distributions des variables numériques
import matplotlib.pyplot as plt

df.hist(figsize=(12, 8))
plt.tight_layout()
plt.show()


🎯 Objectif :

Observer la dispersion des mesures

Identifier les asymétries ou valeurs extrêmes

Distribution de la longueur selon la classe
import seaborn as sns
import matplotlib.pyplot as plt

plt.figure()
sns.histplot(data=df, x="length", hue="is_genuine", kde=True)
plt.title("Distribution de la longueur des billets")
plt.show()


🔍 Observation clé :
La variable length montre une séparation nette entre vrais et faux billets.

Symétrie hauteur gauche / droite
plt.figure()
sns.scatterplot(
    data=df,
    x="height_left",
    y="height_right",
    hue="is_genuine"
)
plt.title("Symétrie gauche / droite des billets")
plt.show()


🎯 Permet d’évaluer la régularité physique des billets.

Analyse multivariée (Pairplot)
sns.pairplot(
    df,
    hue="is_genuine",
    vars=[
        "diagonal",
        "height_left",
        "height_right",
        "margin_low",
        "margin_up",
        "length"
    ]
)
plt.show()


🔍 Cette visualisation met en évidence :

Des séparations naturelles entre classes

Une bonne séparabilité dans plusieurs dimensions

Matrice de corrélation
plt.figure()
sns.heatmap(
    df.drop(columns="is_genuine").corr(),
    annot=True,
    cmap="coolwarm"
)
plt.title("Matrice de corrélation")
plt.show()


🎯 Objectifs :

Identifier les relations entre variables

Vérifier l’absence de colinéarité excessive

 Relation longueur / marge basse
plt.figure()
sns.scatterplot(
    data=df,
    x="length",
    y="margin_low",
    hue="is_genuine"
)
plt.title("Longueur vs marge basse")
plt.show()


✅ Couple de variables fortement discriminant, confirmé ensuite par la modélisation.

🧠 Synthèse EDA

L’analyse exploratoire a permis de :

Identifier les variables les plus informatives (length, margin_low, margin_up)

Vérifier la cohérence physique des données

Justifier le choix d’un modèle linéaire interprétable

Guider efficacement la phase de modélisation

1️⃣ Analyse de la structure et des statistiques

Vérification des types de variables

Statistiques descriptives (moyenne, écart-type, quartiles)

Contrôle des valeurs manquantes

🎯 Objectif : comprendre la distribution et la cohérence des mesures physiques.

2️⃣ Distributions univariées

Histogrammes de toutes les variables numériques

Identification des plages normales de variation

➡️ Les mesures sont très resserrées, ce qui est cohérent avec des dimensions industrielles.

3️⃣ Analyse par classe (is_genuine)

Distribution de la variable length selon le type de billet

Visualisation avec histogrammes et densités

🔍 Constat clé :
La longueur des billets est fortement discriminante entre vrais et faux billets.

4️⃣ Analyse de la symétrie physique

Scatter plot height_left vs height_right

Séparation claire entre les classes

🎯 Les faux billets présentent plus d’irrégularités gauche/droite.

5️⃣ Analyse multivariée

Pairplot sur l’ensemble des variables numériques

Visualisation simultanée des séparations entre classes

➡️ Plusieurs combinaisons de variables montrent une séparabilité naturelle.

6️⃣ Corrélations entre variables

Matrice de corrélation (heatmap)

🎯 Vérification de la redondance entre variables avant modélisation.

7️⃣ Relations clés pour le métier

length vs margin_low

Visualisation des zones à risque (faux billets)

✅ Ces analyses ont directement guidé le choix du modèle.

🤖 Modélisation

La modélisation a été réalisée sans code Python, directement via le Visual ML de Dataiku DSS, afin de :

garantir la reproductibilité

privilégier l’interprétabilité

se rapprocher d’un contexte entreprise

Modèles testés :

Régression Logistique (interprétable)

Arbre de décision (comparaison)

✅ Modèle retenu :

Régression Logistique

ROC AUC ≈ 1.00

Accuracy ≈ 99 %

Recall = 100 %

Très faible taux de faux positifs / faux négatifs

Les variables les plus importantes :

length

margin_low

margin_up

🧠 Conclusion

Ce projet montre qu’une approche simple, bien explorée et interprétable peut conduire à des performances excellentes.

Il met en valeur :

une démarche EDA structurée

une lecture métier des données

l’usage efficace de Dataiku DSS pour l’analyse et la modélisation