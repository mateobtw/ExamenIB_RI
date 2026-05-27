# Examen Primer Bimestre — Recuperación de la Información 2026-A
**Estudiante:** Mateo Cumbal  
**Asignatura:** ICCD753 Recuperación de la Información  
**Paralelo:** GR1CC — Prof. Iván Carrera

---

## Descripción

Sistema de recuperación de información basado en embeddings densos (`all-MiniLM-L6-v2`) y similitud coseno, aplicado sobre el corpus *Rotten Tomatoes Movies and Critic Reviews*.

---

## Requisitos

- Python 3.10+
- Las siguientes librerías (ver celda de instalación en el notebook):

```
sentence-transformers
scikit-learn
matplotlib
seaborn
pandas
numpy
```

---

## Datos

Descargar el dataset desde Kaggle:  
[Rotten Tomatoes Movies and Critic Reviews Dataset](https://www.kaggle.com/datasets/andrezaza/clapper-massive-rotten-tomatoes-movies-and-reviews)

Colocar los dos archivos CSV en la **misma carpeta que el notebook**:

```
rotten_tomatoes_critic_reviews.csv
rotten_tomatoes_movies.csv
```

---

## Ejecución

1. Instalar dependencias (solo la primera vez):
   ```bash
   pip install sentence-transformers scikit-learn matplotlib seaborn pandas numpy
   ```

2. Abrir el notebook:
   ```bash
   jupyter notebook CumbalMateo_ex1bim_ir26a.ipynb
   ```

3. Ejecutar todas las celdas en orden de arriba hacia abajo (`Kernel > Restart & Run All`).

> La generación de embeddings para 15,000 documentos toma aproximadamente 4 minutos en CPU.
