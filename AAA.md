# Patrón AAA (Arrange – Act – Assert)

Todas las pruebas por ejemplo del proyecto siguen la misma estructura de
tres pasos, lo que facilita leerlas sin tener que interpretar la intención
de cada línea.

## Ejemplo real del proyecto

```java
@Test
@DisplayName("El mismo id no puede registrarse dos veces")
void shouldRejectDuplicatedId() {
    // Arrange: preparar los datos y el objeto a probar
    Person primeraVez = new Person("Pedro", 100, 30, Gender.MALE, true);
    Person segundaVez = new Person("Pedro", 100, 30, Gender.MALE, true);

    // Act: ejecutar la acción que queremos probar
    RegisterResult primerResultado = registry.registerVoter(primeraVez);
    RegisterResult segundoResultado = registry.registerVoter(segundaVez);

    // Assert: verificar el resultado esperado
    assertEquals(RegisterResult.VALID, primerResultado);
    assertEquals(RegisterResult.DUPLICATED, segundoResultado);
}
```

- **Arrange:** se crean dos `Person` con el mismo `id`.
- **Act:** se registra cada una en el mismo `Registry`.
- **Assert:** se verifica que la primera sea `VALID` y la segunda
  `DUPLICATED`.

## Pautas seguidas

- Un `@BeforeEach` centraliza el `Arrange` común a todas las pruebas
  (`registry = new Registry();`), evitando repetirlo.
- Cada prueba tiene un único foco: una sola regla de negocio por método.
- Los nombres de los métodos siguen el patrón `should…When…` para que el
  nombre por sí solo explique el escenario, incluso antes de leer el
  cuerpo del test.
- Se usa `@DisplayName` para describir el comportamiento en lenguaje
  natural, útil al leer el reporte de Maven o de un IDE.