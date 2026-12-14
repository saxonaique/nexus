# Arquitectura general

## Modelo de repositorios

NEXUS utilizará una organización de repositorios por responsabilidades:

1. **Repositorio central — nexus:** visión, documentación transversal, hoja de ruta y catálogo de proyectos.
2. **Repositorios de producto:** implementación, pruebas, incidencias, versiones y documentación técnica de cada producto.
3. **Repositorios auxiliares:** solo cuando exista una necesidad clara de separar herramientas, bibliotecas o infraestructura.

## Principios técnicos

- Modularidad y límites claros entre componentes.
- Preferencia por estándares y formatos interoperables.
- Dependencias justificadas y mantenidas.
- Construcciones reproducibles cuando sea viable.
- Pruebas automatizadas para las partes críticas.
- Documentación de instalación, configuración, actualización y desinstalación.
- Seguridad y privacidad desde el diseño.

## Integración entre productos

La pertenencia a NEXUS no implica que todos los productos compartan código ni que dependan unos de otros. Las interfaces comunes se definirán cuando haya casos de uso reales.

## IA y automatización

Cualquier agente o función automatizada deberá tener un alcance definido, permisos mínimos, confirmación para acciones sensibles y mecanismos claros para detener o revertir operaciones cuando sea posible.

## Decisiones pendientes

No se han fijado todavía lenguajes, frameworks, distribución base, sistema de paquetes, licencias ni infraestructura de publicación. Se elegirán por producto y se registrarán cuando exista evidencia suficiente.
