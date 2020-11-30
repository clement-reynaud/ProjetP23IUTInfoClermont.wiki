# Création d'un nouveau projet ODE

## Sous Windows, avec Visual Studio :

**_On part du postulat que le fichier de projet a été créé dans le fichier ode-0.16.2 (Création d'un projet individuel à explorer)_**


### 1ère Partie : Création du projet
1. Ajouter un nouveau projet (nommé par exemple Projet1) à la solution d'ODE (composée de base au minimum des projets "ode" et "drawstuff")
2. Dans le projet créé, faire un clic droit sur "Références" et faire "Ajouter une référence"
   * Cocher les cases à côté de "ode" et "drawstuff"
3. Ajouter un nouveau dossier à notre projet nommé "ode" et dans ce dossier, un autre dossier nommé avec le nom de votre projet (ex: "Projet1" pour nous)
4. Créer ensuite un nouveau fichier [nomduprojet].cpp (chez nous "Projet1.cpp") dans ce fichier

### 2ème Partie : Réglages du projet
0. Faire de votre projet le projet actif
1. Aller dans Projet -> Propriétés de [nomduprojet]
2. Changer les différentes catégories avec les valeurs présentées ci-dessous, en prenant garde à remplacer les [nomduprojet] par le nom de votre projet 
```
Général:  
	Répertoire de sortie : ..\..\lib\DebugDoubleDLL\
	Répertoire intermédiaire : obj\DebugDoubleDLL\[nomduprojet]\
C/C++:  
	Général:  
		Autre répertoire include : ..\..\include;..\..\ode\src;%(AdditionalIncludeDirectories)  
	Préprocesseur:  
		Définitions de processeur : _MT;_DEBUG;dIDEDOUBLE;CCD_IDEDOUBLE;WIN32;_CRT_SECURE_NO_DEPRECATE;_SCL_SECURE_NO_WARNINGS;_USE_MATH_DEFINES;%(PreprocessorDefinitions)  	
	Fichier de sortie:  
		Nom de fichier de base de données du programme : $(OutDir)[nomduprojet].pdb  
Editeur de liens:  
	Général:  
		Fichier de sortie: $(OutDir)[nomduprojet].exe  
	entrée:  
		Dépendances supplémentaires : ..\..\lib\DebugDoubleDLL\ode_doubled.lib;..\..\lib\DebugDoubleDLL\drawstuffd.lib;user32.lib;winmm.lib;gdi32.lib;opengl32.lib;glu32.lib;%(AdditionalDependencies)
```
2. (bis) Dans le cas où le code copié demande "texturepath.h", copier le fichier texturepath dans ode-0.16.2/ode/demo  
3. Redémarrer Visual Studio  
4. L'installation est terminée
  
### Erreurs connues:
* LNK1104: impossible d'ouvrir le fichier 'obj\DebugDoubleDLL\[nomduprojet]\ [nomduprojet].obj  
=> Attention à ne pas mettre d'espaces dans Général -> Répertoire de sortie et Répertoire intermédiaire
	


