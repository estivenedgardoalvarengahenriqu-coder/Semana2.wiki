## Ejercicio 2: Cobro Seguro

Terminal de cobro que acumula precios con precisión bancaria. Usa `Decimal` en lugar de `float` para evitar errores de redondeo, y maneja entradas inválidas sin cerrar el programa.

### Conceptos utilizados
- Bucle `while` infinito
- `try-except` específico para `ValueError`
- Clase `Decimal` del módulo `decimal`
- `f-string` para mostrar el total final

### Código

```python
# Ejercicio 2: Terminal de Cobro Seguro
# Usamos Decimal en lugar de float porque con float los centavos se descuadran
from decimal import Decimal

total = Decimal("0")

# El terminal se queda corriendo hasta que el cajero ingrese 0 para cerrar
while True:
    entrada = input("Ingrese el precio del producto (0 para finalizar): ")

    try:
        precio = Decimal(entrada)

        # Si el usuario mete 0, cerramos y mostramos el total
        if precio == 0:
            break

        total += precio
        print(f"Precio agregado: ${precio}  |  Total acumulado: ${total}")

    except ValueError:
        # Si escribieron letras o algo raro, avisamos pero no tronamos el programa
        print("Advertencia: eso no es un número válido, intente de nuevo.")

print(f"\nTotal final de la compra: ${total}")
```

### Ejemplo de uso

| Entrada | Salida |
|---|---|
| `5.99` | Precio agregado: $5.99 |
| `abc` | Advertencia: eso no es un número válido |
| `0` | Total final de la compra: $5.99 |

---