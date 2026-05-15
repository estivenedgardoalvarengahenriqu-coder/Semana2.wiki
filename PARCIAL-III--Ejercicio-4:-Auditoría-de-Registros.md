## Ejercicio 4: Auditoría de Registros

Script que revisa 50 registros del sistema, salta los corruptos (múltiplos de 3) y se detiene completamente si detecta una amenaza de seguridad en el registro 42.

### Conceptos utilizados
- `range(1, 51)` para recorrer los 50 registros
- Operador `%` para detectar múltiplos de 3
- `continue` para saltar registros corruptos
- `break` para detener el proceso ante una amenaza

### Código

```python
# Ejercicio 4: Auditoría de Registros del Sistema
# Revisamos 50 registros, pero algunos están corruptos y uno es una amenaza seria

for registro in range(1, 51):

    # Los múltiplos de 3 están corruptos, los saltamos sin hacer ruido
    if registro % 3 == 0:
        continue

    # Si llegamos al registro 42 hay una brecha de seguridad, paramos todo inmediatamente
    if registro == 42:
        print("¡Alerta! Brecha de seguridad detectada en registro 42. Proceso detenido.")
        break

    # Si el registro está bien, lo procesamos normalmente
    print(f"Procesando registro ID: {registro}")
```

### Ejemplo de salida

```
Procesando registro ID: 1
Procesando registro ID: 2
Procesando registro ID: 4
Procesando registro ID: 5
Procesando registro ID: 7
Procesando registro ID: 8
...
¡Alerta! Brecha de seguridad detectada en registro 42. Proceso detenido.
```