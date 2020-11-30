Le fichier modifié est demo_buggy.cpp  
  
## Changements dans les déclarations 
Dans les déclarations précédentes on avait :   
`static dBodyID body[4]` qui contenait le chassis et 3 roue. Voulant ajouter une roue j'ai eu un problème :  
` body[5]` était trop grand, on ne peut pas faire un dBodyID plus grand que 4. J'ai donc du diviser ce dBodyID en 2.  
J'ai donc fait un `dBodyID roues[4]` et un `dBodyID chassis[1]`  
Il a fallut aussi faire un `static dGeomID sphere[4]` au lieu du tableau de 3 (pour dessiner la 4ème roue).  
Le dJointID a été renommé par `jointChassis_roues[4]` (jointChassis_roues[0] et jointChassis_roues[1] sont les joints des roues avant qui sont les roues motrices)  
On a donc 2 dBodyID, un pour les roues et un pour le chassis. Et Les joints sont entre les roues et le chassis.  
  
---------------------------------------------------------------------------------------------------------------
## Changement de la vitesse
Changements à la vitesse :   
Il a fallut donc maintenant donner une vitesse et une rotation à la seconde roue.   
  
Le code de la partie motor est dédoublé. On a donc comme avant :  
`dJointSetHinge2Param (jointChassis_roues[0],dParamVel2,-speed);`  
`dJointSetHinge2Param (jointChassis_roues[0],dParamFMax2,0.1);`  
  
Avec en plus la même chose avec jointChassi_roues[1].  
  
J'ai créé une variable v2 et renommé v en v1.  On a donc une variable de vitesse pour chaque roue. Le calcul de la vitesse de la rotation restent inchangés par rapport à la démo, juste dédoublé.  
On a donc :   
`dReal v1 = steer - dJointGetHinge2Angle1 (jointChassis_roues[0]);`  
    `if (v1 > 0.1) v1 = 0.1;`  
    `if (v1 < -0.1) v1 = -0.1;`  
    `v1 *= 10.0;`  
    `dJointSetHinge2Param (jointChassis_roues[0],dParamVel,v1);`  
    `dJointSetHinge2Param (jointChassis_roues[0],dParamFMax,0.2);`  
    `dJointSetHinge2Param (jointChassis_roues[0],dParamLoStop,-0.75);`  
    `dJointSetHinge2Param (jointChassis_roues[0],dParamHiStop,0.75);`  
    `dJointSetHinge2Param (jointChassis_roues[0],dParamFudgeFactor,0.1);`  
  
Avec la même chose pour jointChassis_roues[2] avec v2 au lieu de v1;  
  
---------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------
  
## Changements dans le main
Dans le main :   
Il faut changer la plupart des for pour qu'ils prennent les bons paramètres, vu qu'on a changé le dBodyID.  
Pour la création du chassis :   
`chassis[0] = dBodyCreate (world);`  
  `dBodySetPosition (chassis[0],0,0,STARTZ);`  
  `dMassSetBox (&m,1,LENGTH,WIDTH,HEIGHT);`  
  `dMassAdjust (&m,CMASS);`  
  `dBodySetMass (chassis[0],&m);`  
  `box[0] = dCreateBox (0,LENGTH,WIDTH,HEIGHT);`  
  `dGeomSetBody (box[0], chassis[0]);`  

---------------------------------------------------------------------------------------------------------------

## Création des roues
Pour la création des roues :   
`for (i=0; i<=3; i++) {`  
    `roues[i] = dBodyCreate (world);`  
    `dQuaternion q;`  
    `dQFromAxisAndAngle (q,1,0,0,M_PI*0.5);`  
    `dBodySetQuaternion (roues[i],q);`  
    `dMassSetSphere (&m,1,RADIUS);`  
    `dMassAdjust (&m,WMASS);`  
    `dBodySetMass (roues[i],&m);`  
    `sphere[i] = dCreateSphere (0,RADIUS);`  
    `dGeomSetBody (sphere[i], roues[i]);`  
  `} `  
`dBodySetPosition(roues[0], 0.5*LENGTH, WIDTH*0.5, STARTZ-HEIGHT*0.5);`  
`dBodySetPosition(roues[1], 0.5*LENGTH, -WIDTH*0.5, STARTZ-HEIGHT*0.5);`  
`dBodySetPosition (roues[2], -0.5*LENGTH, WIDTH*0.5, STARTZ-HEIGHT*0.5);`  
`dBodySetPosition (roues[3], -0.5*LENGTH, -WIDTH*0.5, STARTZ-HEIGHT*0.5);`  
  
---------------------------------------------------------------------------------------------------------------

## Création des joints
La création des joints :   
`for (i=0; i<=3; i++) {`  
    `jointChassis_roues[i] = dJointCreateHinge2 (world,0);`  
    `dJointAttach (jointChassis_roues[i],chassis[0],roues[i]);`  
    `const dReal *a = dBodyGetPosition (roues[i]);`  
    `dJointSetHinge2Anchor (jointChassis_roues[i],a[0],a[1],a[2]);`  
    `dJointSetHinge2Axes (jointChassis_roues[i], zunit, yunit);`  
`}`  
  
---------------------------------------------------------------------------------------------------------------

## Création des suspensions 
La création des suspensions :   
`for (i=0; i<4; i++) {`  
    `dJointSetHinge2Param (jointChassis_roues[i],dParamSuspensionERP,0.4);`  
    `dJointSetHinge2Param (jointChassis_roues[i],dParamSuspensionCFM,0.8);`  
`}`  

---------------------------------------------------------------------------------------------------------------  

## Fixation des roues
Fixer les roues, pour qu'elles restent dans l'axe :   
`for (i=0; i<4; i++) {`  
    `dJointSetHinge2Param (jointChassis_roues[i],dParamLoStop,0);`  
    `dJointSetHinge2Param (jointChassis_roues[i],dParamHiStop,0);`  
  `}`    
    
---------------------------------------------------------------------------------------------------------------
  
## Création du buggy
Finalement la création du buggy :  
`car_space = dSimpleSpaceCreate (space);`  
  `dSpaceSetCleanup (car_space,0);`  
  `dSpaceAdd (car_space,box[0]);`  
  `dSpaceAdd (car_space,sphere[0]);`  
  `dSpaceAdd (car_space,sphere[1]);`  
  `dSpaceAdd (car_space,sphere[2]);`  
  `dSpaceAdd (car_space,sphere[3]);`  
  
À la fin il faut penser à bien appeler  dGeomDestroy (/*dGenomID*/); pour supprimer les sphères box et ground_box   