## I. Coordonnées du point de vue
Pour gérer la position du point de vue, nous avons besoin des coordonnées actuelles du véhicule.  
La fonction **dBodyGetPosition(dBodyID)** permet d'avoir les coordonnées du _dBodyID_ passé en paramètres. Elle retourne un tableau de valeurs, et les cases 0, 1 et 2 correspondent respectivement aux coordonnées _X_, _Y_ et _Z_.  
La fonction **dBodyGetRotation(dBodyID)** permet d'avoir les angles de rotation autour des axes _X_, _Y_ et _Z_. Elle retourne un tableau de valeurs, et les cases 0 et 1 correspondent respectivement au sinus et -(cosinus) de l'angle entre l'axe X et la direction du véhicule.  
  
  ![](https://github.com/clement-reynaud/ProjetP23IUTInfoClermont/blob/main/Documentation/schema_trigo.png)

Grâce à ces données, on peut placer le point de vue à une distance constante du _dBodyID_ ciblé ( le véhicule ).
Il faut ajouter -1 fois le sinus de l'angle aux coordonnées _X_ du véhicule, et 1 fois le -(consinus) de l'angle aux coordonnées _Y_ du véhicule. On rajoute 1 au _Z_ du véhicule pour une meilleure vision.  
  
`const dReal* rotation = dBodyGetRotation(obj_body);`   
`xyz[0] = fx+(rotation[0]*(-1));`  
`xyz[1] = fy+(rotation[1]*(1));`  
`xyz[2] = fz+1;`

## II. Orientation du point de vue
Une fois les coordonnées du point de vue calculées, on peut passer à son orientation. Pour cela, on calcule l'angle entre l'axe _X_ de l'espace et la direction du véhicule.  
  
`relx = xx - yx;`  
`rely = xy - yy;`    
`hyp = sqrt(relx * relx + rely * rely);`  
`teta = (relx / hyp);`  
`alphaCos = acos(teta) * 180 / M_PI;` // M_PI = π    
  
Nous avons remarqué que lorsque _rotation[1]_ est positif, les valeurs de l'angle de point de vue doivent être inversées ( pour passer de 180° à -180° ).  

`if (rota[1] < 0) {`  
    `return alphaCos; `  
`}`  
`return -1*alphaCos;`  

## III. Fonction Setter
Pour modifier le point de vue dans l'espace, la fonction à utiliser est **dsSetViewPoint(xyz, hpr)**.  
_X_, _Y_ et _Z_ désignent les coordonnées du point de vue dans l'espace.  
_H_, _P_ et _R_ désignent heading, pitch et roll ( tangage, roulis et cap ).

