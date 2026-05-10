# DentalTotalMTY

## Resumen Ejecutivo

### Descripción
DentalTotalMTY es una aplicación móvil diseñada para revolucionar la gestión de citas y la atención al paciente en el consultorio dental "DentalTotalMTY". Permite a los pacientes agendar, confirmar y cancelar citas de manera autónoma y centralizada, ofreciendo una experiencia moderna y eficiente.

### Problema Identificado
Actualmente, el consultorio sufre de:
- Sobrecarga administrativa al gestionar citas manualmente mediante llamadas y WhatsApp.
- Pérdida de tiempo valioso del personal para confirmar citas o reorganizar espacios.
- Frecuentes olvidos de citas por parte de los pacientes.
- Falta de una presencia digital formal, lo que afecta su imagen profesional y competitividad.

### Solución
Una aplicación móvil integral que ofrece:
- **Gestión Digital de Citas:** Los pacientes pueden visualizar disponibilidad, agendar y cancelar citas de forma autónoma.
- **Recordatorios Automáticos:** Envío de notificaciones para reducir ausentismos y olvidos.
- **Perfil de Usuario:** Administración básica de la información del paciente.
- **Reducción de Carga Administrativa:** El consultorio automatiza procesos rutinarios y mejora la organización de su agenda.

### Arquitectura
El sistema se basa en una arquitectura móvil (Cliente-Servidor) orientada a servicios en la nube:
- **Frontend (Cliente):** Aplicación nativa para Android desarrollada en Kotlin, implementando componentes de Material Design.
- **Backend (BaaS):** Firebase (Google), utilizado para autenticación (Firebase Auth), base de datos NoSQL en tiempo real (Cloud Firestore) y almacenamiento (Firebase Storage).
- **Notificaciones y Procesos:** Firebase Cloud Messaging (FCM) y WorkManager para tareas en segundo plano.

---

