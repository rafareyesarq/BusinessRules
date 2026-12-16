# BusinessRules

> Primero el valor, después el diagrama.

Un gestor sencillo de reglas de negocio en Java: las reglas se registran, se consultan, se cambian y se validan sin reescribir el programa. Es material de estudio y forma parte de la [Ruta de programador a arquitecto](https://github.com/rafareyesarq/ruta-de-programador-a-arquitecto). Su hermano es [Java-GestorDeReglas](https://github.com/rafareyesarq/Java-GestorDeReglas).

## El problema

El IVA, un tope o un valor mínimo cambian con el tiempo. Si están escritos dentro del código, cada cambio obliga a programar, probar y desplegar de nuevo.

## Cómo funciona

| Clase | Qué hace |
| --- | --- |
| `Rule<T>` | Una regla: un operador (`=`, `!=`, …) y un valor. |
| `Rules<T>` | Contrato para agregar, actualizar, borrar y limpiar reglas. |
| `BusinessRule<T>` | Guarda las reglas de un tipo de dato por nombre de atributo. |
| `ControlBusinessRule` | Punto de entrada: maneja reglas de tipo entero, decimal y texto, y valida un valor contra la regla de su atributo. |

```java
ControlBusinessRule reglas = new ControlBusinessRule();
reglas.addBusinessRules("iva", "=", 19);
reglas.validate("iva", 19);              // true
reglas.updateBusinessRules("iva", "=", 20);
```

## Uso

Requiere Java 8 o superior.

```bash
javac -d out $(find src -name "*.java")
java -cp out com.co.ao.rules.Demo
```

## Decisiones y trade-offs

- **Reglas separadas del código:** cambiar una regla no exige cambiar la lógica. El costo es un componente más que hay que probar y cuidar.
- **Un atributo, un tipo:** si `iva` ya existe como entero, no se puede registrar como texto. Evita reglas contradictorias.
- **En memoria:** las reglas se pierden al cerrar el programa; guardarlas es el siguiente paso.

## Licencia

Pendiente de definir.

---

Hecho por [Rafael Reyes](https://github.com/rafareyesarq), arquitecto empresarial.
