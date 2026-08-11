# Actividad 2 — Tarea Clase 2

**Fecha asignada:** 6 de agosto de 2026
**Fecha límite:** Antes de la Clase 3

---

## Instrucciones

Corregir y completar el método `eliminar` de la clase `Lista1`. La profesora dejó el código con errores lógicos y de sintaxis a propósito.

```python
class Nodo:
    def __init__(self, informacion):
        self.dato = informacion
        self.liga = None

class Lista1:
    def __init__(self):
        self.primer = None

    def agregar(self, valor):
        nuevo_nodo = Nodo(valor)
        if self.primer is None:
            self.primer = nuevo_nodo
        else:
            actual = self.primer
            while actual.liga is not None:
                actual = actual.liga
            actual.liga = nuevo_nodo

    def mostrar(self):
        if self.primer is None:
            print("Aún no lo encuentro, lista vacía")
        else:
            actual = self.primer
            while actual is not None:
                print(actual.dato)
                actual = actual.liga

    def eliminar(self, valor):
        # 1. Lista vacía
        if self.primer is None:
            print("La lista está vacía")
            return

        # 2. El nodo a borrar es el primero
        if self.primer.dato == valor:
            self.primer = self.primer.liga
            return

        # 3. El nodo a borrar está en medio o al final (INCOMPLETO/CON ERRORES)
        actual = self.primer
        anterior = None
        while actual is not None:
            if actual.dato == valor:
                anterior.liga = actual.liga
                return
            anterior = actual
            actual = actual.liga
        print("El nodo no existe")
```

## Preguntas

1. **¿Cuáles son los errores en el código del método `eliminar`?**
2. **¿Qué sucede si se intenta eliminar un nodo que no existe en la lista?**
3. **¿Qué sucede si la lista solo tiene un nodo y se intenta eliminar ese nodo?**
4. **Corregir y completar el código del método `eliminar`** cubriendo los tres casos:
   - Lista vacía
   - Nodo a borrar es el primero
   - Nodo a borrar está en medio o al final

## Prueba

Crear una lista, agregar varios nodos, eliminar uno y mostrar la lista resultante para verificar que funciona correctamente.

## Entrega

- Responder las preguntas y entregar el código corregido en un archivo `.ipynb` de Google Colab
- Subir el archivo `.ipynb` y el enlace compartido a la plataforma
