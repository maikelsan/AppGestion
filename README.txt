README

Aplicación móvil de gestión de negocio (inventario, ventas, usuarios y consulta de indicadores económicos en tiempo real) desarrollada para la Evaluación Final Transversal de Desarrollo de Aplicaciones Móviles (DSY1105).

-Integrantes del Equipo

[Michael Santibañez] – 
[Ruben espejo] – 

Tablero de Planificación (Trello): [Pega aquí el enlace a tu tablero de Trello]

-Funcionalidades Principales

Autenticación y gestión de cuenta: Inicio de sesión, registro de usuarios, recuperación de contraseña y modificación de perfil.

4 Roles de usuario con privilegios diferenciados (POO: herencia y polimorfismo):

Administrador (Admin): Ver, crear, editar, eliminar y gestionar usuarios.

Gerente (Gerente): Ver, crear, editar y ver reportes.

Vendedor (Vendedor): Ver productos y registrar ventas.

Cliente (Cliente): Ver catálogo.

Gestión de productos (CRUD): Administración de inventario con persistencia local (Room) y conexión preparada para backend propio.

Validaciones desacopladas (MVVM): Lógica de validación separada de la interfaz gráfica mediante AuthViewModel y ProductoViewModel.

Recursos nativos del dispositivo:

Cámara: Toma de foto de perfil con solicitud de permisos en tiempo de ejecución.

Vibración (VibracionHelper): Retroalimentación háptica al guardar cambios o tomar fotografías.

Consumo de API externa: Integración con mindicador.cl para mostrar el valor actualizado del dólar (CLP) en el Dashboard.

Animaciones funcionales: Transiciones suaves entre pantallas con AnimatedContent y mensajes de confirmación con AnimatedVisibility.

-Arquitectura y Tecnologías

Lenguaje: Kotlin + Jetpack Compose (Material 3)

Arquitectura: MVVM (Model - View - ViewModel)

Persistencia Local: Room Database (AppDatabase, ProductoDao, ProductoEntity, ProductoRepository)

Red / APIs: Retrofit + Gson Converter

Pruebas Unitarias: JUnit, MockK, Coroutines Test (src/test/java/com/appgestion/UsuarioYValidacionesTest.kt)

-Endpoints Utilizados

Microservicio propio (Backend)

GET /productos – Obtener listado de productos

POST /productos – Crear nuevo producto

PUT /productos/{id} – Actualizar producto existente

DELETE /productos/{id} – Eliminar producto

(Configurado en app/src/main/java/com/appgestion/data/remote/ApiClient.kt)

API Externa Pública

GET https://mindicador.cl/api/dolar – Obtener el valor diario del dólar en pesos chilenos (CLP)

(Configurado en app/src/main/java/com/appgestion/data/remote/ExternalApiService.kt)

-Instrucciones para Ejecutar el Proyecto

Clonar el repositorio:


Abrir en Android Studio:

Abre la carpeta AppGestion3 en Android Studio.

Espera a que Gradle sincronice todas las dependencias (Sync Project with Gradle Files).

Backend (opcional para pruebas locales):

Inicia tu microservicio en el puerto 8080.

Si usas el Emulador, deja http://10.0.2.2:8080/ en ApiClient.kt.

Si usas un celular físico, reemplaza la IP por la IP local de tu computador (ej. http://192.168.1.X:8080/).

Ejecutar la aplicación:

Selecciona un emulador o dispositivo físico y presiona Run (▶).

Ejecutar las pruebas unitarias:

Abre app/src/test/java/com/appgestion/UsuarioYValidacionesTest.kt y presiona el botón Play (▶) junto a la clase.

-APK Firmado y Keystore (.jks)

APK firmado (Release): app/release/app-release.apk

Archivo Keystore: keystore/appgestion-release.jks

Configuración de firma: Incluida en app/build.gradle.kts dentro del bloque signingConfigs.

-Evidencia de Trabajo Colaborativo

Ambos integrantes del equipo participaron activamente en el desarrollo, planificación y pruebas del proyecto, reflejado en el historial de commits de este repositorio y en el tablero de Trello.