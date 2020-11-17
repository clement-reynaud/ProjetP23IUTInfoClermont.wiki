_Toutes les informations peuvent être trouver de manière plus détaillé dans le fichier INSTALL.TXT dans le fichier d'ode_

# Installation Windows

## I. Installation :

1.  Installer ODE [ici](https://bitbucket.org/odedevs/ode/src/master/)
2. Ouvrir une console de commande dans le fichier **"build"**
3. Rentrer la commande **premake4.exe --with-tests --with-demos vs2008**
4. Ouvrir le fichier **ode.sln** avec Visual Studio
5. Accepter la migration proposé par Visual Studio

## II. Test :

Pour vérifier l'installation : Lancer une démo pour vérifier que tout marche correctement

En cas de problème certaines choses ont marché pour nous :

* Réinstaller Visual Studio
* Manuellement ajouter les .dll manquants


# Installation Linux 

## I. Installation :

1. récupérer le fichier archive *ode-0.16.2.tar.gz* [**ici**](http://ode.org/wiki/index.php?title=Manual#Install_and_Use) (peut être une version supérieur)
2. sortir de l'archive les fichiers dans un dossier de votre choix
3. ouvrir le fichier *ode-0.16.2* créé.
4. ouvrir un terminale dans le fichier.
5. écrire *./configure* dans le terminale
    5-1. si ça ne marche pas vérifier les droits du fichier *configure*.
    5-2. modifier les droits du fichier avec un chmod (*chmod 777 configure*).
    5-3. refaire *./configure* dans le terminale

## II. Test :

1. Dans le terminale faire *cd ode/demo*
2. Dans le terminale faire *./demo_**nom***


