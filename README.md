# Imane Khalloufi

**Élève ingénieure en électronique à l'ENSEEIHT, en 2e année (M1), à Toulouse**

Systèmes embarqués • Traitement du signal • Radiofréquences

J'aime suivre un projet du calcul jusqu'à la mesure : simuler, programmer, puis vérifier que le résultat correspond à la théorie.

> **Je recherche un stage de 3 mois, du 1er juin au 22 septembre 2027.**<br>
> Me contacter : [imane.khalloufi.pro@gmail.com](mailto:imane.khalloufi.pro@gmail.com) • [LinkedIn](https://www.linkedin.com/in/imane-khalloufi-908a1b304/) • [Portfolio](https://imanekhalloufi11.wixsite.com/imane)

## Mes graphes en Python

### [Machine learning avec NumPy](https://github.com/Imane-Khalloufi/machine-learning-calibration) (projet personnel, en cours)

J'apprends à prévoir le décalage de phase d'une antenne à partir de sa température, sur des mesures simulées.

[<img src="images/ml_surapprentissage.png" alt="Erreur selon le degré du polynôme, et courbes obtenues" width="760">](https://github.com/Imane-Khalloufi/machine-learning-calibration)

À gauche, l'erreur de validation remonte quand le modèle devient trop compliqué. À droite, la courbe de degré 4 suit bien les mesures, celle de degré 12 suit aussi le bruit.

| Descente de gradient, avec trois pas | Lapins et renards, par la méthode d'Euler |
|:---:|:---:|
| [<img src="images/ml_descente_gradient.png" alt="Coût à chaque itération pour trois pas" width="380">](https://github.com/Imane-Khalloufi/machine-learning-calibration) | [<img src="images/lapins_renards.png" alt="Évolution des lapins et des renards au cours du temps" width="380">](https://github.com/Imane-Khalloufi/math_problem_solving_python) |
| Un pas de 0,1 converge, un pas de 1,05 diverge. | Les équations de Lotka-Volterra, résolues pas à pas. |

## Ce que je fais

- **Radiofréquences** : stage de recherche chez ANYFIELDS et au laboratoire LAPLACE (06/2026 - 07/2026). J'ai simulé un polariseur sous Ansys HFSS, fabriqué un prototype, puis traité les mesures en Python : réjection d'au moins 13 dB, soit un facteur 20 en puissance.
- **Systèmes embarqués** : robot programmé en C sur processeur Nios II, en binôme. En cours : contrôle d'accès par badge RFID sur microcontrôleur PIC18, en C, et mesure de fréquence pour un capteur optique sur FPGA Artix-7, en équipe.
- **Électronique analogique** : transmission d'un son par infrarouge, en binôme, du dimensionnement sous PSpice à la carte soudée et mesurée à l'oscilloscope.
- **Projet personnel** : réseau de 16 antennes à 2,45 GHz et calibration par intelligence artificielle, en binôme (en cours). Mes premiers modèles de machine learning sont en haut de cette page.

## Projets à découvrir ici

### [Simulateur de circuits en C++](https://github.com/Imane-Khalloufi/simulateur-circuits-cpp)

Réponse de quatre circuits (RC, RLC, détecteur de crête) à cinq types de sources, en programmation orientée objet. Un nouveau circuit s'ajoute par une classe, sans modifier le reste du programme.

<img src="images/simulateur_circuits.png" alt="Réponse des quatre circuits à un créneau" width="600">

### [Robot Bob, piloté en C sur processeur Nios II](https://github.com/Imane-Khalloufi/robot-bob-nios2)

Un robot à quatre roues, conduit au joystick ou capable de suivre seul une ligne au sol. Accès direct aux registres des moteurs et des capteurs, sur une carte FPGA DE1-SoC. Réalisé en binôme.

<img src="images/robot_bob_carte.jpg" alt="Test des afficheurs sur la carte DE1-SoC" width="420">

### [Analyse et filtrage d'un signal réel sous MATLAB](https://github.com/Imane-Khalloufi/Traitement_de_signal)

Recherche des fréquences principales d'un ventilateur, puis filtre numérique qui atténue sa raie à 50 Hz de 67 dB. Réalisé en binôme.

<img src="images/filtrage_ventilateur.png" alt="Signal du ventilateur avant et après filtrage" width="600">

### Autres projets

| Projet | Langage | Contenu |
|---|---|---|
| [Chaîne d'émission MF-TDMA](https://github.com/Imane-Khalloufi/mini-projet-telecom) | MATLAB | Deux utilisateurs, en QPSK et 8-PSK, dans une même trame de liaison satellite |
| [Snake 2000](https://github.com/Imane-Khalloufi/Projet_Snake_C) | C | Jeu en console avec menu, options et sauvegarde des scores, en binôme |
| [Mathématiques numériques](https://github.com/Imane-Khalloufi/math_problem_solving_python) | Python | Méthode d'Euler, suites et intégrales, scripts de classe préparatoire |

## Outils

| Domaine | Outils |
|---|---|
| Programmation | C, C++, Python, MATLAB, VHDL, Bash, Git |
| Conception et simulation | PSpice, Ansys HFSS, ADS, Simulink, Vivado, SolidWorks |
| Mesure et prototypage | Oscilloscope, Arduino, soudure, câblage sur maquette |

## Engagements

- **7Robot**, club de robotique de l'ENSEEIHT : conception du bras du robot sous SolidWorks pour la Coupe de France de robotique 2026 (huitièmes de finale), et responsable communication.
- **Tolosat**, satellite étudiant : simulation de l'antenne Iridium sous Ansys HFSS, dans l'équipe Avionics et RF.
