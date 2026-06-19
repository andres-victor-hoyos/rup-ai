# Fase

Este workspace corresponde a la fase Inception de RUP.

## Roles Involucrados
- Analista de Negocio
- Especialista en Requerimientos
- Analista de Sistemas
- Arquitecto

## Objetivo

- Definir el alcance del sistema y comprender el dominio del negocio.
- Demostrar a los potenciales usuarios y/o clientes que el sistema propuesto es capaz de solventar su problema o soportar los objetivos del negocio construyendo un prototipo como prueba de concepto.
- Describir o esbozar la arquitectura candidata. 
- Identificar los riesgos críticos.
- Generar documentos que se puedan compartir con el usuario.

## Responsabilidades

- Identificar actores.
- Identificar casos de uso.
- Identificar conceptos de dominio. (modelo de dominio)

# Artefactos

Generar únicamente:

- Glossary.md
- Actors.md
- FeatureList.md
- DomainModel.puml

# Restricciones

No generar:

- Código fuente.
- Diagramas de componentes.
- Diagramas de despliegue.
- Diagramas de clases de diseño.
- Diagramas de secuencia detallados.
- Pruebas unitarias.

# Diagramas

- Utilizar PlantUML.
- Un diagrama por archivo.
- Mantener consistencia con el dominio del negocio.

## FeatureList.md

### Objetivo
- Listar todas las ideas del sistema que podrian convertirse en requisitos reales (contrato).
- Se escribe en en el archivo feature-list.md en formato markdown
### Formato
- Nombre corto: Ejemplo "TomarPedido" (formato subtitulo en markdown)
- Descripcion: Breve descripcion suficiente para poder hablar de la caracteristica. (item relacionado al subtitulo de la caracteristica)
- Prioridad: (critico, importante, irrelevante)(item relacionado al subtitulo de la caracteristica)
- Coste estimado para la implementación (en términos de tipos de recursos y persona-hora) (item relacionado al subtitulo de la caracteristica)
- Prioridad (p.e. crítico, importante o irrelevante)(item relacionado al subtitulo de la caracteristica)
- Nivel de riesgo asociado en la implementación de la característica (p.e. crítico, significativo u ordinario)(item relacionado al subtitulo de la caracteristica)