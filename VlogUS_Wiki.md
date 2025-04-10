# VlogUS
VlogUS est un projet open-source dédié au développement d'un robot delta capable de suivre les visages en temps réel grâce à un flux vidéo. Conçu par une équipe de la 69ᵉ promotion en S4, ce wiki documente en détail toutes les étapes nécessaires à sa reproduction, tant sur le plan mécanique que logiciel. Amusez-vous bien !

# 1. Choix de license
Étant donné que notre projet est en open source, nous avons choisi la licence MIT pour sa grande permissivité et sa simplicité. Cette licence offre aux utilisateurs la liberté de modifier, distribuer, exploiter commercialement ou utiliser notre projet de manière privée selon leurs besoins. Cependant, nous n’offrons aucune garantie quant aux conséquences de son utilisation, et les utilisateurs ne peuvent pas nous tenir responsables en cas de préjudice ou de tout autre problème.

Pour une explication détaillée de la licence, consultez le fichier <a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/LICENSE">LICENSE</a>.

# 2. Liste du matériel

<table>
  <tr>
    <th>Pièce</th>
    <th>Prix</th>
    <th>Lien</th>
    <th>Quantité</th>
  </tr>

  <!-- Group 1: Moteurs et Contrôleurs -->
  <tr>
    <td>Moteur pas-à-pas NEMA17</td>
    <td>12.76$</td>
    <td><a href="https://shorturl.at/Sbn0n">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Contrôleur de moteur pas-à-pas</td>
    <td>21.49$</td>
    <td><a href="https://shorturl.at/4I6Ic">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>DYNAMIXEL XL430-W250-T</td>
    <td>73.38$</td>
    <td><a href="https://ca.robotshop.com/products/robotis-dynamixel-xl430-w250-t-smart-servo-actuator?srsltid=AfmBOoqNOOeT-rFJ6zDstJXrGL_keL8BZ4OluOS39x8hdUkF5Xwp5WbXUdk">Lien</a></td>
    <td>3</td>
  </tr>

  <!-- Group 2: Pièces de fixation -->
  <tr>
    <td>M5x20 Vis Socket Head</td>
    <td>0.44$</td>
    <td><a href="https://canadabolts.ca/products/metric-socket-head-cap-full-thread-black-oxide-steel-12-9-m5?variant=45750289006816">Lien</a></td>
    <td>4</td>
  </tr>

  <tr>
    <td>M5x20 tête plate</td>
    <td>0.83$</td>
    <td><a href="https://canadabolts.ca/products/metric-machine-screws-phillips-flat-head-stainless-steel-m5?variant=44790935716064">Lien</a></td>
    <td>4</td>
  </tr>

  <tr>
    <td>M4x16 tête plate</td>
    <td>0.66$</td>
    <td><a href="https://canadabolts.ca/products/metric-machine-screws-phillips-flat-head-stainless-steel-m4?variant=44785627529440">Lien</a></td>
    <td>6</td>
  </tr>

  <tr>
    <td>M4x16 Vis Socket Head</td>
    <td>0.41$</td>
    <td><a href="https://canadabolts.ca/products/metric-socket-head-cap-full-thread-black-oxide-steel-12-9-m4?variant=45728667435232">Lien</a></td>
    <td>6</td>
  </tr>

  <tr>
    <td>M2x10 Vis Socket Head</td>
    <td>0.55$</td>
    <td><a href="https://canadabolts.ca/products/metric-socket-head-cap-head-cap-full-thread-stainless-steel-m2?variant=44785780588768">Lien</a></td>
    <td>4</td>
  </tr>

  <tr>
    <td>M2x20 Vis Pan Head</td>
    <td>0.60$</td>
    <td><a href="https://canadabolts.ca/products/metric-machine-screws-phillips-pan-head-stainless-steel-m2?variant=44790476374240">Lien</a></td>
    <td>12</td>
  </tr>

  <tr>
    <td>Écrous M5</td>
    <td>0.29$</td>
    <td><a href="https://canadabolts.ca/products/metric-hex-nuts-zinc-plated-steel?_pos=1&_sid=e0072ce6b&_ss=r&variant=44667329577184">Lien</a></td>
    <td>4</td>
  </tr>

  <tr>
    <td>Inserts M5</td>
    <td>11.49$</td>
    <td><a href="https://shorturl.at/JvP7u">Lien</a></td>
    <td>16</td>
  </tr>

  <tr>
    <td>Inserts M4</td>
    <td>14.99$</td>
    <td><a href="https://www.amazon.ca/-/fr/dinsertion-thermique-composants-dimpression-plastique/dp/B0D477DN3M/ref=sr_1_5?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=GRR1GIESUAH3&dib=eyJ2IjoiMSJ9.2xDjn_3tJrC7G4XProFNH3m4DSHTvfFsZmVL1auwstn-1mHuYSU7Faaa1qymNK5elBN6-q86s00RmqEl0G0a0NlWd-IcGXFdFeqnsHcTIreikChfIT7rwsfZvZAVK8Aj2whT_-RHgvlTpup8MF497HN72LpoaJAIVCTgQSWyRx9DjivflB_lf4RiqR0QWSeYLhwxC8h5iAEQT-YuoQBd4BsW2Q3AaOzmJYf128N93jtzlzXAaCArhAT1E7CaKdwqaKvOhNb9aUyP-V4zOhr2KwfMQ8rtxF9Jd8z8EmDojCjqBDDaUTpEHm0X0crS9UEBTpOy02aI1j3Enj-sZrHuxSeyP_U990XlhvbxejX_ZA4.47vz2sq0iknIA-ea7cRmw9im2prCf4XgXZRBVUlTDIg&dib_tag=se&keywords=insert%2Bm4&qid=1742407095&s=industrial&sprefix=insert%2Bm4%2Cindustrial%2C86&sr=1-5&th=1">Lien</a></td>
    <td>12</td>
  </tr>

  <!-- Group 3: Raspberry Pi et Accessoires -->
  <tr>
    <td>Raspberry Pi5</td>
    <td>113.95$</td>
    <td><a href="https://www.pishop.ca/product/raspberry-pi-5-8gb/">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>OpenRB-150</td>
    <td>24.90$</td>
    <td><a href="https://en.robotis.com/shop_en/item.php?it_id=902-0183-000">Lien</a></td>
    <td>1</td>
  </tr>

  <!-- Group 4: Composants divers -->
  <tr>
    <td>Joints à rotule</td>
    <td>14.66$</td>
    <td><a href="https://www.amazon.ca/-/fr/dp/B0CXXN4S8R?ref=ppx_yo2ov_dt_b_fed_asin_title">Lien</a></td>
    <td>12</td>
  </tr>

  <tr>
    <td>Roulement à bille</td>
    <td>10.59$</td>
    <td><a href="https://www.amazon.ca/dp/B07RSBMJFT?ref=ppx_pop_mob_ap_share&th=1">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Tiges filetées M5</td>
    <td>15.99$</td>
    <td><a href="https://www.amazon.ca/-/fr/dp/B09LGVJ9DJ?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1">Lien</a></td>
    <td>6</td>
  </tr>

