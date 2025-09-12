# Análisis de Rotación de Personal de Recursos Humanos

### Descripción del Proyecto
Este proyecto de ciencia de datos se enfoca en el análisis y la predicción de la rotación de empleados en una empresa. Utilizando datos de Recursos Humanos, el objetivo principal es identificar los factores clave que influyen en que un empleado decida dejar la compañía y, a partir de esos hallazgos, proponer recomendaciones estratégicas para la retención del talento.

### Objetivo
El objetivo principal es construir un modelo de aprendizaje automático capaz de predecir la rotación de empleados y, al mismo tiempo, interpretar dicho modelo para entender qué variables son más importantes en este proceso.

---

### Conjunto de Datos
El análisis se realiza sobre el archivo `HR_Analytics.csv`, que contiene información detallada sobre empleados, incluyendo datos demográficos, rol de trabajo, desempeño, salario, y otros factores relevantes.

Puedes acceder al conjunto de datos directamente desde este repositorio, asegurándote de que tu código apunte a la URL "raw" de GitHub.

---

### Tecnologías y Librerías
* **Lenguaje:** Python
* **Librerías:**
    * `Pandas` y `NumPy` para la manipulación y el análisis de datos.
    * `Matplotlib` y `Seaborn` para la visualización de datos.
    * `Scikit-learn` para el preprocesamiento, modelado y evaluación.
    * `XGBoost` y `LightGBM` para la creación de modelos de alta precisión.
    * `Imblearn` para el manejo de desbalance de clases (uso de `SMOTE`).

### Resultados del Análisis de Rotación

---

#### **Hallazgos Clave**

Después de un análisis exploratorio, se identificaron los siguientes puntos que influyen en la rotación de personal:

* **Horas Extras (OverTime):** Los empleados que trabajan horas extras tienen una tasa de rotación significativamente más alta.
* **Rol de Trabajo (JobRole):** Roles como `Sales Representative` tienen una tasa de rotación desproporcionadamente alta.
* **Frecuencia de Viajes (BusinessTravel):** La rotación es más alta entre los empleados que viajan con frecuencia.
* **Años desde la Última Promoción (YearsSinceLastPromotion):** A mayor tiempo sin promoción, mayor es el riesgo de rotación.
* **Años con el Mismo Gerente (YearsWithCurrManager):** Un estancamiento en esta variable puede indicar un riesgo de salida.

---

#### **Recomendaciones Accionables para RRHH**

Basado en los hallazgos, se proponen las siguientes acciones estratégicas para mejorar la retención de talento:

##### **Gestión de Roles Críticos y Horas Extras**
* Implementar programas de soporte específicos para roles con alta rotación.
* Limitar las horas extras y evaluar la carga de trabajo para reducir el agotamiento.

##### **Política de Viajes e Incentivos**
* Revisar la política de viajes para evaluar su impacto negativo y buscar alternativas.
* Considerar el uso de los viajes como una **recompensa o incentivo** por logros, en lugar de una obligación.
* Revisar la política de incentivos para mantener una baja rotación y dar atención especial a los roles clave.

##### **Planes de Carrera y Crecimiento**
* Establecer rutas de avance claras para los empleados, con programas de mentoría y desarrollo.
* Monitorear a los empleados con largos periodos sin promoción para intervenir a tiempo.

##### **Mejora del Liderazgo y la Objetividad**
* Brindar capacitación a gerentes para mejorar su liderazgo y gestión de equipos.
* Fomentar la **rotación de gerentes** para evitar el "enamoramiento laboral" o sesgos que afecten la objetividad.

##### **Evaluación de la Satisfacción y Clima Laboral**
* Implementar un proceso de evaluación **tridimensional** (trabajador, gerente y proveedores).
* Asegurar que las encuestas de satisfacción sean realizadas por terceros y de forma **anónima**.
* Establecer una política de evaluación del personal clara para identificar los roles más críticos.
### Recomendaciones Adicionales



#### **Reconocimiento y Compensación**

* **Revisión Salarial:** Realizar un estudio de mercado para asegurar que los salarios y beneficios son competitivos y están alineados con el sector. Una compensación adecuada es fundamental para la retención, especialmente en roles de alta demanda.
* **Programas de Reconocimiento:** Implementar un programa de reconocimiento regular. Esto puede incluir felicitaciones públicas, premios por desempeño o recompensas no monetarias. Sentirse valorado por el trabajo bien hecho refuerza el compromiso y reduce la rotación.
### Cómo Ejecutar el Notebook
---
1.  Clona este repositorio en tu máquina local.
2.  Instala las dependencias necesarias (`pip install pandas numpy scikit-learn matplotlib seaborn imblearn-learn xgboost lightgbm`).
3.  Abre el archivo `1HR_Atrition.ipynb` en tu entorno de desarrollo (`Jupyter`, `VS Code`, etc.) y ejecuta las celdas una por una.
