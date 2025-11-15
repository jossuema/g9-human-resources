# README.md

![TalentFlow Banner](assets/header_banner.png)
![Portrait](assets/portrait.png)

# TalentFlow - People Analytics Project

> Analisis profundo de datos de recursos humanos para identificar patrones de crecimiento profesional, compensacion y retencion de talento

## Tabla de Contenidos

- [Descripcion del Proyecto](#descripcion-del-proyecto)
- [Objetivos](#objetivos)
- [Dataset](#dataset)
- [Metodologia](#metodologia)
- [Variables Clave](#variables-clave)
- [Hallazgos Principales](#hallazgos-principales)
- [Visualizaciones](#visualizaciones)
- [Conclusiones](#conclusiones)
- [Recomendaciones](#recomendaciones)

---

## Descripcion del Proyecto

**TalentFlow** es un proyecto de People Analytics desarrollado como parte del curso **Python for Data Analytics (CBMP5)**. El objetivo es analizar un dataset de recursos humanos para identificar patrones clave relacionados con el crecimiento profesional, la compensacion salarial y los factores que influyen en la retencion de empleados.

El proyecto aplica tecnicas de ciencia de datos para responder preguntas criticas de negocio y generar recomendaciones accionables para la gestion estrategica de talento.

### Contexto

> "Lo que no se mide, no se puede mejorar." - Peter Drucker

Este principio guia nuestro enfoque analitico: convertir datos de recursos humanos en insights estrategicos que permitan tomar decisiones basadas en evidencia.

---

## Objetivos

El analisis se centra en cuatro preguntas fundamentales:

1. **Como influye la evaluacion del desempeno en el nivel de puesto y el ingreso mensual?**
2. **La capacitacion tiene un impacto significativo en el crecimiento profesional?**
3. **Los empleados con mas anos de experiencia tienen mayores ingresos?**
4. **Existe una relacion entre el campo de estudio y el nivel de puesto?**

---

## Dataset

### Informacion General

- **Archivo**: `PFDAPeopleanalytics.csv`
- **Dimensiones**: 1,470 filas × 36 columnas
- **Tipo**: Datos anonimizados de empleados de una organizacion

### Calidad de Datos

| Metrica | Valor |
|---------|-------|
| **Total de registros** | 1,470 |
| **Total de variables** | 36 |
| **Valores nulos** | 60 (0.12%) |
| **Columnas afectadas** | 2 (OverTime, RelationshipSatisfaction) |
| **Outliers detectados** | 1,087 en 10 variables |
| **Metodo de deteccion** | IQR (Rango Intercuartilico) |

#### Tratamiento de Valores Nulos

```python
# Columnas con valores nulos
missing_data = {
    'OverTime': 30,  # 2.04%
    'RelationshipSatisfaction': 30  # 2.04%
}
```

La concentracion de valores nulos en solo 2 columnas (0.12% del total) indica una **excelente calidad de datos**.

---

## Metodologia

![Flujo Metodologico](assets/flowchart.png)

### Proceso de Analisis

1. **Carga y Exploracion del Dataset**
   - Analisis descriptivo inicial
   - Identificacion de tipos de variables

2. **Limpieza de Datos**
   - Deteccion de valores nulos
   - Identificacion de outliers mediante metodo IQR
   - Validacion de rangos y consistencia

3. **Ingenieria de Variables**
   - Creacion de `TrainingGroup` (Baja, Media, Alta, Muy Alta)
   - Creacion de `JobLevelcat` (Bajo, Medio, Alto)

4. **Analisis Exploratorio**
   - Estadistica descriptiva
   - Analisis de distribuciones
   - Matriz de correlaciones

5. **Analisis de Preguntas de Investigacion**
   - Evaluacion de desempeno vs compensacion
   - Impacto de capacitacion en crecimiento
   - Experiencia vs ingreso
   - Campo de estudio vs nivel de puesto

---

## Variables Clave

### Variables Principales del Analisis

| Variable | Tipo | Descripcion |
|----------|------|-------------|
| **Attrition** | Categorica | Indica si el empleado renuncio (Yes/No) |
| **MonthlyIncome** | Numerica | Ingreso mensual del empleado |
| **JobLevel** | Ordinal | Nivel jerarquico (1-5) |
| **TotalWorkingYears** | Numerica | Anos totales de experiencia laboral |
| **TrainingTimesLastYear** | Numerica | Cantidad de capacitaciones en el ultimo ano |
| **EducationField** | Categorica | Campo de estudio del empleado |
| **PerformanceRating** | Ordinal | Calificacion de desempeno (1-4) |
| **YearsSinceLastPromotion** | Numerica | Anos desde el ultimo ascenso |

### Variables Derivadas

#### TrainingGroup
Categorizacion de la intensidad de capacitacion:
- **Baja**: 0-1 capacitaciones
- **Media**: 2 capacitaciones
- **Alta**: 3 capacitaciones
- **Muy Alta**: 4 o mas capacitaciones

#### JobLevelcat
Agrupacion de niveles jerarquicos:
- **Bajo**: Niveles 1-2
- **Medio**: Nivel 3
- **Alto**: Niveles 4-5

---

## Hallazgos Principales

### 1. Desalineacion entre Desempeno y Compensacion

**Conclusion**: La evaluacion de desempeno NO influye de manera consistente en el ingreso mensual ni en el nivel de puesto.

#### Evidencia por Departamento

| Departamento | Impacto de Mejor Evaluacion |
|--------------|----------------------------|
| Manufactura | +16% en ingreso |
| Healthcare | +13% en ingreso |
| **Ventas** | **-14% en ingreso** |
| **Gerencia** | **-5% en ingreso** |

**Implicacion**: La empresa no cuenta con un sistema unificado de compensacion. Los criterios varian drasticamente entre departamentos, generando inequidades.

---

### 2. Capacitacion Sin Impacto en Crecimiento Profesional

**Conclusion**: Mayor capacitacion NO se traduce en mejores salarios, ascensos ni promociones mas rapidas.

![Impacto de Capacitacion](assets/chart_2.png)

#### Datos Comparativos

| Grupo | Ingreso Mediano | Nivel Promedio | Aumento Salarial |
|-------|----------------|----------------|-----------------|
| Baja (0-1) | $5,343 | 2.1 | 15.2% |
| Media (2) | $5,100 | 2.0 | 15.1% |
| Alta (3) | $4,950 | 2.0 | 15.0% |
| Muy Alta (4+) | $4,810 | 1.9 | 15.1% |

**Observacion critica**: Los empleados con **menor capacitacion** tienen **mayores ingresos**.

#### Causas Identificadas
- Programas de capacitacion no alineados con necesidades del negocio
- La experiencia y antiguedad pesan mas que la formacion formal
- Falta de vinculacion entre capacitacion y planes de carrera

---

### 3. Experiencia como Predictor de Ingreso

**Conclusion**: Existe una correlacion positiva moderada-fuerte (r = 0.68) entre anos de experiencia e ingreso mensual.

#### Patrones Observados

```
Experiencia 0-5 anos → Sin empleados con salarios altos
Experiencia 5-20 anos → Mayor concentracion de datos (periodo de crecimiento)
Experiencia 25+ anos → Sin empleados con salarios bajos
Experiencia 35+ anos → Algunos con salarios medios/bajos (area de oportunidad)
```

**Insight**: Empleados con mas de 35 anos de experiencia que permanecen en roles operativos representan una oportunidad para planes de desarrollo.

---

### 4. Campo de Estudio y Oportunidades de Ascenso

**Conclusion**: Si existe relacion entre el campo de estudio y el nivel de puesto.

#### Campos con Mayor Movilidad
- **Marketing**: Alta representacion en puestos altos
- **Technical Degree**: Mejores niveles salariales

#### Campos con Menor Movilidad
- **Life Sciences**: Concentracion en niveles medios
- **Medical**: Limitada presencia en puestos altos

---

## Visualizaciones

### Analisis de Outliers

![Outliers por Variable](assets/chart_1.png)

Se identificaron 1,087 outliers distribuidos en 10 variables, siendo `TrainingTimesLastYear` (238) y `PerformanceRating` (226) las mas afectadas.

### Correlaciones Clave

![Correlaciones](assets/correlation_chart.png)

| Par de Variables | Correlacion |
|-----------------|-------------|
| JobLevel - MonthlyIncome | 0.95 (muy fuerte) |
| PerformanceRating - PercentSalaryHike | 0.77 (fuerte) |
| TotalWorkingYears - MonthlyIncome | 0.68 (moderada) |
| TrainingTimesLastYear - MonthlyIncome | 0.01 (nula) |

**Insight**: El nivel de puesto es el predictor mas fuerte del ingreso, mientras que la capacitacion no muestra relacion alguna.

---

## Conclusiones

### Problemas Estructurales Identificados

1. **Desalineacion Capacitacion-Compensacion**
   - Existe una clara desconexion entre inversion en capacitacion y crecimiento profesional
   - Requiere reevaluacion completa de programas de entrenamiento

2. **Estructura Salarial Rigida**
   - La compensacion esta determinada principalmente por nivel jerarquico
   - El campo de estudio es un fuerte predictor de diferencias salariales
   - La evaluacion de desempeno tiene impacto inconsistente

3. **Inequidad Departamental**
   - Criterios de compensacion varian drasticamente entre areas
   - Falta de sistema unificado genera percepcion de injusticia

4. **Baja Tasa de Rotacion**
   - Indica estabilidad laboral
   - Entorno favorable para retener talento
   - Requiere analisis detallado de casos de Attrition

---

## Recomendaciones

### 1. Revisar Estrategia de Capacitacion

#### Identificar Diferencias
- Investigar que tipo de capacitacion reciben empleados de alto nivel (mentoring, coaching, certificaciones)
- Asegurar equidad de oportunidades para todo el personal

#### Enfocarse en Ascenso
- Implementar programas de capacitacion formales enfocados en desarrollo de habilidades para ascenso
- Priorizar grupos de entrenamiento Bajo y Medio
- Vincular capacitacion con planes de carrera claros

### 2. Analisis de Competitividad Salarial

#### Estudio de Mercado
- Realizar benchmarking salarial para puestos de alto nivel
- Priorizar areas peor pagadas (Recursos Humanos, Marketing)
- Garantizar compensacion competitiva para evitar rotacion

#### Priorizar Attrition
- Analizar en profundidad causas de renuncia (previa limpieza de valores nulos)
- Identificar patrones de riesgo
- Implementar estrategias de retencion proactivas

### 3. Sistema Unificado de Compensacion

- Establecer criterios transparentes y consistentes entre departamentos
- Vincular evaluacion de desempeno con compensacion de manera sistematica
- Implementar bandas salariales estandarizadas

### 4. Planes de Desarrollo para Veteranos

- Programa especial para empleados con 35+ anos de experiencia
- Planes de sucesion y transferencia de conocimiento
- Reconocimiento de trayectoria

---

## Como Reproducir el Analisis

### Requisitos Previos

```bash
# Python 3.8 o superior
python --version

# Instalar dependencias
pip install -r requirements.txt
```

### requirements.txt

```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
scipy>=1.7.0
```

### Pasos para Ejecutar

1. **Clonar el repositorio**
```bash
git clone https://github.com/tu-usuario/talentflow.git
cd talentflow
```

2. **Instalar dependencias**
```bash
pip install -r requirements.txt
```

3. **Cargar el dataset**
```python
import pandas as pd

# Cargar datos
df = pd.read_csv('data/PFDAPeopleanalytics.csv')

# Exploracion inicial
print(df.info())
print(df.describe())
```

4. **Ejecutar analisis de valores nulos**
```python
# Identificar valores nulos
missing = df.isnull().sum()
print(missing[missing > 0])
```

5. **Deteccion de outliers (Metodo IQR)**
```python
from scipy import stats

def detect_outliers_iqr(data, column):
    Q1 = data[column].quantile(0.25)
    Q3 = data[column].quantile(0.75)
    IQR = Q3 - Q1
    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR
    outliers = data[(data[column] < lower_bound) | (data[column] > upper_bound)]
    return len(outliers)

# Aplicar a columnas numericas
numerical_cols = df.select_dtypes(include=['int64', 'float64']).columns
outlier_counts = {col: detect_outliers_iqr(df, col) for col in numerical_cols}
```

6. **Crear variables derivadas**
```python
# TrainingGroup
df['TrainingGroup'] = pd.cut(
    df['TrainingTimesLastYear'],
    bins=[-1, 1, 2, 3, 100],
    labels=['Baja', 'Media', 'Alta', 'Muy Alta']
)

# JobLevelcat
df['JobLevelcat'] = pd.cut(
    df['JobLevel'],
    bins=[0, 2, 3, 5],
    labels=['Bajo', 'Medio', 'Alto']
)
```

7. **Analisis de correlaciones**
```python
import seaborn as sns
import matplotlib.pyplot as plt

# Matriz de correlacion
corr_matrix = df[['JobLevel', 'MonthlyIncome', 'PerformanceRating', 
                   'TrainingTimesLastYear', 'TotalWorkingYears']].corr()

# Visualizacion
plt.figure(figsize=(10, 8))
sns.heatmap(corr_matrix, annot=True, cmap='coolwarm')
plt.title('Mapa de Calor de Correlaciones')
plt.show()
```

### Notebooks

Si prefieres un entorno interactivo, puedes utilizar el notebook incluido:

```bash
jupyter notebook notebooks/analysis_notebook.ipynb
```

---

## Equipo

Este proyecto fue desarrollado por el **Grupo 9** como parte del curso **Python for Data Analytics (CBMP5)**.

### Integrantes

| Nombre | Rol | LinkedIn |
|--------|-----|----------|
| **Maria del Carmen Cordova Muniz** | Data Analyst | [Perfil](#) |
| **Milena Tahily Giler Risco** | Data Analyst | [Perfil](#) |
| **Stalyn Alfredo London Duchi** | Data Scientist | [Perfil](#) |
| **Manuel Josue Malla Campoverde** | Data Engineer | [Perfil](#) |
| **Katty Lorena Ugalde Almeida** | Business Analyst | [Perfil](#) |

---

## Licencia

Este proyecto es de codigo abierto y esta disponible bajo la licencia MIT.

```
MIT License

Copyright (c) 2024 TalentFlow Team

Se concede permiso, de forma gratuita, a cualquier persona que obtenga una copia
de este software y de los archivos de documentacion asociados (el "Software"), para
utilizar el Software sin restriccion, incluyendo sin limitacion los derechos a usar,
copiar, modificar, fusionar, publicar, distribuir, sublicenciar, y/o vender copias
del Software.
```