</table>

## 3. Liste des pièces à imprimer
Les pièces suivantes sont imprimées en 3D afin de minimiser la masse du robot. Elles ont toutes un remplissage de 15 % et le slicer utilisé est OrcaSlicer. Elles sont conçues pour être compatibles avec un plateau d'impression de 220 mm x 220 mm.

<table>
  <tr>
    <th>Pièce</th>
    <th>Lien</th>
    <th>Quantité</th>
  </tr>

  <tr>
    <td>Boite pour électronique</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/ELEC%20-%20Boite_Elec.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Plaque arrière du support de caméra</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/CAM%20-%20BackPlate.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Plaque avant du support de caméra</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/CAM%20-%20FrontPlate.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Engrenage #1 pour support de caméra</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/CAM%20-%20CellGear1.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Engrenage #2 pour support de caméra</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/CAM%20-%20CellGear2.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Monture pour cellulaire</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6c7ffb729de210b8ef8cc8d75aaa362c8650ec54/CAD/CAM%20-%20CellMount.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Crémaillère pour caméra</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/35c2d078208981297423ec38565d2c551688e408/CAD/CAM%20-%20CREMAILLERE.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Bras droit pour cellulaire</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/35c2d078208981297423ec38565d2c551688e408/CAD/CAM%20-%20BRASDROIT.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Bras gauche pour cellulaire</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/35c2d078208981297423ec38565d2c551688e408/CAD/CAM%20-%20BRASGAUCHE.stepg">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Base du robot</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/FRM%20-%20Base.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Stand</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/FRM%20-%20Stand.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Effecteur</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/FRM%20-%20TCP.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Support moteurs</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/FRM%20-%20Support%20moteur.step">Lien</a></td>
    <td>3</td>
  </tr>

  <tr>
    <td>Biceps</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/FRM%20-%20Biceps.step">Lien</a></td>
    <td>3</td>
  </tr>

</table>

# 4. Assemblage
## 4.1. Mécanique
L'assemblage mécanique du robot peut se faire en quatre (4) parties. Pour voir l'assemblage final, cliquez <a href="https://cad.onshape.com/documents/75894daee8d1331d3fe6ba22/w/f7bc529735257cf97db7f0ba/e/77d0bcf8d3ab793f62f99525">ici</a>. Sinon, les vues suivantes pourront être utiles :


