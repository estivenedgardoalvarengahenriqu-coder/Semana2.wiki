## Ejercicio 1: Clasificación de Paquetes

Este programa recibe un código de rastreo en formato AÑO-CATEGORÍA-PAÍS,
extrae la categoría con slicing y determina si la ruta es local o internacional.

### ¿Cómo funciona?
- Valida que la entrada no esté vacía
- Extrae la categoría usando `.split()`
- Usa operador ternario para definir la ruta

### Código
```python
etiqueta = input("Ingrese el código de rastreo: ")

if etiqueta == "" or etiqueta is None:
    print("Error: el código está vacío.")
else:
    partes = etiqueta.split("-")
    categoria = partes[1]
    print(f"Categoría detectada: {categoria}")

    ruta = "Ruta Local" if etiqueta.endswith("SV") else "Ruta Internacional"
    print(f"Tipo de ruta: {ruta}")
```
### Ejemplo de uso

| Entrada | Salida |
|---|---|
| `2024-TECNOLOGIA-SV` | Categoría: TECNOLOGIA / Ruta Local |
| `2024-ROPA-ES` | Categoría: ROPA / Ruta Internacional |
| *(vacío)* | Error: el código de rastreo está vacío |

---