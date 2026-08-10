# Decisiones técnicas del proyecto

Registro de decisiones de arquitectura e ingeniería tomadas durante el desarrollo,
con su justificación. Corresponde a la Tabla 21 del Marco Práctico del documento.

## 1. Desarrollo y pruebas contra el Firebase Emulator Suite

**Decisión:** desarrollar y probar Cloud Functions localmente en vez de en producción.

**Justificación:** la activación del plan Blaze fue bloqueada por el rechazo de
tarjetas de crédito virtuales (política de Google Cloud Billing que excluye VCC en
cualquier país). El Firebase Emulator Suite permite desarrollar y probar la lógica
de backend sin este requisito.

## 2. QrFunctionsService (HTTP directo en vez del paquete cloud_functions)

**Decisión:** reemplazar las llamadas del paquete oficial `cloud_functions` por
peticiones HTTP directas.

**Justificación:** bug reproducible (`unavailable`) del paquete al conectar con el
emulador desde un dispositivo Android físico. Documentado en
github.com/firebase/flutterfire/issues/11576, sin resolución oficial. Confirmado
mediante prueba de control con HTTP crudo que la causa era el paquete, no la red.

## 3. Índices compuestos de Firestore incrementales

**Decisión:** crear los índices compuestos a medida que cada consulta los requería,
en vez de anticiparlos en la fase de diseño.

**Justificación:** Firestore no permite definir índices de forma completamente
estática antes de conocer el patrón real de consultas de la aplicación.

## 4. Rediseño del modelo de QR: de uso único a modo entrada/salida

**Decisión:** un mismo QR de entrada puede ser escaneado por múltiples voluntarios
durante su ventana de vigencia (5 min), en vez de invalidarse tras el primer uso.

**Justificación:** en la operación real de un cuartel, varios voluntarios llegan
simultáneamente a un mismo turno. El control de uso indebido se mueve del código
QR en sí a la combinación token + identidad del voluntario, verificada en la
colección `asistencias`.

## 5. Modo de desarrollo para verificación BLE

**Decisión:** interruptor visible en la UI que permite omitir la verificación de
beacon Bluetooth durante pruebas, mientras no se cuenta con el hardware físico.

**Justificación:** permite probar el flujo completo de escaneo sin bloquear el
desarrollo por falta de hardware, sin fingir una detección real ante el usuario.
