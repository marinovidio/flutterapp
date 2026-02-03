# Flutter App - Pokedex

Una aplicacion Flutter para explorar y descubrir Pokemon usando la PokeAPI.

## Caracteristicas

### Autenticacion con Firebase
- Registro de usuario con correo y contrasena
- Inicio de sesion
- Cierre de sesion
- Validacion de formularios (campos vacios, email valido, contrasena con minimo 6 caracteres)
- Guarda la sesion del usuario en Hive (si ya inicio sesion, no se pedira inicio de sesion)

### Pantalla Principal (Home)
- Mostrar listado de Pokemon provenientes de la PokeAPI
- Guardar los datos consultados localmente con Hive (solo al primer fetch)
- Si la app se abre sin conexion, mostrara los datos almacenados

### Detalles
- Al tocar un Pokemon de la lista, navegar a una pantalla de detalle con informacion completa

### Estado y Navegacion con Provider
- Controladores de logica de negocio
- Navegacion entre pantallas
- Manejo de estado (cargando, datos, errores)

### Persistencia local con Hive
- Almacenar los datos de la API localmente
- Mostrar datos desde Hive si no hay conexion
- Evitar guardar datos duplicados

### Configuracion
- Editar perfil de usuario
- Cambiar contrasena
- Modo oscuro / Modo claro
- Centro de ayuda y soporte

## Tecnologias utilizadas

- Flutter 3.x
- Firebase Auth
- Hive (almacenamiento local)
- Provider (manejo de estado)
- PokeAPI (https://pokeapi.co/)

## Instalacion

1. Clona el repositorio
2. Ejecuta `flutter pub get`
3. Configura Firebase para tu proyecto
4. Crea un archivo `.env` con las variables necesarias
5. Ejecuta `flutter run`

## API

La aplicacion consume datos de la PokeAPI:
- Lista de Pokemon: `https://pokeapi.co/api/v2/pokemon`
- Detalle de Pokemon: `https://pokeapi.co/api/v2/pokemon/{id}`
