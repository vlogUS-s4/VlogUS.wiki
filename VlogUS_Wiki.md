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
    <td>10****</td>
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
    <td>Monture pour celullaire</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/CAM%20-%20CellMount.step">Lien</a></td>
    <td>1</td>
  </tr>

  <tr>
    <td>Monture pour celullaire</td>
    <td><a href="https://github.com/vlogUS-s4/VlogUS/blob/6931332fda4a6c505643b6eea43d4c3afb28ba90/CAD/CAM%20-%20CellMount.step">Lien</a></td>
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
    <td>EOAT</td>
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

Vue 1 - Boite pour électronique et piedestal
<p align="center">
  <img src="https://github.com/vlogUS-s4/VlogUS/blob/80b49ce7ee0293fb9efde2df5e68a6883bb53059/Images/Exploded_view_elec.png" alt="Description" width="500">
</p>

Vue 2 - Base et supports moteurs
<p align="center">
  <img src="https://github.com/vlogUS-s4/VlogUS/blob/80b49ce7ee0293fb9efde2df5e68a6883bb53059/Images/Exploded_view_base_support.png" alt="Description" width="500">
</p>