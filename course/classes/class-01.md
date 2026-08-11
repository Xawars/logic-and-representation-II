# Clase 1 — Estructuras Nodales y Listas Ligadas

**Fecha:** 4 de agosto de 2026
**Modalidad:** Virtual (Moodle/Aula Semilla y Google Colab)

---

## 1. Presentación del Curso y Cronograma

- **Corrección del Cronograma:** Solo habrá un parcial presencial (acumulativo). El cronograma corregido se enviará por correo y anuncios.
- **Unidades del curso:**
  1. Listas, Pilas y Colas
  2. Análisis Algorítmico
  3. Recursión
  4. Árboles y Grafos
  5. Programación Dinámica
  6. Introducción a la teoría NP-Completitud y Grafos

## 2. Evaluación y Metodología

- **Laboratorios y Casos de Estudio:** 10% - 15%
- **Parcial Presencial (15%):** Semana 12 (17 o 24 de octubre)
- **Trabajo Final (20%):** Sustentación individual
- **Monitoría:** En proceso de contratación (taller grabado + 5 horas semanales)
- **Entregas:**
  - Solo por la plataforma (no correo)
  - Plazos estrictos (domingos 11:30 p.m.)
  - Individual, parejas o tríos
  - **Regla de oro:** Si trabajan en equipo, los nombres de **todos** los integrantes deben estar en el archivo

## 3. Entorno de Trabajo y Uso de IA

- **Herramienta Principal:** Python en Google Colab
- **Cómo entregar en Colab:**
  1. Archivo descargado en formato `.ipynb`
  2. Enlace (URL) compartido del Colab
- **Uso de IA:** Es una herramienta válida, pero el estudiante debe saber programar y entender la lógica

## 4. Vectores vs. Listas Ligadas

### Vectores (Memoria Estática)
- Tamaño fijo definido desde el inicio
- Si llegan más datos de los esperados, no sirve
- Si llegan menos, se desperdicia memoria

### Listas Ligadas (Memoria Dinámica)
- Usan memoria RAM asignada por el sistema operativo en tiempo de ejecución
- Se pide espacio a medida que llegan los datos

## 5. El Concepto de "Nodo"

Un nodo es un trozo de memoria dividido en dos partes:

1. **Dato / Información:** Lo que queremos guardar (número, string, objeto)
2. **Liga / Apuntador:** Dirección del siguiente nodo

- **Fin de la lista:** El último nodo tiene liga = `None`
- **Cabeza de la lista:** Variable que guarda la dirección del primer nodo

## 6. Código Desarrollado en Clase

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
            
            # ERROR INTENCIONAL: Falta actual = actual.liga
            while actual.liga is not None:
                pass 
            
            actual.liga = nuevo
```

## 7. Tarea

Analizar el código del método `agregar`, encontrar por qué el ciclo `while` no funciona correctamente y pensar en la solución. La próxima clase se continuará con métodos de inserción, búsqueda y ordenamiento de Listas Simplemente Ligadas.
