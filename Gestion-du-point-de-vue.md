# Coordonnées du point de vue
## I. Fonctions d’acquisition des données
Pour gérer la position du point de vue, nous avons besoin des coordonnées actuelles du véhicule.  
La fonction **dBodyGetPosition(dBodyID)** permet d'avoir les coordonnées du _dBodyID_ passé en paramètres. Elle retourne un tableau de valeurs, et les cases 0, 1 et 2 correspondent respectivement aux coordonnées _X_, _Y_ et _Z_.  
La fonction **dBodyGetRotation(dBodyID)** permet d'avoir les angles de rotation autour des axes _X_, _Y_ et _Z_. Elle retourne un tableau de valeurs, et les cases 0 et 1 correspondent respectivement au sinus et -(cosinus) de l'angle entre l'axe X et la direction du véhicule.  
  

Grâce à ces données, on peut placer le point de vue à une distance constante du _dBodyID_ ciblé ( le véhicule ).
Il faut ajouter -1 fois le sinus de l'angle aux coordonnées _X_ du véhicule, et 1 fois le -(consinus) de l'angle aux coordonnées _Y_ du véhicule. On rajoute 1 au _Z_ du véhicule pour une meilleure vision.  
  
`const dReal* rotation = dBodyGetRotation(obj_body);`   
`xyz[0] = fx+(rotation[0]*(-1));`  
`xyz[1] = fy+(rotation[1]*(1));`  
`xyz[2] = fz+1;`

## II. Fonction Setter
Pour modifier le point de vue dans l'espace, la fonction à utiliser est **dsSetViewPoint(xyz, hpr)**.  
_X_, _Y_ et _Z_ désignent les coordonnées du point de vue dans l'espace.  
_H_, _P_ et _R_ désignent heading, pitch et roll ( tangage, roulis et cap ).

