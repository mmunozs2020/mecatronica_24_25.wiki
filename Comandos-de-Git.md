# Comandos Útiles de Git para VS Code y Terminal

A modo de introducción para la asignatura, se nos proporcionaron unos conceptos básicos extra para el uso de github en terminal y VS Code y, dado que es algo que utilizo a menudo, he decidido hacer un listado de aquellos que creo que pueden ser más útiles. Abajo quedan organizados los comandos que uso más frecuentemente, en tres secciones, **básicos**, **intermedios**, y **avanzados**, con una breve explicación de lo que hace cada uno:

## Comandos Básicos

1. **`git init`**
   - Inicializa un nuevo repositorio de Git en el directorio actual. Admite opciones de configuración adicionales.

2. **`git clone <URL>`**
   - Clona un repositorio remoto en tu máquina local.

3. **`git status`**
   - Muestra el estado del repositorio: cambios, ramas activas, y archivos no rastreados.

4. **`git add <fichero/ruta>`**
   - Añade un archivo o directorio al área de preparación o 'stage', y será incluido en el siguiente commit realizado.

5. **`git add .`**
   - Añade todos los cambios del directorio actual al 'stage'.

6. **`git commit -m "<mensaje>"`**
   - Crea un commit con un mensaje descriptivo, incluyendo en este todo cambio válido añadido al área de preparación.

7. **`git log`**
   - Muestra el historial de commits en el repositorio.

8. **`git branch`**
   - Lista todas las ramas del repositorio.

9. **`git checkout <rama>`**
   - Cambia a otra rama existente. Utilizado con el flag -b, crea la rama con dicho nombre y cambia a ella en caso de no existir.

10. **`git push origin <rama>`**
    - Sube los cambios de la rama indicada al repositorio remoto. Utilizar 'git push' sin opciones, sube los cambios de la rama actual.

---

## Comandos Intermedios

11. **`git pull origin <rama>`**
    - Descarga los cambios más recientes de la rama especificada desde el remoto y los combina.

12. **`git diff`**
    - Muestra las diferencias entre el área de trabajo y el último commit realizado.

13. **`git stash`**
    - Guarda temporalmente los cambios no confirmados y limpia el área de trabajo, restableciendo la configuración del último commit hecho.

14. **`git reset <archivo/ruta>`**
    - Elimina un archivo del 'stage' sin afectar a los cambios locales.

15. **`git merge <rama>`**
    - Combina la rama especificada con la rama actual.

---

## Comandos Avanzados

16. **`git rebase <rama>`**
    - Reaplica commits de una rama encima de otra para mantener un historial más limpio.

17. **`git cherry-pick <hash>`**
    - Aplica un commit específico (identificado por su hash) de otra rama en la rama actual.

18. **`git log --oneline --graph --all`**
    - Muestra el historial de commits de manera gráfica y resumida, con la evolución de cada rama y del main.

19. **`git stash pop`**
    - Recupera los cambios guardados con `git stash` y los aplica al área de trabajo.

20. **`git remote add origin <URL>`**
    - Vincula el repositorio local con un repositorio remoto.

---

## Notas sobre el Uso con Visual Studio Code

- Puedes ejecutar cualquiera de estos comandos en la terminal integrada de VS Code (`Ctrl + ~` en Linux).
- VS Code también ofrece atajos visuales para algunas operaciones de Git:
  - **Source Control Panel:** accesible desde el icono de rama en el lado izquierdo.
  - **Sincronización de Cambios:** Desde la barra inferior (flechas de sincronización).
  - **Diferencias entre archivos:** Al hacer clic en un archivo modificado, VS Code muestra un panel comparativo.

## Opinión comparativa

- Tras haber utilizado algunos días las utilidades de Git en Visual Studio, me parece una forma bastante simplificada de poder sincronizar el trabajo con github, y muy útil para personas que aún estén empezando. Sin embargo, personalmente prefiero el control por comandos tradicional por medio de la Terminal.
