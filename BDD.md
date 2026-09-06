# Escenarios BDD (Given – When – Then)

Cada prueba unitaria tiene un escenario equivalente en lenguaje de
negocio, para que alguien sin conocer JUnit pueda validar que el
comportamiento esperado es el correcto.

| Test (JUnit) | Escenario BDD |
|---|---|
| `shouldRegisterValidPerson` | **Given** una persona viva, de 30 años, con id único; **When** intento registrarla; **Then** el resultado debe ser `VALID` |
| `shouldRejectDeadPerson` | **Given** una persona no viva; **When** intento registrarla; **Then** el resultado debe ser `DEAD`, sin importar su edad |
| `shouldReturnInvalidWhenPersonIsNull` | **Given** la persona es `null`; **When** intento registrarla; **Then** el resultado debe ser `INVALID` |
| `shouldRejectWhenIdIsZeroOrNegative` | **Given** una persona con `id = 0` (o negativo), viva y mayor de edad; **When** intento registrarla; **Then** el resultado debe ser `INVALID` |
| `shouldRejectInvalidAgeBelowZero` | **Given** una persona viva con edad `-1`; **When** intento registrarla; **Then** el resultado debe ser `INVALID_AGE` |
| `shouldRejectInvalidAgeOver120` | **Given** una persona viva con edad `121`; **When** intento registrarla; **Then** el resultado debe ser `INVALID_AGE` |
| `shouldRejectUnderageAt17` | **Given** una persona viva de 17 años, con id válido; **When** intento registrarla; **Then** el resultado debe ser `UNDERAGE` |
| `shouldAcceptAdultAt18` | **Given** una persona viva de 18 años, con id válido; **When** intento registrarla; **Then** el resultado debe ser `VALID` |
| `shouldAcceptMaxAge120` | **Given** una persona viva de 120 años, con id válido; **When** intento registrarla; **Then** el resultado debe ser `VALID` |
| `shouldRejectDuplicatedId` | **Given** una persona ya registrada con un id determinado; **When** intento registrar a otra persona con el mismo id; **Then** el resultado debe ser `DUPLICATED` |

## Escenario adicional (propiedad, no ejemplo puntual)

```gherkin
Escenario: Toda persona no viva es rechazada, sin importar sus demás datos
  Dado (Given) una persona con cualquier edad, id y género válidos, pero no viva
  Cuando (When) intento registrarla
  Entonces (Then) el resultado siempre debe ser DEAD
```

Este escenario no corresponde a un solo test, sino a la propiedad
`unaPersonaNoVivaSiempreEsRechazada` (jqwik), que lo verifica sobre miles
de combinaciones generadas automáticamente en vez de un solo ejemplo.