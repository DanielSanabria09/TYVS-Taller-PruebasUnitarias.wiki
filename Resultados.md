# Resultados

## Pruebas unitarias y de propiedades

`mvn clean test` — **16 pruebas, 0 fallos, 0 errores**:
- 10 pruebas por ejemplo (`RegistryTest`), una por cada clase de
  equivalencia y valor límite de la matriz.
- 6 propiedades (`RegistryPropertiesTest`), incluyendo 2 de referencia
  del profesor (persona no viva → `DEAD`), 2 estructurales (determinismo
  y totalidad) y 2 propias sobre reglas de negocio (menor de edad →
  `UNDERAGE`, adulto válido → `VALID`).

## Cobertura de código (JaCoCo)

<img width="1482" height="630" alt="Captura 1" src="https://github.com/user-attachments/assets/f9c05629-678f-4411-90a8-27a2473c6f7d" />


- **Cobertura global: 95%** (6 de 148 instrucciones sin cubrir).
- Paquete `domain.service` (donde vive `Registry`, la lógica de negocio):
  **100%** de instrucciones y de branches.
- Paquete `domain.model` (`Person`, `Gender`, `RegisterResult`): **93%**.
  Las instrucciones no cubiertas corresponden a getters que no participan
  en ninguna regla de negocio actual (ver análisis de mutación abajo).

Ampliamente por encima del 80% mínimo exigido por el taller.

## Pruebas de mutación (PIT)

<img width="1127" height="907" alt="Captura 2" src="https://github.com/user-attachments/assets/d3722892-5daf-4ccb-940e-598395e0fe8b" />


- **Mutation score global: 92%** (22 de 24 mutantes eliminados).
- Paquete `domain.service`: **100%** — cada regla de negocio está
  realmente verificada, no solo ejecutada.
- Paquete `domain.model`: **67%** (4 de 6 mutantes eliminados).

Muy por encima del 60% mínimo exigido.

### Análisis del mutante sobreviviente

Los dos mutantes que sobreviven están en `Person.java`:

- `getName()` → mutación "replaced return value with \"\"" → **sin
  cobertura**.
- `getGender()` → mutación "replaced return value with null" → **sin
  cobertura**.

Ambos aparecen como `NO_COVERAGE`, es decir, ni siquiera fueron
ejecutados por ninguna prueba. La razón es que `Registry.registerVoter`
solo consulta `getId()`, `getAge()` e `isAlive()` — el nombre y el género
de la persona **no participan en ninguna regla de negocio actual**, así
que ninguna prueba tiene motivo para verificarlos.

Esto no es un defecto de las pruebas: reflejan fielmente que esos
atributos no influyen en el comportamiento del dominio hoy. Si en una
futura iteración `Registry` validara, por ejemplo, que el nombre no esté
vacío, el mutante de `getName()` dejaría de sobrevivir en cuanto se
agregara la prueba correspondiente — tal como advierte el README, el
mutation score mide el avance real del TDD, no cuántas líneas se tocaron.

## Comparación cobertura vs. mutación

| Métrica | Valor |
|---|---|
| Cobertura JaCoCo | 95% |
| Mutation score (PIT) | 92% |

La diferencia entre ambas es pequeña (3 puntos), lo que indica que casi
todo el código cubierto también está siendo **verificado** con
aserciones reales, no solo ejecutado sin comprobar nada (lo que el README
llama *coverage theater*).

## Gestión de defectos

Ver [`defectos.md`](../blob/main/defectos.md) en el repositorio: se
documentó el defecto del orden de evaluación de reglas (`id` se
verificaba después de `alive` en una versión temprana del código),
corregido y verificado con `shouldRejectWhenIdIsZeroOrNegative`.

## Conclusión

El proyecto cumple los tres umbrales técnicos del taller (cobertura ≥
80%, mutación ≥ 60%, al menos 3 propiedades con jqwik) con margen amplio,
y cada regla de negocio (R1–R7) tiene tanto una prueba por ejemplo como,
en el caso de las reglas más generales, una propiedad que la verifica
sobre un rango completo de entradas.