## Tabla de Contenidos (ToC)
- [Resumen Ejecutivo](#resumen-ejecutivo)
- [Requerimientos](#requerimientos)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Uso](#uso)
- [Contribución](#contribución)
- [Roadmap](#roadmap)

*(Para más detalles, consulta la [Wiki del repositorio en GitHub](https://github.com/) o nuestra [documentación en ReadTheDocs](#)).*

---

## Requerimientos

### Servidores y Bases de Datos
- **Base de Datos:** Firebase Cloud Firestore (NoSQL).
- **Almacenamiento:** Firebase Cloud Storage.
- **Autenticación:** Firebase Authentication (Email/Password, Google Sign-In).
- **Backend Cloud:** No requiere un servidor dedicado (Serverless), operado totalmente sobre la infraestructura administrada de Firebase.

### Paquetes y Dependencias Adicionales
- **Lenguaje:** Kotlin y Java (Compatibilidad Java 17).
- **Android SDK:** Mínimo SDK 26 (Android 8.0), Target SDK 34 (Android 14).
- **Librerías Destacadas:**
  - `AndroidX` (Core, AppCompat, ConstraintLayout, ViewModel, LiveData).
  - `Navigation Component` (Navegación entre fragmentos).
  - `Material Design Components`.
  - `Glide` (Carga y caché de imágenes).
  - `Lottie` (Animaciones vectoriales).
  - `FlexboxLayout` (Diseño responsivo de slots de horarios).
  - `WorkManager` (Recordatorios locales y tareas asíncronas).

---

## Instalación

### ¿Cómo instalar el ambiente de desarrollo?
1. Descarga e instala [Android Studio](https://developer.android.com/studio) (Versión Iguana o superior recomendada, con soporte para Android Gradle Plugin 8.2.0).
2. Clona el repositorio del proyecto:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   ```
3. Abre Android Studio y selecciona `File > Open`, luego navega hasta la carpeta raíz del proyecto (`DentalTotalMTY_v23`).
4. Espera a que Gradle descargue y sincronice las dependencias del proyecto de forma automática.

### ¿Cómo ejecutar pruebas manualmente?
El proyecto está configurado para utilizar las librerías de Testing estándar de Android (JUnit y Espresso).
1. En Android Studio, abre la pestaña `Project` en el panel lateral.
2. Navega a `app/src/test` (pruebas unitarias) o `app/src/androidTest` (pruebas de interfaz/integración).
3. Haz clic derecho sobre una clase de prueba y selecciona `Run 'NombreDeLaPrueba'`.
4. Alternativamente, usando la terminal integrada:
   ```bash
   # Pruebas unitarias
   ./gradlew test
   # Pruebas instrumentadas (requiere un emulador o dispositivo físico conectado)
   ./gradlew connectedAndroidTest
   ```

### ¿Cómo implementar la solución en producción?
Para desplegar la aplicación móvil Android, se requiere generar un paquete firmado para publicarlo en Google Play Store:
1. En Android Studio, ve a `Build > Generate Signed Bundle / APK`.
2. Selecciona `Android App Bundle` (recomendado para producción).
3. Provee o genera las credenciales de tu archivo Keystore.
4. Selecciona el *build variant* `release`.
5. El archivo `.aab` generado en la carpeta `release/` estará listo para subirse a la Google Play Console.

*(Nota: Debido a que la infraestructura backend reside en Firebase, no se requieren despliegues manuales en plataformas como Heroku. Los servicios escalan automáticamente bajo el ecosistema de Google Cloud).*

---

## Configuración

### Configuración del producto y requerimientos
Para conectar la app móvil con sus servicios en la nube, es vital contar con el archivo de configuración de Firebase:
1. Crea un nuevo proyecto en [Firebase Console](https://console.firebase.google.com/).
2. Registra tu aplicación Android utilizando el nombre de paquete: `com.dental.totalmty`.
3. Descarga el archivo resultante `google-services.json`.
4. Coloca el archivo `google-services.json` directamente dentro del directorio `app/` del proyecto.
5. En la consola de Firebase, activa:
   - **Authentication:** Proveedores de correo/contraseña y Google.
   - **Firestore Database:** Configura las reglas de seguridad iniciales de lectura/escritura.
   - **Storage:** Habilita el bucket de almacenamiento.

---

## Uso

### Sección de referencia para usuario final (Pacientes)
1. **Registro e Inicio de sesión:** Abre la aplicación, crea una cuenta con tu correo electrónico o vincula tu cuenta de Google.
2. **Panel de Inicio:** Observa un saludo personalizado y alertas/recordatorios de tus próximas citas.
3. **Mis Citas:** Administra tus citas agendadas, con un botón para agendar nuevas, lo que despliega un calendario y lista de horarios (slots) disponibles.
4. **Historial:** Revisa tus consultas anteriores y lee los comentarios o indicaciones dejadas por el dentista.
5. **Consultorio:** Accede a un directorio de contacto rápido que incluye la ubicación, horarios de operación, y botones rápidos para hacer una llamada telefónica o enviar un mensaje a recepción.
6. **Mi Perfil:** Modifica tu información personal básica (nombre, teléfono).

### Sección de referencia para usuario administrador (Recepción / Doctora)
*(Nota: Actualmente, estas tareas pueden ejecutarse directamente a través de la interfaz web de Firebase Console, o a través del módulo de doctor de la app, si está disponible)*
1. **Visualización de Agenda:** Posibilidad de verificar qué pacientes están programados cada día en Firestore.
2. **Gestión de Fechas y Horarios:** Administración de los bloques de tiempo (disponibles, bloqueados o cancelados) desde la base de datos para restringir la selección de pacientes.
3. **Expediente Rápido:** Modificación y adición de comentarios al historial de consultas para que el paciente pueda revisarlas.

---

## Contribución

### Guía de contribución para usuarios desarrolladores
Invitamos a desarrolladores a mejorar el sistema. Sigue el flujo estándar de control de versiones:

1. **Clonar el repositorio y hacer un Fork:**
   Bifurca (Fork) el repositorio a tu cuenta personal de GitHub y clónalo en tu computadora.
   ```bash
   git clone https://github.com/tu-usuario/DentalTotalMTY.git
   ```
2. **Crear un nuevo Branch:**
   Desde la rama `main`, crea una rama descriptiva para tu nueva característica o corrección:
   ```bash
   git checkout -b feature/nueva-funcionalidad
   # Ejemplo para correcciones: git checkout -b fix/error-login
   ```
3. **Hacer Commits:**
   Realiza tus cambios, escribe código limpio y haz commits concisos y claros:
   ```bash
   git add .
   git commit -m "feat: Se añade animación Lottie en la pantalla de carga"
   ```
4. **Enviar (Push) el código a tu repositorio:**
   ```bash
   git push origin feature/nueva-funcionalidad
   ```
5. **Crear y enviar el Pull Request (PR):**
   Navega al repositorio original en GitHub y abre un Pull Request. Documenta detalladamente qué soluciona o aporta tu código.
6. **Esperar al Merge:**
   Los administradores del proyecto revisarán el PR. Si todo es correcto y no hay conflictos, aprobarán y realizarán el merge hacia `main`.

---

## Roadmap

El desarrollo de DentalTotalMTY sigue vivo. Estas son las funcionalidades planeadas que se implementarán en un futuro:
- [ ] **Expedientes Clínicos Avanzados:** Módulo médico para almacenar historial odontológico completo, diagnósticos y radiografías.
- [ ] **Facturación Electrónica:** Generación automática de CFDI/facturas desde la aplicación para enviar al correo del paciente.
- [ ] **Integración con Aseguradoras:** Portal de validación para seguros de gastos médicos mayores e instituciones de salud.
- [ ] **Pagos en Línea:** Integración con pasarelas de pago (Stripe/PayPal) para permitir el cobro de consultas o procedimientos desde el smartphone.
