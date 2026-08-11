# Actividad 1 — Tarea Clase 1

**Fecha asignada:** 4 de agosto de 2026
**Fecha límite:** Antes de la Clase 2

---

## Instrucciones

Analizar el siguiente código Python que implementa un método `agregar` para una Lista Simplemente Ligada. La profesora inyectó un error intencionalmente.

```python
class Nodo:
    def __init__(self, valor):
        self.info = valor
        self.liga = None

class ListaSimplementeLigada:
    def __init__(self):
        self.primer = None

    def agregar(self, valor):
        nuevo = Nodo(valor)

        if self.primer is None:
            self.primer = nuevo
        else:
            actual = self.primer
            
            while actual.liga is not None:
                pass 
            
            actual.liga = nuevo
```

## Preguntas

1. **¿Cuál es el error lógico en el método `agregar`?**
2. **¿Qué problema genera este error?** (Describe qué sucede cuando se ejecuta el código)
3. **¿Cuál es la solución correcta?** (Escribe la línea de código que falta)
4. **¿Qué hace el campo `liga` en un nodo?**
5. **¿Qué representa `None` en el contexto de una lista ligada?**

## Entrega

- Responder las preguntas en un archivo `.ipynb` de Google Colab
- Incluir el código corregido
- Subir el archivo `.ipynb` y el enlace compartido a la plataforma
