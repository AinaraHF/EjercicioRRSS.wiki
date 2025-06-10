# Página de Login, index.jsp

En esta página debe ingresar su usuario y contraseña, este será validado y en caso de ser correcto, le dará acceso al menú de gestión y los listados de las canciones, películas y series de todos los usuarios.

![login](https://github.com/user-attachments/assets/b7eb019b-bf7c-499a-a063-80bc9962bae5)

En index.jsp, he creado un formulario al que he vinculado el Servlet de ValidarUsuario donde se recogen los datos ingresados, se consulta la base de datos y en caso de coincidir se permite el acceso. Si el usuario o la contraseña son insertados incorrectamente 3 veces, estos pasarán a estar bloqueados y no se les permitirá el acceso aun ingresando los datos correctamente, habría que desbloquearlo.

El código tanto de index.jsp como del Servlet es el siguiente:

![loginform](https://github.com/user-attachments/assets/16a894a5-04bd-48c6-9084-0d0e1961e152)

![validarusuario](https://github.com/user-attachments/assets/49442391-c458-434e-8ffa-3f10c73cdecb)

Igualmente, en un futuro me gustaría añadir otro Servlet para registrarse como nuevo usuario y un mensaje de error personalizado.
