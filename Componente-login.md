![](https://github.com/neobart10/planner_route_front/blob/master/IMAGENES/login.jpeg)



En este componente encontraremos el fogueo donde cada usuario tendrá que iniciar sesión para poder guardar sus rutas, y asi mismo conocerlas, como se observa en la imagen el usuario deberá ingresar con un username asi mismo como con una contraseña, también se puede observar que hay dos botones, el primero es "REGISTER" en donde el usuario podrá registrarse en dado caso de que no tenga una cuenta, y ademas el segundo botón es "START" donde el usuario hasta nos llenar los campos correspondientes, este no se habilitara, al ingresar se hará una validación en donde se mostrara un mensaje (TOAST) que indicara si el usuario se loqueo correctamente o si hay un inconveniente con los campos llenados por el usuario.

![](https://github.com/neobart10/planner_route_front/blob/master/IMAGENES/Captura%20de%20pantalla%202020-04-17%20a%20la(s)%206.06.47%20p.%20m..png)

Como se observa en la imagen anterior, si el usuario no llena los campos correspondientes, primero no se habilitara el botón "START", y segundo, como se observa, se mostrara en el campo correspondiente, el mensaje que indique que dicho campo debe ser ocupado.

![](https://github.com/neobart10/planner_route_front/blob/master/IMAGENES/Captura%20de%20pantalla%202020-04-17%20a%20la(s)%206.07.19%20p.%20m..png)

Como se puede evidenciar, una vez el usuario llene los campos correspondientes, el botón "START" estaba habilitado para que pueda iniciar sesión.

![](https://github.com/neobart10/planner_route_front/blob/master/IMAGENES/usuario%20invalido.png)

En la imagen anterior se observa como al ingresar datos que no estén registrados en la base de datos utilizados en este proyecto, aparece un mensaje (toast) el cual nos indicara que los campos de usuario y contraseña son inválidos. 


![](https://github.com/neobart10/planner_route_front/blob/master/IMAGENES/Usuario%20valido.png)

Al ingresar los datos correctos y presionar en el botón "START" nos aparecerá un mensaje, el cual indica que el usuario se ha logueado de manera correcta, mientras la aplicación lleva al usuario logueado al componente de rutas.