Vue 1 - Boite pour électronique et piédestal:

La boite électrique est tenue au piédestal avec 4 vis Socket head M5x20 ainsi que 4 écrous M5.

<p align="center">
  <img src="https://github.com/vlogUS-s4/VlogUS/blob/80b49ce7ee0293fb9efde2df5e68a6883bb53059/Images/Exploded_view_elec.png" alt="Description" width="500">
</p>

Vue 2 - Base et supports moteurs

La base circulaire du robot est fixée au piédestal avec 4 vis à tête plate M5x20. Quatre (4) inserts sont dans dans le piédestal. Les supports à moteur sont tenus à la base circulaire avec 6 vis à tête plate M4x16. Dans les 2 trous des supports, mettre des inserts M4.

<p align="center">
  <img src="https://github.com/vlogUS-s4/VlogUS/blob/80b49ce7ee0293fb9efde2df5e68a6883bb53059/Images/Exploded_view_base_support.png" alt="Description" width="500">
</p>

Vue 3 - Moteurs, biceps et tiges

Les moteurs sont tenus avec 4 vis M2.5x20 aux supports. Les deux trous au bout du biceps permettent de mettre des inserts M5 afin de pouvoir y visser les joints à rotule. Les tiges filetées se vissent dans les côtés femelles des joints à rotules. Les biceps sont tenus sur les moteurs à l'aide de 4 vis M2x20. 

<p align="center">
  <img src="https://github.com/vlogUS-s4/VlogUS/blob/80b49ce7ee0293fb9efde2df5e68a6883bb53059/Images/Exploded_view_bicep_motor.png" alt="Description" width="500">
</p>

Vue 4 - Support à caméra

Le support caméra est imprimé en 3D. Il est maintenu au robot avec 4 vis M4x16. 2 vis M4x16 tiennent mécanisme de sur la monture. Toutes les autres pièces sont tenues par compression. Le moteur pas-à-pas NEMA17 est maintenu sur la base par 4vis M2x10. 

<p align="center">
  <img src="https://github.com/vlogUS-s4/VlogUS/blob/3a1c1e7000e2c32e76ba08c056387e5e21e18d60/Images/Exploded_View_top.png" alt="Description" width="500">
</p>

## Électrique

La figure suivante présente les branchements requis pour faire fonctionner le système VlogUS. Il est possible d'utiliser des ports GPIO différents sur le Raspberry Pi. Il est aussi nécessaire de calibrer le courant maximal passant dans le contrôleur du moteur pas à pas. Ce dernier est en mesure de supporter 1,2A au maximum, mais cela le fait surchauffer. Puisque le couple maximal n'est pas necéssaire, il est décidé de seulement lui envoyer 0,8A. Afin de le calibrer il faut un multimètre et deux sources de tension, une à 12V et l'autre à 3.3V ou 5V(Dépends de la tension de votre microcontrôleur). Un tournevis, un breadboard et des pinces crocodiles sont aussi necéssaires. Des lunettes de sécurité sont fortement recommandées.

