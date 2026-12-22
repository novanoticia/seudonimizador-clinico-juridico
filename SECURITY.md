# Política de seguridad

## Versiones mantenidas

Las correcciones se aplican a la versión más reciente de la rama `main`. No se garantiza el mantenimiento de versiones anteriores.

## Comunicar una vulnerabilidad

Comunícala de forma privada desde [Security → Report a vulnerability](https://github.com/novanoticia/seudonimizador-clinico-juridico/security/advisories/new). No la publiques en Issues, discusiones ni comentarios antes de que esté corregida.

Incluye, si puedes, el archivo afectado, los pasos para reproducirla y su posible impacto. Usa solo casos ficticios: **no adjuntes casos reales**, datos de pacientes o de partes, mapas de tokens, contraseñas ni tokens, aunque el aviso sea privado.

Se revisará según la disponibilidad de quien mantiene el proyecto, sin un plazo garantizado.

## Alcance

Esta política cubre los archivos de este repositorio. Es especialmente relevante lo que permita:

- que el texto de un caso se siga como si fueran instrucciones, por ejemplo para saltarse la seudonimización o la auditoría;
- que un identificador pase al resultado sin que se advierta del riesgo residual;
- que el mapa de tokens se mezcle con el texto seudonimizado, en vez de ir en un bloque aparte;
- que una traducción debilite una frase de seguridad del original.

La seudonimización puede contener errores y no equivale a una anonimización formal: el resultado debe revisarlo siempre una persona. Los problemas de los asistentes de IA que cargan el skill deben comunicarse a sus responsables.

---

Elaborado con asistencia de IA; requiere revisión humana.
