# Installer une bibliothèque python

Ce guide a été conçu pour Visual Studio Code, il devrait fonctionner avec toute version récent de Python.

## Installer python

Suivez ce [guide](https://code.visualstudio.com/docs/python/python-tutorial) pour utiliser VS code et Python. Si vous avez déjà un éditeur python, vous devez pouvoir passer cette étape.

## Installer pandas avec pip

1. Ouvrez un terminal :  
    Depuis Windows :
    1. Clic droit sur le logo Windows puis sur Terminal  
    ![alt text](./img/image.png)  

    ou depuis VS code :
    1. Ouvrez Visual Studio Code.
    1. Dans le barre du haut sélectionnez <kbd>Terminal</kbd> puis <kbd>Nouveau terminal</kbd>
    ![alt text](./img/vscode.png)
    ou :
    1. Appuyez sur <kbd>Crtl</kbd> + <kbd>Maj</kbd> + <kbd>ù</kbd>
1. Puis exécuter la commande suivante :

```cmd
# macOS

python3 -m pip install pandas cryptography

# Windows (peux demander des privilèges administrateurs)

py -m pip install pandas cryptography

```
