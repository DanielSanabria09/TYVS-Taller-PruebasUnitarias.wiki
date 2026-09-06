# Taller de Pruebas Unitarias — Registraduría (TDD)

**Autor:** Daniel Sanabria
**Curso:** Testing y Validación de Software
**Universidad:** Universidad de La Sabana

## Resumen del dominio

Este proyecto implementa el caso de uso `registerVoter(Person)` para un
sistema ficticio de registraduría, siguiendo **Arquitectura Limpia** y
**TDD (Red → Green → Refactor)**.

El servicio evalúa 7 reglas de negocio en orden estricto (R1 → R7) y la
primera que falla determina el resultado:

| # | Regla | Resultado |
|---|-------|-----------|
| R1 | La persona no puede ser nula | `INVALID` |
| R2 | El id debe ser positivo (`id > 0`) | `INVALID` |
| R3 | La persona debe estar viva | `DEAD` |
| R4 | Edad biológicamente posible (`0–120`) | `INVALID_AGE` |
| R5 | Mayor de edad (`edad ≥ 18`) | `UNDERAGE` |
| R6 | Solo una inscripción por id | `DUPLICATED` |
| R7 | Si cumple todo lo anterior | `VALID` |

## Alcance del taller

- Pruebas por ejemplo (JUnit 5) con patrón AAA.
- Pruebas basadas en propiedades (jqwik).
- Cobertura de código (JaCoCo).
- Pruebas de mutación (PIT).
- Gestión de defectos (`defectos.md`).

## Navegación

- [TDD (Red → Green → Refactor)](TDD)
- [Patrón AAA](AAA)
- [Clases de Equivalencia y Valores Límite](Clases-de-Equivalencia)
- [BDD (Given–When–Then)](BDD)
- [Resultados](Resultados)