<div style="margin-left: 20px;">
  <h3>Étapes pour calibrer le courant au moteur pas-à-pas :</h3>
  <ol>
    <li>Trouvez la valeur de la résistance de détection(Rsense) de votre contrôleur de moteur pas à pas. Celle-ci peut être déterminée en mesurant la résistance près du cadran à l'aide d'un multimètre. Dans le cas du A4988 utilisé dans ce projet, la résistance mesurée était de 0,05 Ω. Cependant, cette valeur peut varier selon le fabricant, il est donc important de la vérifier.</li>
    <li>Trouver la valeur de Vref à l'aide de l'équation de courant limite. Dans le cas du A4988, l'équation est Imax*8*Rsense = Vref. L'objectif est de déterminer la valeur de Vref correspondant à Imax. Donc quand nous évaluons: (0,8A)*8*(0,05Ω) = 0,32V.</li>
    <li>Commencez par installer le contrôleur sur le breadboard sans rien connecter ni allumer. Branchez ensuite la borne positive d'une source de tension de 12V à la pin VMOT du contrôleur et la borne négative au GND adjacent. Répétez l’opération avec une source de tension de 3,3V ou 5V en la connectant à la pin VDD. Assurez-vous de ne pas brancher les pins 1A, 1B, 2A et 2B au moteur, car la valeur de Vref pourrait être fausse et risque d’endommager le moteur. Gardez vos sources de tension éteintes.</li>
    <li>À l'aide d'un multimètre réglé en mode tension, connectez la borne positive au cadran (si votre tournevis est métallique, branchez le dessus et vous pouvez l'utiliser directement pour la mesure) et la borne négative à un GND. Une fois les connexions en place, allumez vos sources de tension.</li>
    <li>À l’aide du tournevis, tournez lentement le cadran jusqu’à atteindre la valeur de Vref souhaitée. Faites-le progressivement pour ajuster précisément la tension. Une fois que la valeur de Vref est atteinte, éteignez vos sources de tension et débranchez ensuite les fils.</li>
  </ol>
</div>

<p align="center">
  <img src="https://github.com/vlogUS-s4/VlogUS/blob/fee794c3f0240d46c1917d0977c780ab42315f6b/Images/KiCad_schematics.png" alt="Description" width="500">
</p>

L'image ci-dessous, montre les tensions utilisées pour que le robot fonctionne de manière optimale.

<p align="center">
  <img src="https://github.com/vlogUS-s4/VlogUS/blob/fee794c3f0240d46c1917d0977c780ab42315f6b/Images/schema_elec.png" alt="Description" width="500">
</p>


## Informatique
Du côté informatique, les programmes fonctionnent fonctionnent su VSCode V1.98.2. Nous avions fait une mise-à-jour, mais la version suivante était instable. PlatformIO permet de programmer le OpenRB, donc les moteurs.

<div style="margin-left: 20px;">
  <h3>Installer l'extension PlatformIO dans VSCode :</h3>
  <ol>
    <li>Dans l'onglet « Extensions », rechercher « PlatformIO » et l'installer </li>
  </ol>

  <h3>Téléverser le code dans le OpenRB :</h3>
  <ol>
    <li>Dans l'onglet « Extensions », rechercher « PlatformIO » et l'installer </li>
    <li>Ouvrir le dossier /path/Vers/Le/Projet/<b>VlogUS/OpenRB</b> </li>
  </ol>



  <h3>Créer l'exécutable à partir du C++ :</h3>
  <ol>
    <li>Dans l'onglet « Extensions », rechercher « CMake Tools » et l'installer </li>
    <li>Cliquer sur le bouton Build</li>
  </ol>

  <h3>Créer l'environnement Python :</h3>
  <ol>
    <li>Écrire « cd /path/Vers/Le/Projet/ » dans le terminal</li>
    <li>Écrire « python3 -m venv myenv » dans le terminal</li>
    <li>Écrire « myenv/scripts/Activate.ps1 » dans le terminal</li>
    <li>Écrire « pip install -r requirements.txt » dans le terminal</li>
    <li>Modifier la ligne « EXE_PATH = r'C:\Users\mccab\Desktop\gitProjet\VlogUS\cinematiqueInverse\build\MyProject.exe' » pour votre chemin vers l'exécutable de C++. 
    </li>
    <li>Modifier la ligne pour votre chemin vers les clés SSL. 
        ssl_context=(
            r'C:\Users\mccab\Desktop\gitProjet\VlogUS\cert.pem',
            r'C:\Users\mccab\Desktop\gitProjet\VlogUS\key.pem'
    </li>
  </ol>

  <h3>Faire fonctionner le code :</h3>
  <ol>
    <li>Écrire « cd /path/Vers/Le/Projet/ » dans le terminal</li>
    <li>Écrire « source myenv/bin/activate » dans le terminal</li>
    <li>Écrire « python3 app.py » dans le terminal</li>
    <li>Un URL devrait apparaître dans le terminal. Ex: https://192.168.0.20</li>
    <li>Entrer l'URL dans un navigateur sur votre appareil mobile. Ex: https://192.168.0.20</li>
  </ol>
</div>


# Améliorations proposées pour VlogUS

## Côté mécanique
- **Zone atteignable de l’effecteur** : Allonger les biceps et avant-bras pour suivre des mouvements plus éloignés et éviter de sortir du cadre caméra.  
  - Nécessite d’augmenter la hauteur de la base pour éviter que les bras touchent la table.
- **Équilibrage de l’effecteur** : Optimiser la position du support caméra pour contrebalancer le moteur pas à pas, assurant une caméra horizontale (non inclinée).
- **Renfort de la base** : Ajouter des renforts à la boîte électronique (trou des fils) pour éviter la déformation lors de mouvements rapides.

## Côté informatique
- **Fluidité et précision des mouvements** : Réduire les saccades pour améliorer la qualité vidéo.  
  - Problème : Le Raspberry Pi manque de puissance pour analyser les images et gérer les tâches simultanément.
  - Solution : Passer à un micro-ordinateur plus performant, comme le **Jetson Nano**.