Welcome to the Git wiki!

## Configurar Git

## Crear un repositorio
   git init

## Consultar el estado del repositorio
git status

## Añadir ficheros al repositorio
git add nombrefichero
git add *.txt
git add .
git add --all 
git add -A

untracked		  unmodified		   modified		   staged
    |---añadir el fichero --->|---editar el fichero--->|---stage el fichero--->|
    |<--eliminar el fichero-->|
    |                         |<---------------------commit------------------->|
		

Stage (etapa, fase, escenario, estado, nivel, ciclo)
Unstage (desenganchar, retirar)
The staging area (el área de preparación)

Una vez hecho un commit, si hacemos git add Newfile.txt, se añade al stage, si lo hicimos por error, hay dos formas de retirarlos del stage:
* git reset HEAD Newfile.txt 
* git rm Newfile.txt  --cached    (usar --cached para conservar el archivo, o -f para forzar su eliminación)






