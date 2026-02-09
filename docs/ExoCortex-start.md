# ExoCortex: guia de inicio rapido (Android)

Este documento convierte la idea en un plan ejecutable para empezar el MVP
sin perder el enfoque clinico ni el cumplimiento para Play Store.

## 1) Define el MVP (4-6 semanas)
**Objetivo:** probar el valor de la "Protesis Ejecutiva" con un flujo minimo.

### Flujo principal del MVP
1. **Onboarding** (consentimientos y permisos clave).
2. **Dashboard** con Time Timer visual y contador de "Chispas".
3. **Bloqueo suave** de apps greylist con "Salida de Emergencia".
4. **Registro basico** de enfoque (10 min = 1 Chispa).

### Funciones incluidas (MVP)
- Deteccion de actividad usando ActivityRecognitionClient.
- Bloqueo suave por inercia (STILL + app greylist > 5 min).
- Economy de Tokens (Chispas) local con Room.
- Audio de ruido marron (ExoPlayer) con fade-in.

## 2) Arquitectura inicial recomendada

```
app/
  ui/ (Compose)
    dashboard/
    lockoverlay/
    onboarding/
  data/
    local/ (Room)
    preferences/
  domain/
    usecases/
    models/
  sensors/
    activity/
  services/
    foreground/
```

### Modulos clave (Android)
- **Foreground Service**: mantiene el "Cerebro" activo.
- **ActivityRecognitionClient**: estados STILL/WALKING con bajo consumo.
- **UsageStatsManager**: detectar app en primer plano.

## 3) Permisos y compliance (Play Store)
- `ACTIVITY_RECOGNITION` (actividad fisica).
- `PACKAGE_USAGE_STATS` (apps en primer plano).
- `FOREGROUND_SERVICE_DATA_SYNC` (servicio activo).

**Nota de cumplimiento:** evita lenguaje medico en la tienda.
Usa "Bienestar Digital" y "Productividad Asistida".

## 4) Entregables de la primera version
- **Bloqueo suave** con boton de emergencia (cuenta regresiva 5s).
- **Time Timer** (disco rojo decreciente) en dashboard.
- **Chispas** (token economy) local.
- **Motor de audio** con loops de ruido marron.

## 5) Roadmap tecnico resumido
1. **Fase 1**: sensores + bloqueo suave + emergencia.
2. **Fase 2**: audio engine + tokens + Room.
3. **Fase 3**: IA compasiva (OpenAI) + nudges.
4. **Fase 4**: pulido + assets + textos de Play Store.

## 6) Siguiente paso recomendado
Antes de codificar: documenta **pantallas** y **user flows** en
un wireframe simple (Figma o papel). Esto reduce retrabajo.
