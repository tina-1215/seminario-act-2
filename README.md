
# Garbage Tracker (Buenaventura)
PARTICIPANTES:
Cristina Escobar Sandoval
Angela Maria Duran
Jannier Castillo

Aplicación móvil en **React Native (Expo)** que simula en tiempo real el recorrido de los carros de basura por barrios de Buenaventura, con roles:
- Invitado: ve todos los vehículos.
- Usuario registrado: selecciona un barrio y ve su vehículo asignado.
- Superusuario: registra vehículos/conductores y asigna barrios y horarios.

## Clonar el proyecto

1. Abre una terminal y ejecuta:
   ```bash
   git clone https://github.com/tina-1215/seminario-act-2.git
2. Ingresa a la carpeta del proyecto:
   ```bash
      cd seminario-act-2
## Ejecutar

1. Instala Node.js LTS.
2. Instala Expo CLI (opcional): `npm i -g expo`
3. Entra a la carpeta del proyecto y ejecuta:
   ```bash
   npm install
   npm run start
   
4. Abre la app **Expo Go** en tu celular y escanea el QR, o ejecuta en emulador Android/iOS.

## Superusuario demo
- **Correo:** `admin@demo.com`
- **Contraseña:** `123456`

## Notas
- No requiere backend ni Firebase para la demo; los datos se guardan en el dispositivo con AsyncStorage.
- La simulación corre cada 2 segundos y recorre puntos alrededor del centro del barrio.
- Los centros de barrios son aproximados y **solo con fines demostrativos**.
