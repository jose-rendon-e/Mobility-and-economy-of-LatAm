# 🚦 Movilidad y Economía en Ciudades de Latinoamérica

> ¿La congestión vehicular frena la productividad económica? Un análisis de 15 ciudades latinoamericanas con datos de TomTom y OECD.

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C8BB7?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Estado](https://img.shields.io/badge/estado-completado-brightgreen?style=for-the-badge)

---

## 📌 Tabla de contenido

- [Descripción](#-descripción)
- [Preguntas clave](#-preguntas-clave)
- [Datos](#-datos)
- [Metodología](#-metodología)
- [Resultados principales](#-resultados-principales)
- [Recomendaciones](#-recomendaciones)
- [Limitaciones](#-limitaciones)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Cómo reproducir el análisis](#-cómo-reproducir-el-análisis)
- [Próximos pasos](#-próximos-pasos)
- [Autor](#-autor)
- [Licencia](#-licencia)

---

## 📖 Descripción

Este proyecto evalúa cómo se relaciona la **movilidad urbana** (congestión, retrasos y tiempos de viaje) con la **productividad económica** (PIB per cápita) en las principales ciudades de Latinoamérica durante **2024**.

El objetivo práctico es identificar en qué ciudades conviene priorizar la **inversión en infraestructura de transporte**.

Todo el proceso (limpieza, integración, análisis y visualización) está documentado en un notebook de Jupyter, pensado para ser leído paso a paso.

## ❓ Preguntas clave

1. ¿Las ciudades con mayor PIB per cápita presentan más congestión?
2. ¿Qué ciudades muestran mayor congestión y tiempos de viaje más altos?
3. ¿Existe una relación estadísticamente significativa entre movilidad y productividad?

## 🗂️ Datos

| Fuente | Contenido | Uso en el proyecto |
|---|---|---|
| **TomTom Traffic Index** | Índice de tráfico, retrasos por congestión, longitud de atascos, tiempos de viaje | Variables de movilidad |
| **OECD Cities** | PIB per cápita, desempleo, PM2.5, población | Variables económicas y de contexto |

**Cobertura:** año 2024 · 15 ciudades · 7 países (Argentina, Brasil, Chile, Colombia, México, Perú y Uruguay).

**Variables principales:**

| Variable | Descripción |
|---|---|
| `jams_delay` | Retraso acumulado por congestión |
| `traffic_index_live` | Índice de tráfico en tiempo real |
| `travel_time_live_per10kms_mins` | Minutos por cada 10 km (tiempo actual) |
| `city_gbd_per_capita` | PIB per cápita de la ciudad |

## 🛠️ Metodología

El flujo de trabajo se divide en siete pasos:

1. **Carga y exploración:** revisión de estructura, tipos de datos y valores nulos.
2. **Limpieza y estandarización:** nombres de columnas en `snake_case`, conversión de fechas y tratamiento de números con separadores de miles, comas decimales y símbolos (`%`).
3. **Filtrado temporal:** extracción del año y selección de registros de 2024.
4. **Agregación:** promedios anuales por ciudad para las métricas de tráfico más relevantes.
5. **Integración:** unión `INNER` entre tráfico y economía por `city` y `year`.
6. **Visualización:** boxplot, histograma y gráfico comparativo para detectar distribuciones, valores atípicos y patrones.
7. **Exportación:** generación del dataset final limpio (`ladb_mobility_economy_2024_clean.csv`).

## 📊 Resultados principales

- **No se encontró una relación estadísticamente significativa** entre congestión y PIB per cápita. La correlación entre `jams_delay` y PIB per cápita es de **0,28** (asociación positiva débil, p = 0,307).
- **Ciudad de México** registra el mayor nivel de congestión (`jams_delay` de 2.833).
- **Bogotá** presenta un índice de tráfico elevado (37,61) con un PIB per cápita de 11.442.
- **Montevideo** tiene el PIB per cápita más alto (26.176) y uno de los niveles de congestión más bajos.
- **Lima** registra el mayor tiempo de desplazamiento por cada 10 km (25,67 minutos).

> 💡 **Conclusión:** la congestión no explica por sí sola las diferencias de productividad. Otros factores, como la infraestructura vial, la densidad poblacional y la movilidad urbana en general, probablemente tienen un peso importante.

## 🎯 Recomendaciones

- **Priorizar Bogotá y Lima** para evaluar inversiones en infraestructura de transporte, por su alta congestión y sus indicadores económicos inferiores a los de otras ciudades analizadas.
- **Dar seguimiento a Ciudad de México**, cuyo nivel de congestión es considerable.
- **Validar los indicadores económicos** antes de tomar decisiones presupuestarias, en particular el PIB per cápita de Santiago, que se aleja mucho del resto de las ciudades.
- **Ampliar el análisis a varios años** para determinar si existe una relación sostenida entre movilidad y productividad.

## ⚠️ Limitaciones

- **Un solo año (2024):** no permite analizar tendencias ni establecer causalidad.
- **Muestra pequeña:** 15 ciudades limitan la potencia estadística de las pruebas.
- **Proxy económico:** el PIB per cápita es un indicador aproximado del desempeño económico.
- **Promedios anuales:** agregar datos diarios puede ocultar patrones de hora punta o estacionalidad.
- **Posibles valores atípicos** que requieren revisión adicional.

## 📁 Estructura del repositorio

```
├── data/
│   ├── tomtom_traffic.csv                     # Datos de tráfico (TomTom)
│   ├── oecd_city_economy.csv                  # Datos económicos (OECD)
│   └── ladb_mobility_economy_2024_clean.csv   # Dataset final limpio (generado)
├── notebooks/
│   └── mobility_and_economy_latam.ipynb       # Análisis completo
├── README.md
└── requirements.txt
```

## 🚀 Cómo reproducir el análisis

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd TU_REPOSITORIO
```

### 2. Crear un entorno virtual e instalar dependencias

```bash
python -m venv venv
source venv/bin/activate      # En Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Ejecutar el notebook

```bash
jupyter notebook notebooks/mobility_and_economy_latam.ipynb
```

> 📝 Si los archivos CSV se encuentran en otra ruta, actualiza las rutas en la sección de carga de datos del notebook.

## 🔮 Próximos pasos

- [ ] Incorporar datos históricos (2019–2024) para analizar tendencias.
- [ ] Realizar pruebas de correlación por ciudad y por tipo de hora (pico y valle).
- [ ] Agregar variables de densidad poblacional y transporte público.
- [ ] Crear un dashboard interactivo con Plotly o Streamlit.

## 👤 Autor

**TU NOMBRE**
📧 jjrendone2054@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/jose-rendon-3486a743a/) · 🐙 [GitHub](https://github.com/jose-rendon-e)

## 📄 Licencia

Este proyecto está bajo la licencia [MIT](LICENSE). Los datos de TomTom y OECD mantienen sus propias condiciones de uso.

---

⭐ Si este proyecto te resultó útil, considera darle una estrella al repositorio.
