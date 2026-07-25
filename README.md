# Apuntes de Deep Learning con PyTorch

![Estado](https://img.shields.io/badge/estado-en%20progreso-F59E0B)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.6-EE4C2C?logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

Repositorio de estudio donde documento mi avance práctico en deep learning con
PyTorch, siguiendo como referencia el libro
[Dive into Deep Learning](https://d2l.ai/).

El objetivo es transformar los ejercicios en apuntes reproducibles, con ejemplos
breves y resultados visibles directamente desde GitHub.

## Contenido actual

| Notebook | Temas | Estado |
| --- | --- | --- |
| [01 · Fundamentos de tensores](notebooks/01_fundamentos_de_tensores.ipynb) | Creación, forma, indexación, concatenación, comparaciones, reducciones y broadcasting | ✅ Completado |

## Lo aprendido hasta ahora

- Crear tensores con `arange`, `zeros`, `ones`, `randn` y `tensor`.
- Consultar la forma y el número de elementos de un tensor.
- Cambiar dimensiones con `reshape`.
- Seleccionar filas y columnas mediante indexación.
- Concatenar tensores por filas y columnas.
- Comparar tensores y reducirlos con `sum`.
- Aplicar broadcasting entre tensores de dimensiones compatibles.

## Hoja de ruta

- [x] Fundamentos y manipulación básica de tensores.
- [ ] Operaciones elemento a elemento y administración de memoria.
- [ ] Preprocesamiento de datos.
- [ ] Álgebra lineal y cálculo para deep learning.
- [ ] Diferenciación automática con `autograd`.
- [ ] Regresión lineal desde cero y con la API de PyTorch.
- [ ] Clasificación y redes neuronales multicapa.
- [ ] Convoluciones, redes recurrentes y atención.

La hoja de ruta irá ajustándose a medida que avance el estudio.

## Cómo ejecutar los notebooks

Se recomienda Python 3.11. El notebook actual fue comprobado con PyTorch 2.6.0.

```bash
git clone https://github.com/cristo2401/d2l-pytorch-apuntes.git
cd d2l-pytorch-apuntes

python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter lab
```

Luego abre el directorio `notebooks/` y ejecuta las celdas en orden.

> No se necesita GPU para los ejemplos actuales.

## Estructura

```text
.
├── notebooks/
│   └── 01_fundamentos_de_tensores.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Referencia

- Aston Zhang, Zachary C. Lipton, Mu Li y Alexander J. Smola:
  [Dive into Deep Learning](https://d2l.ai/).

Este repositorio contiene apuntes y ejercicios personales de aprendizaje. No es
una traducción oficial del libro.
