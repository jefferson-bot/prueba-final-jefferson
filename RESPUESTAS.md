# Respuestas 

-a. ¿Qué diferencia hay entre fork, clone y rama?
Rta: fork-trabaja en un repositorio ajeno al nuestro como si fuera una visita.
clone- clona toda el repositorio crea una copia de ese repositorio.
rama-trabaja en un repositorio pero en una copia donde edita y puede hacer cambios y actualizaciones y luego se sube esa copia a main 

-b. ¿Cuándo se usa git revert y cuándo git reset --soft ?
git revert: para deshacer cambios como un commit que ya se subio 
git reset: para deshacer uno o varios commits sin perder cambios ni archivos


-c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? sigue la version 1.3.0 ya que solo se actualizo una funcionalidad  ¿Y
si se corrige un error? si se corrigue un error seria la 1.2.1 ya que solo seria un error 


-d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?
para revisarlo previamente antes de hacer el merge donde podemos mirar los cambios y actualizaciones que se estan realizando y si estamos trabajando en grupo lo ideal seria que otra persona o lider revisara el pr antes de subirlo 


-e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?
los archivos donde estan datos personales, contraseñas o datos privados y se evita creando un .gitignore con la línea *.env y luego crear el archivo donde estan esos datos impotantes como ej Crea el archivo datos.env con el texto CLAVE=123456 el .env sirve para hacer referencia al .gitignore con la línea *.env.