Especificaciones para el proyecto Liga321

Epicas

Alexa

Heroku

Web Aplicaction(Local)

Alexa
	Crear aplicacion.

	Conectividad con la Api de Heroku.

	App para equipo: victoria,derrota, empate y posicion de liga.

	App para jugador: Goles / paradas, faltas y estado de lesion.

	App para retransmitir eventos del partido(ver si es posible con alexa)

Heroku

	Crear entorno de pruebas Okey

	Simulacion de subida a pro(entorno de pruebas) Okey

	Creacion de la base de datos(MySQL) Okey "Al final he usado postgre"

	Preparacion del entorno real de producción.

	Verificacion de rutas en entorno de produccion Okey "En principio todo correcto"

	Dejar el servidor en marcha

	Cambiar nombre dominio Heroku(Baja prioridad)

Web Aplication

	-Alta Prioridad
		1- Base de datos
		2- Login/Registro
		3- Gestion de los permisos
		10- Pagina de Administrador

	-Prioridad media
		4- Ficha del equipo (Publica)
		5- Ficha de  Mi equipo (Integrantes del equipo)
		6- Ficha del jugador
		7- Introducir datos de partido(Solo el arbitro)
			7.a- Ficha del partido
		8- Calendario de Partidos

	-Baja Prioridad
		9- Home
			9.1- Ranking Liga
			9.2- Ranking Estadiscticas de jugadores
		10- Envio de noticias a los usuarios afiliados a un equipo
			Enviar un corre con el resultado del partido

1- Base de datos

	Estructura de datos

	Seeder
		- Jugadores

		- Equipos

		(Arbitros se introducen a mano por el registro de la aplicacion)

		- Usuario Administrador

2- Login/Registro

	Validacion de datos


3- Gestion de los permisos

Acciones de los usuarios (especificas)

	Aficionado
		-Visualizar pantalla mi Equpo(no toda la informacion)

	Arbitro
		-Introducir datos del partido

	Entrenador
		-Visualizar pantalla de Mi Equipo
		-Editar Plantilla

	Administrador
		-Gestionar roles de usuario

4- Ficha del Equipo (Publica)

	Listado de Jugadores ***

	Partido anterior y siguiente

	Logo y Equipacion

5- Ficha de Mi Equipo
	Componente Generacion de plantillas

	Listado de Jugadores ***

	Logo y Equipacion

6- Ficha del Jugador
	
7- Introducir datos del partido(arbitro)

	Funcion para añadir eventos

	Validacion de datos

	7.a- Visualizacion de datos del partido
		Componente

8- Calendario de Partidos

	Modificar calendario para visualizar dias de partido

	Al seleccionar el dia de un partido entrar al detalle del mismo

9- Pagina de Inicio

	Ranking de Liga

	Ranking de Jugadores por Estadisticas

10- Pagina de Administador

	Asignar roles de usuario