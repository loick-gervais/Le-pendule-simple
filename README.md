# Simulation et estimation de la période d’un pendule

## Description

Ce projet explore la dynamique d’un pendule simple, un système classique de physique non linéaire. Malgré sa simplicité apparente, le pendule constitue un modèle fondamental permettant d’étudier des phénomènes dynamiques non linéaires.

Dans ce travail, on s’intéresse à un cas simple mais instructif, pour lequel il existe également des résultats analytiques connus. L’objectif est de comparer ces résultats théoriques avec une estimation numérique et statistique de la période obtenue à partir de données simulées.

Le projet consiste à simuler la dynamique du pendule, ajouter un bruit de mesure afin de reproduire des conditions expérimentales réalistes, puis estimer la pseudo-période du système à partir des passages par zéro de l’angle.

Deux situations sont étudiées :
- un pendule simple sans dissipation
- un pendule avec frottement visqueux

Enfin, on étudie la dépendance de la période du pendule en fonction de l’angle initial et on compare les résultats obtenus par simulation avec la formule analytique connue.

## Méthode

### Simulation du mouvement

L’équation différentielle du pendule est résolue numériquement avec `scipy.integrate.odeint`.

Le système simulé est caractérisé par :
- un angle initial θ₀
- une vitesse angulaire initiale ω₀
- la longueur du fil L
- l’accélération de la pesanteur g

La résolution numérique fournit l’évolution temporelle de :
- l’angle θ(t)
- la vitesse angulaire ω(t)

### Ajout de bruit expérimental

Afin de reproduire une situation de mesure réaliste, un bruit gaussien est ajouté à l’angle simulé :

θ_mesuré(t) = θ(t) + bruit

où le bruit suit une distribution normale de moyenne nulle.

### Estimation statistique de la période

La pseudo-période est estimée à partir des données bruitées en :

- détectant les instants où l’angle est proche de zéro  
- regroupant ces points en clusters correspondant aux passages par zéro  
- calculant les intervalles de temps entre deux passages successifs  

La moyenne de ces intervalles fournit une estimation statistique de la période du système.

Cette estimation est ensuite comparée à la période analytique attendue, ce qui permet d’évaluer la précision de la méthode en présence de bruit.

### Étude de la dépendance de la période

Le projet inclut également une étude de la variation de la période en fonction de l’angle initial.

Pour de petits angles, la période est approximativement donnée par la formule classique du pendule harmonique. Cependant, lorsque l’angle initial augmente, les effets non linéaires deviennent significatifs et la période dépend explicitement de l’amplitude.

Les périodes obtenues par simulation sont donc comparées aux prédictions analytiques, et les résultats sont visualisés sur un graphique montrant la dépendance de la période en fonction de l’angle initial.

## Résultats

La comparaison entre les simulations numériques et la formule analytique est illustrée par le graphique suivant :

![Comparaison période analytique vs simulation](images/period_vs_angle.png)

Ce graphique montre la dépendance de la période du pendule en fonction de l’angle initial, avec :
- la courbe analytique théorique  
- les résultats issus des simulations numériques  

On observe que les simulations reproduisent correctement l’augmentation de la période lorsque l’amplitude initiale augmente, mettant en évidence les effets non linéaires du système.

## Pendule avec frottement

Une seconde version du modèle inclut un terme de dissipation visqueuse caractérisé par un coefficient de frottement k.

Ce terme entraîne une décroissance progressive de l’amplitude et modifie la dynamique du système.

L’impact de cette dissipation sur l’estimation de la pseudo-période peut ainsi être étudié.

## Technologies utilisées

- Python  
- NumPy  
- Pandas  
- SciPy  
- Matplotlib  

## Installation

Cloner le repository :

```bash
git clone https://github.com/username/pendulum-simulation
cd pendulum-simulation
