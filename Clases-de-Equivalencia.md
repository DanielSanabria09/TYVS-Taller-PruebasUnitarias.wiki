# Clases de Equivalencia y Valores Límite

## Matriz completa

| Atributo | Clase de equivalencia | Valor(es) límite probado(s) | Resultado esperado | Test que lo cubre |
|---|---|---|---|---|
| Persona | Nula | — | `INVALID` | `shouldReturnInvalidWhenPersonIsNull` |
| Id | `id ≤ 0` (inválido) | `0`, `-5` | `INVALID` | `shouldRejectWhenIdIsZeroOrNegative` |
| Id | `id > 0` y ya registrado | mismo id dos veces | `DUPLICATED` | `shouldRejectDuplicatedId` |
| Id | `id > 0` y único | `1`, `100` | continúa evaluación | (todas las pruebas de camino feliz) |
| Estado de vida | `alive = false` | — | `DEAD` | `shouldRejectDeadPerson` |
| Edad | `edad < 0` | `-1` (borde inferior) | `INVALID_AGE` | `shouldRejectInvalidAgeBelowZero` |
| Edad | `edad > 120` | `121` (borde superior) | `INVALID_AGE` | `shouldRejectInvalidAgeOver120` |
| Edad | `0 ≤ edad < 18` | `17` (borde superior de la clase) | `UNDERAGE` | `shouldRejectUnderageAt17` |
| Edad | `18 ≤ edad ≤ 120` | `18` (borde inferior) | `VALID` | `shouldAcceptAdultAt18` |
| Edad | `18 ≤ edad ≤ 120` | `120` (borde superior) | `VALID` | `shouldAcceptMaxAge120` |
| Camino feliz | Todas las clases válidas | edad `30`, id único, vivo | `VALID` | `shouldRegisterValidPerson` |

## Justificación de los bordes elegidos

- **17 y 18** para la regla de adultez: son los dos valores donde el
  comportamiento cambia de `UNDERAGE` a `VALID`. Probar solo `30` (bien
  adentro de la clase "adulto") no habría detectado un error de `<` vs
  `<=` en la condición.
- **-1, 0, 120 y 121** para el rango de edad válida: `-1` y `121` son los
  primeros valores **fuera** del rango; `0` y `120` son los últimos
  valores **dentro**. Cubrir los cuatro puntos detecta errores de
  operador (`<` en vez de `<=`, por ejemplo) en cualquiera de los dos
  extremos del rango.
- **0 y -5** para el id: `0` es el borde exacto de la regla (`id > 0`);
  `-5` confirma que cualquier negativo, no solo el borde, cae en la misma
  clase.
- **Duplicados** no tiene "valor límite" en sentido numérico, pero sí un
  borde de **secuencia**: la clase depende de si el id ya fue visto
  *antes* en la misma ejecución, por eso la prueba registra el mismo id
  dos veces en la misma instancia de `Registry`.

## Nota sobre nulidad

`person == null` no es parte del espacio de valores de ningún atributo
individual (no se puede pedir "el borde" de una referencia nula), pero se
trata como una clase de equivalencia propia porque el método debe
manejarla explícitamente antes de acceder a cualquier atributo.