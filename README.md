# Monitor de Cartera y Riesgo de Crédito

Proyecto de BI que simula el trabajo de un analista junior en el área de
Riesgo y Cobranza de una entidad de microcrédito en Colombia. Compara la
cartera de la entidad contra el comportamiento del sistema financiero y
prioriza la gestión de cobranza.

> **Nota:** los datos del mercado son públicos y reales (Superfinanciera,
> Banco de la República, DANE). La cartera de la entidad es **sintética**,
> generada con Python, porque las entidades no publican créditos individuales.

## Problema de negocio
La gerencia detecta tarde el deterioro de la cartera, no sabe cómo se
compara con el mercado y cobranza no prioriza por probabilidad de recuperación.

## Preguntas que responde
1. ¿Cómo evoluciona la mora de la entidad frente al sistema, por modalidad?
2. ¿Qué segmentos concentran la mayor mora?
3. ¿A quién contactar primero para maximizar la recuperación?
4. ¿Cuánto saldo migra entre rangos de mora cada mes (roll rate)?

## Stack
PostgreSQL · Python (pandas, numpy, SQLAlchemy) · Power BI · Git

## Arquitectura
(diagrama pendiente)

## Estado del proyecto
- [x] Fase 0: Preparación
- [ ] Fase 1: Exploración de fuentes
- [ ] Fase 2: Modelo de datos
- [ ] Fase 3: Ingesta y datos sintéticos
- [ ] Fase 4: Transformación en SQL
- [ ] Fase 5: Dashboard en Power BI
- [ ] Fase 6: Hallazgos y cierre

## Autor
Nestor Fabian Ortega C. · Administrador de empresas y Tecnólogo en Análisis y Desarrollo de Software