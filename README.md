# SGPIA — Marco de gobernanza psicosocial de IA para administración local

**Un marco abierto para que cualquier ayuntamiento pequeño o mediano cumpla con el Reglamento (UE) 2024/1689 (AI Act) desde el día uno — y lo haga mirando a las personas.**

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Idiomas](https://img.shields.io/badge/idiomas-ca%20%7C%20es-blue.svg)](#idiomas)
[![Versión](https://img.shields.io/badge/versi%C3%B3n-1.0-green.svg)](CHANGELOG.md)

---

## Para quién es

Para administraciones públicas locales pequeñas y medianas (ayuntamientos <20.000 habitantes, consorcios, mancomunidades, fundaciones públicas participadas) que necesitan cumplir con la gobernanza de inteligencia artificial que exige el Reglamento Europeo, sin tener un equipo técnico dedicado y sin presupuesto para una gran consultora.

## Qué contiene

Cuatro documentos integrables entre sí, disponibles en castellano y catalán. Se pueden adoptar en bloque o por separado:

| # | Documento | Objetivo | Idiomas |
|---|-----------|----------|---------|
| 1 | **Política de uso responsable de IA** | Marco normativo interno. Modelo adoptable por decreto de alcaldía. | ES / CA |
| 2 | **Protocolo de evaluación psicosocial de impacto algorítmico (SGPIA-02)** | Procedimiento para evaluar el impacto de cualquier sistema de IA sobre trabajadores y ciudadanía. | ES / CA |
| 3 | **Reglamento del Comité Ético Municipal de IA** | Modelo de reglamento para constituir un órgano de supervisión interno. | ES / CA |
| 4 | **Guía de uso de IA para empleados públicos** | Guía práctica dirigida a la plantilla, con los tres grupos (verde/ámbar/rojo). | ES / CA |

## Qué lo hace distinto

La mayoría de marcos de gobernanza de IA están pensados para grandes organizaciones y escritos desde la óptica jurídica. SGPIA tiene dos diferencias:

- Está **dimensionado para administraciones pequeñas**: se puede implantar sin perfil técnico dedicado, con recursos acotados y tiempos realistas.
- El ángulo central es **psicosocial**, no jurídico puro. Valora qué pasa con las personas que trabajan en la administración y con las personas atendidas por ella. Se ancla en normas técnicas (UNE-ISO 45003:2021, UNE-ISO 42001:2023, UNE-ISO 23894:2023) y en instrumentos reconocidos (PSQ-CAT y su equivalente ISTAS-21 — adaptaciones catalana y castellana del CoPsoQ).

## Cómo usarlo

### Opción A — Adopción autónoma (gratis)

1. Descarga los cuatro documentos de la carpeta correspondiente a tu idioma.
2. Adáptalos sustituyendo los campos variables marcados entre corchetes [NOMBRE_ENTIDAD], [FECHA], etc.
3. Somételos al informe jurídico de tu Secretaría y a la revisión del DPD.
4. Aprueba el paquete por decreto de alcaldía o acuerdo plenario.
5. Publícalo en tu portal de transparencia.
6. Constituye el Comité Ético Municipal.

### Opción B — Implantación guiada (servicio de pago)

Si prefieres un acompañamiento llave en mano — adaptación completa, aplicación del instrumento EPSIAT, 4 sesiones online, decreto listo para firma, certificado de adhesión y grupo privado — hay un servicio de pago asociado. Encaja en contrato menor (desde 900€ el diagnóstico inicial, 5.900€ la implantación guiada). Más información en https://sgpia.cat.

## Estructura del repositorio

```
.
├── README.md                                   ← este archivo
├── LICENSE                                     ← CC BY-SA 4.0
├── CHANGELOG.md                                ← versiones y cambios
├── CITATION.cff                                ← cómo citar el marco
├── CONTRIBUTING.md                             ← cómo contribuir
├── docs/
│   └── mapa-normativo.md                       ← relación con AI Act, RGPD, ISO
├── castellano/
│   ├── 01-politica-uso-responsable-ia.md
│   ├── 02-protocolo-evaluacion-psicosocial-ia.md
│   ├── 03-reglamento-comite-etic-ia.md
│   └── 04-guia-uso-ia-empleados.md
└── catalan/
    ├── 01-politica-us-responsable-ia.md
    ├── 02-protocol-avaluacio-psicosocial-ia.md
    ├── 03-reglament-comite-etic-ia.md
    └── 04-guia-us-ia-empleats.md
```

## Preguntas frecuentes

**¿Es necesario firmar un convenio con SGPIA para usar estos documentos?**
No. La licencia CC BY-SA 4.0 permite el uso, la adaptación y la redistribución con la única condición de reconocer la autoría original y mantener la misma licencia en las obras derivadas.

**¿Puede usarlos una administración autonómica o estatal?**
Técnicamente sí, pero los documentos están dimensionados para administraciones locales pequeñas. Para administraciones mayores conviene adaptar la escala y, en algunos casos, reforzar el detalle técnico.

**¿Puede usarlos una empresa privada?**
No es su destino principal. Para empresas medianas con despliegue de IA en RRHH y operaciones existe un producto distinto (consultar).

**¿Qué pasa si la normativa cambia?**
El marco se actualiza con cadencia al menos anual. Las nuevas versiones se publican en este mismo repositorio con etiqueta (`v1.1`, `v2.0`). El CHANGELOG detalla los cambios.

**¿Cómo propongo una mejora?**
Vía *issue* o *pull request* en este repositorio. Las contribuciones se revisan en las ventanas de actualización del marco. Más detalle en `CONTRIBUTING.md`.

## Entidades adoptantes

Lista pública en https://sgpia.cat/adoptantes (solo las entidades que han autorizado su inclusión).

## Mantenimiento

SGPIA es un proyecto mantenido por Nicolás Albín, psicólogo laboral y técnico superior de prevención de riesgos laborales. Contacto profesional en https://sgpia.cat/#agenda.

## Licencia

Este marco y toda la documentación contenida en este repositorio se distribuyen bajo licencia **Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)**. Ver archivo [LICENSE](LICENSE).

Puedes copiar, adaptar y redistribuir el material, incluso comercialmente, bajo dos condiciones:
- Debes reconocer la autoría original con la fórmula: *"Basado en el marco SGPIA — sgpia.cat"*.
- Debes publicar las obras derivadas bajo la misma licencia CC BY-SA 4.0.

## Cómo citar

Consulta `CITATION.cff` para el formato exacto. Cita sugerida:

> Albín, N. (2026). *SGPIA — Sistema de Gobernanza Psicosocial de Inteligencia Artificial para Administración Local*, versión 1.0. Licencia CC BY-SA 4.0. Disponible en: https://sgpia.cat
