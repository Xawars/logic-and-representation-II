# Clase 2 — Construcción de Listas Simplemente Ligadas

**Fecha:** 6 de agosto de 2026
**Modalidad:** Virtual (Moodle/Aula Semilla y Google Colab)

---

## 1. Organización del Curso y Novedades

- **Cronograma:** Se enviará por correo y se publicará en el foro de novedades.
- **Parcial Presencial:** Solo uno, en la semana 12 (17 o 24 de octubre).
- **Laboratorios:** El primero será la próxima semana (10% - 15%).
- **Entregas:** Solo por la plataforma. Incluir archivo `.ipynb` y enlace compartido. Nombres de todos los integrantes en el código.
- **Monitoría:** La universidad sigue buscando monitor.

## 2. Repaso: Vectores vs. Listas Ligadas

### Vectores (Memoria Estática)
- Tamaño fijo desde el inicio
- Si se necesitan más espacios, hay problema
- Si se necesitan menos, se desperdicia memoria

### Listas Ligadas (Memoria Dinámica)
- Tamaño no es fijo
- Se pide memoria al sistema operativo a medida que se necesita
- Optimiza el uso de la memoria RAM

### Listas en Python
Las listas de Python (`list`) ya son estructuras de alto nivel. En el curso se construirán listas desde cero para entender el concepto computacional.

## 3. Construcción de Listas Simplemente Ligadas

### Creación de Nodos y Listas

```python
class Nodo:
    def __init__(self, informacion):
        self.dato = informacion
        self.liga = None

class Lista1:
    def __init__(self):
        self.primer = None  # Al inicio, la lista está vacía
```

### Método: Agregar un Nodo (al final)

```python
    def agregar(self, valor):
        nuevo_nodo = Nodo(valor)
        if self.primer is None:
            self.primer = nuevo_nodo
        else:
            actual = self.primer
            while actual.liga is not None:
                actual = actual.liga  # Avanzar al siguiente nodo
            actual.liga = nuevo_nodo  # Ligar el último nodo al nuevo
```

### Método: Mostrar la Lista

```python
    def mostrar(self):
        if self.primer is None:
            print("Aún no lo encuentro, lista vacía")
        else:
            actual = self.primer
            while actual is not None:
                print(actual.dato)
                actual = actual.liga
```

### Método: Eliminar un Nodo

Tres casos principales:
1. **Lista vacía:** No hay nada que borrar
2. **Nodo a borrar es el primero:** Actualizar `primer` al segundo nodo
3. **Nodo en medio o al final:** Recorrer con dos apuntadores (`actual` y `anterior`) para enlazar el `anterior` con el `siguiente` del `actual`

```python
    def eliminar(self, valor):
        # 1. Lista vacía
        if self.primer is None:
            print("La lista está vacía")
            return

        # 2. El nodo a borrar es el primero
        if self.primer.dato == valor:
            self.primer = self.primer.liga
            return

        # 3. El nodo a borrar está en medio o al final (INCOMPLETO/CON ERRORES EN CLASE)
        actual = self.primer
        anterior = None
        while actual is not None:
            if actual.dato == valor:
                # Se encontró el nodo a borrar
                anterior.liga = actual.liga
                return
            anterior = actual
            actual = actual.liga
        print("El nodo no existe")
```

## 4. Tareas y Próximos Pasos

- **Formar parejas** para el primer laboratorio
- **Corregir el código de "Eliminar":** Completar los tres casos de eliminación
- **Próxima clase:** Listas simplemente ligadas (métodos corregidos) y Listas Doblemente Ligadas
