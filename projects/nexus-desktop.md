# NEXUS Desktop

**Tipo:** entorno de escritorio  
**Plataforma inicial de interés:** Linux  
**Estado:** planificación

## Objetivo

Desarrollar un entorno de escritorio propio de NEXUS, con una experiencia moderna, configurable y coherente. Debe ser un proyecto independiente de herramientas de monitorización o widgets existentes.

## Dirección inicial

Qt/QML es una línea tecnológica de interés para explorar la interfaz y sus componentes. La elección final dependerá de un prototipo y de una evaluación de mantenimiento, rendimiento, accesibilidad e integración con Linux.

## Primer hito propuesto

Construir un prototipo mínimo que permita evaluar:

- Panel y elementos básicos del escritorio.
- Lanzamiento y gestión visual de aplicaciones.
- Configuración del usuario.
- Integración con los servicios del entorno Linux.

## Referencia para estudiar: Freefall

[Freefall](https://github.com/walidboulanouar/freefall), desarrollado por Walid Boulanouar, se incorpora como referencia externa para estudiar interfaces de agentes capaces de interactuar con el escritorio mediante voz, contexto visual y acciones sobre aplicaciones.

### Aspectos de interés para NEXUS

- Separación entre la interfaz de interacción, el agente/orquestador y el proveedor del modelo.
- Posibilidad de conectar distintos proveedores de modelos, incluidos modelos ejecutados localmente.
- Flujo de percepción y acción sobre el escritorio.
- Ejecución progresiva de acciones y reducción de latencia percibida.
- Controles de seguridad, permisos, confirmación de acciones sensibles y mecanismo de interrupción.

### Cómo utilizar esta referencia

Freefall se estudiará como inspiración técnica y objeto de evaluación, no como una dependencia adoptada ni como una base que NEXUS deba copiar. Antes de tomar decisiones se revisarán el código, la licencia, las dependencias, la arquitectura real, la seguridad y la portabilidad.

La implementación de Freefall está orientada a macOS; por tanto, no se presupone que pueda ejecutarse directamente en Linux. El objetivo de NEXUS sería definir una arquitectura propia, compatible con Linux y desacoplada de cualquier proveedor concreto de modelos.

**Estado de la referencia:** pendiente de análisis técnico.  
**Decisión de arquitectura:** ninguna tomada.

## Distribución

Si alcanza estabilidad y calidad suficientes, se estudiará publicar una beta para la comunidad Linux. AUR es una posibilidad, no un compromiso de distribución ya decidido.

## Fuera de alcance por ahora

No se presupone que el primer prototipo sustituya un escritorio completo ni que incluya desde el principio todas las funciones de un entorno maduro.
