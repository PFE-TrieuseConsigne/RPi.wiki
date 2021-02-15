# Premièrement pour configurer le SSH dans le Pi


> Aller dans les Paramètres
> > Sélectionner Interface
> > > Cocher SSH (et caméra en même temps)


# Si vous modifiez l'image du Pi et que vous rencontrez l'erreur suivante
![error](https://user-images.githubusercontent.com/77397124/106800231-30e86f00-662e-11eb-8cbf-403e2abb6120.PNG)

Vous devez vous rendre dans le fichier concerné et l'ouvrir avec par exemple NotePad et surprimer la ligne problématique, en l'occurence la ligne avec l'adresse IP du Pi comme ceci : 
![ligneSupprimer](https://user-images.githubusercontent.com/77397124/106800639-b66c1f00-662e-11eb-9837-464b4bceadb8.PNG)


# Prérequis
Dans le boitier de commande d'Anaconda

## Upgrade pip
`pip --upgrade pip`
## paramiko
`pip install paramiko`
## scp
`pip install scp`
