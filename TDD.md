# TDD — Red → Green → Refactor

El desarrollo de `Registry.registerVoter` siguió el ciclo TDD: primero una
prueba que falla (Rojo), luego la implementación mínima que la hace pasar
(Verde), y finalmente una limpieza sin romper pruebas (Refactor).

## Iteración 1 — Camino feliz

- **Rojo:** se escribió `shouldRegisterValidPerson`, esperando `VALID` para
  una persona viva y mayor de edad. Como `registerVoter` lanzaba
  `UnsupportedOperationException`, la prueba falló.
- **Verde:** se implementó `return RegisterResult.VALID;` sin condiciones —
  "trampa" válida en TDD: la implementación solo debe ser tan general como
  las pruebas existentes lo exijan.
- **Refactor:** no había nada que limpiar todavía.

## Iteración 2 — Persona muerta

- **Rojo:** se agregó `shouldRejectDeadPerson`. La prueba ni siquiera
  compiló porque `RegisterResult.DEAD` no existía.
- **Verde:** se agregó la constante `DEAD` al enum y la guarda
  `if (!p.isAlive()) return RegisterResult.DEAD;`.
- **Refactor:** se agregó la validación defensiva de `null` y se extrajo
  `new Registry()` a un `@BeforeEach`, evitando repetirlo en cada prueba.

## Iteración 3 — Id inválido

- **Rojo:** `shouldRejectWhenIdIsZeroOrNegative` esperando `INVALID` para
  `id = 0` e `id = -5`. Falló porque el método no validaba el id.
- **Verde:** se agregó `if (p.getId() <= 0) return RegisterResult.INVALID;`
  **antes** de la validación de `alive`, respetando el orden R1→R7 de la
  especificación (una persona con id inválido y muerta debe dar `INVALID`,
  no `DEAD`).
- **Refactor:** ninguno adicional en este paso.

## Iteración 4 — Edad (bordes de validez y de adultez)

- **Rojo:** se agregaron `shouldRejectInvalidAgeBelowZero`,
  `shouldRejectInvalidAgeOver120`, `shouldRejectUnderageAt17`,
  `shouldAcceptAdultAt18` y `shouldAcceptMaxAge120`. Todas fallaron porque
  el método no evaluaba la edad.
- **Verde:** se agregaron las guardas de `INVALID_AGE` (edad fuera de
  `0–120`) y `UNDERAGE` (edad menor a 18), en ese orden.
- **Refactor:** se extrajeron las constantes `MIN_AGE`, `MAX_AGE` y
  `ADULT_AGE` en vez de dejar los números "mágicos" sueltos en el código.

## Iteración 5 — Duplicados

- **Rojo:** `shouldRejectDuplicatedId` registraba dos veces el mismo id y
  esperaba `VALID` la primera vez y `DUPLICATED` la segunda. Falló porque
  `Registry` no tenía memoria de ids ya registrados.
- **Verde:** se agregó un `Set<Integer> registrados` de instancia, y la
  guarda final: si el id ya estaba en el set, `DUPLICATED`; si no, se
  agrega y se devuelve `VALID`.
- **Refactor:** se confirmó que el `Set` es de **instancia**, no estático —
  de lo contrario, dos pruebas distintas compartirían estado y el
  resultado dependería del orden de ejecución. El `@BeforeEach` ya
  garantiza una instancia limpia por prueba.

## Reflexión

El paso *Refactor* no fue solo estético: la decisión de usar un `Set` de
**instancia** en vez de uno estático es la que garantiza que las pruebas
sean independientes entre sí. Este mismo punto se verificó luego con la
propiedad `elResultadoNoDependeDeLaInstancia` (ver página de Resultados).