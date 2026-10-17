## Instalación

Descargué Git desde la página oficial y lo instalé dejando las opciones por defecto. La versión que tengo instalada es la `2.53.0.windows.1`, la cual he comprobado ejecutando el comando `git --version` en la terminal de Git Bash.

## Configuración

Para la configuración básica inicial, utilicé los siguientes comandos en Git Bash para que la configuración se aplicara a todos mis proyectos locales:

* `git config --global user.name "Javier Garcia"`: Este comando sirve para establecer mi nombre como usuario que creará los proyectos y firmará los commits.
* `git config --global user.email "javier.garcia.marin@ces-vegamedia.es"`: Sirve para asociar mi correo electrónico a mis aportaciones en el repositorio.
* `git config --global code.editor "code --wait"`: Establece Visual Studio Code como mi editor de texto por defecto para Git, indicándole que espere a que yo cierre el editor antes de devolverme el control en la terminal.

## Uso

A continuación, muestro una tabla con 10 comandos de Git que he aprendido y utilizado:

| Comando | Para qué sirve |
|---|---|
| `git --version` | Muestra la versión exacta de Git instalada en el equipo. |
| `git config --global` | Configura variables globales de Git, como el nombre de usuario, el correo o el editor predeterminado. |
| `git config --global -e` | Abre el archivo de configuración `.gitconfig` directamente en el editor de texto predeterminado. |
| `git config --global -h` | Despliega la ayuda y muestra todas las opciones disponibles para la configuración global de Git. |
| `git init` | Inicializa un nuevo proyecto vacío, creando el área de ensayo (staging area) y el repositorio local (en la carpeta oculta `.git`). |
| `git status -s` | Muestra un listado resumido con el estado de los archivos, indicando cuáles están sin seguimiento (en rojo) o preparados (en verde). |
| `git add` | Traslada uno o varios archivos desde el directorio de trabajo al área de ensayo (staging area) para prepararlos antes de hacer un respaldo. |
| `git commit -m "mensaje"` | Traslada los archivos del área de ensayo al repositorio local, creando una copia de respaldo o instantánea con una descripción clara. |
| `git log --oneline` | Muestra un historial resumido de las instantáneas, enseñando el código de cada commit y su descripción. |
| `git reset --hard` | Restaura el proyecto completo a una instantánea anterior introduciendo su código. |

## Mi flujo de trabajo

Los pasos que sigo desde que realizo un cambio en un archivo hasta que está publicado en GitHub son los siguientes:

1. Realizo las modificaciones necesarias en el código desde mi directorio de trabajo.
2. Ejecuto el comando `git status -s` en Git Bash para comprobar los archivos modificados].
3. Añado los archivos que quiero guardar al área de ensayo (staging area) usando el comando `git add nombre_del_archivo`.
4. Vuelvo a comprobar con `git status -s` que los archivos aparecen en verde, lo que significa que están preparados para el commit.
5. Ejecuto `git commit -m "Descripción clara de mis cambios"` para trasladar los archivos al repositorio local y crear la instantánea.
6. Finalmente, uso `git push` para sincronizar mi repositorio local y subir los cambios a mi repositorio remoto de GitHub.