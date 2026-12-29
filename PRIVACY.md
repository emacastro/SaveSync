# Política de Privacidad — SaveSync

**Última actualización:** 29 de diciembre de 2026

SaveSync es una aplicación de escritorio que permite sincronizar partidas guardadas (*saves*) de emuladores directamente con la cuenta personal de **Google Drive** del usuario.

## 1. Datos a los que accedemos

Cuando conectas tu cuenta de Google, SaveSync solicita únicamente el permiso mínimo necesario:

- **`https://www.googleapis.com/auth/drive.file`**: permite crear, leer, actualizar y mover a la papelera **únicamente** las carpetas y archivos creados por SaveSync dentro de tu Google Drive (por defecto, la carpeta `SaveSync`). SaveSync **no puede ver ni modificar** el resto de los archivos de tu Google Drive.
- **Información básica de perfil** (`nombre`, `correo electrónico` y `foto` mediante `drive.about`): se utiliza únicamente para mostrar dentro de la aplicación qué cuenta está conectada.

## 2. Cómo se almacenan y transmiten tus datos

- **Sin servidores intermedios**: toda la comunicación ocurre directamente entre tu computadora y la API oficial de Google Drive. SaveSync no utiliza servidores propios, bases de datos externas ni servicios de analítica o telemetría.
- **Almacenamiento local seguro**: los tokens de acceso y credenciales OAuth se guardan únicamente en tu equipo, cifrados mediante el almacén seguro del sistema operativo (`safeStorage` / DPAPI en Windows).
- **Copias de seguridad locales**: los backups automáticos generados antes de sobrescribir un archivo se almacenan únicamente en la carpeta local de datos de la aplicación en tu equipo.

## 3. Compartición con terceros

SaveSync **no vende, no comparte ni transfiere** tus datos ni tus archivos a terceros.

## 4. Uso limitado de los datos de Google API

El uso y la transferencia de la información recibida de las API de Google por parte de SaveSync cumple con la [Política de datos de usuario de los servicios de API de Google](https://developers.google.com/terms/api-services-user-data-policy), incluidos los requisitos de **Uso limitado**.

## 5. Eliminación y revocación de acceso

Puedes revocar el acceso de SaveSync en cualquier momento:

- Pulsando **Desconectar** dentro de **SaveSync → Configuración**, lo que revoca el token y lo elimina del equipo.
- O desde la configuración de tu cuenta de Google en [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

Para eliminar tus archivos sincronizados, simplemente borra la carpeta `SaveSync` en tu Google Drive.

## 6. Contacto

Si tienes preguntas sobre esta política de privacidad, puedes contactar al desarrollador en:

- **Correo electrónico:** `castrofemanuel@gmail.com`

---

## Privacy Policy (English Summary)

SaveSync is a desktop application that syncs emulator save files directly between your computer and your own **Google Drive**. It uses only the minimal `drive.file` scope to access files created by SaveSync itself. No developer servers, analytics, or third-party data sharing are used. OAuth tokens are stored locally and encrypted with your operating system's credential store. You may revoke access at any time from within the app or at https://myaccount.google.com/permissions.

SaveSync's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.
