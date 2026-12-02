# Combinaciones en Python: Recursión, Programación Dinámica y Backtracking

Cuaderno de Jupyter (`Python 3`) que implementa tres enfoques clásicos para trabajar con combinaciones sin repetición: cálculo recursivo del coeficiente binomial, tabulación mediante programación dinámica y generación explícita de subconjuntos mediante *backtracking*.

## Tecnologías
- Python 3 (Jupyter Notebook / IPython)

## Estructura del proyecto
```text
├── combinaciones.ipynb
└── README.md
```
## Funcionamiento
combinaciones_recursivo(m, n):Calcula $C(m, n)$ de forma recursiva utilizando la identidad de Pascal ($C(m-1, n-1) + C(m-1, n)$), con casos base para n == 0, n == m y n > m (incluye prueba con $C(7, 3) = 35$).
Reglas.py:
- Combinaciones_dp(m, n): Construye una tabla bidimensional C de tamaño (m + 1) x (n + 1) mediante programación dinámica ascendente para obtener $C(m, n)$ evitando recomputaciones redundantes (incluye prueba con $C(52, 5) = 2,598,960$).
- generar_combinaciones(conjunto, n): Utiliza recursión con backtracking (backtrack(inicio, combinacion_actual)) para construir y devolver todas las combinaciones de tamaño n a partir de conjunto  

## Ejecución
- Clona o descarga Combinaciones.ipynb en un directorio.
- Abre el cuaderno en Jupyter Notebook, JupyterLab o Visual Studio Code con un kernel de Python 3.
- Ejecuta Combinaciones.ipynb, con las celdas en orden para visualizar los resultados impresos de cada función.

## Autor 
Angel Kenneth Sánchez Sandoval
