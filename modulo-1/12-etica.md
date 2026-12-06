## 12 Ética

# Parte 1 · Pregunta En una línea
1 **¿Datos personales?** 
Sí. Por ejemplo, edad. Pero no son rastreables
2 **¿Reidentificar?** 
Continente + Género + Rango de edad
3 **¿Representación?**
Sí, +8,300 continente Oceanía; 1462 son adultos mayores, 3577 adultos, 2155 jóvenes adultos y 1130 jóvenes
4 **¿Proxy?**
Sí, género
5 **¿Perjudicados?** 
Nadie, al menos que se use para penalizar a quienes pongan una mala review
6 **¿Explicable?** 
Sí, son promedios y gráficos
7 **¿Escala?** 
100 mil reviews
8 **¿Apelar?**
No. Es anónimo dado a que no contiene nombres o correos. Además no pueden corregir su respuesta

## Parte 2 · Un caso de O’Neil: El algoritmo COMPAS de reincidencia criminal

En su libro *Armas de Destrucción Matemática*, Cathy O’Neil analiza el sistema **COMPAS** (*Correctional Offender Management Profiling for Alternative Sanctions*), un algoritmo propietario utilizado en tribunales de Estados Unidos para predecir el riesgo de que una persona acusada vuelva a cometer un delito y así orientar decisiones sobre fianzas y sentencias. Aunque se presentó como una herramienta objetiva para eliminar los prejuicios humanos de los jueces, una investigación de ProPublica demostró que el sistema clasificaba erróneamente a personas afroamericanas como de "alto riesgo" casi al doble de tasa que a personas blancas, mientras subestimaba el riesgo en acusados blancos.

* **Opacidad:** El algoritmo es desarrollado por una empresa privada (Northpointe/Equivant) y está protegido como secreto comercial. Ni los acusados, ni sus abogados, ni siquiera los propios jueces conocen la fórmula exacta ni el peso que se le asigna a cada variable para calcular el puntaje de riesgo, lo que impide auditar o apelar el resultado.
* **Escala:** El sistema se implementó de forma masiva en múltiples jurisdicciones y estados de EE. UU., evaluando a cientos de miles de personas dentro del sistema de justicia penal y convirtiéndose en un estándar de decisión automatizada con alcance nacional.
* **Daño:** Al alimentarse de datos históricos que reflejan desigualdades estructurales (como códigos postales, historial de arrestos en barrios más vigilados o antecedentes familiares), el modelo perpetúa y amplifica el sesgo racial bajo una apariencia de neutralidad matemática, derivando en penas más severas, negación de libertad bajo fianza y destrucción de proyectos de vida sin posibilidad de defensa.
* **Un cambio que lo haría menos dañino:** Exigir **transparencia algorítmica y auditorías externas obligatorias** antes de su uso judicial (eliminando el secreto comercial en decisiones públicas), además de excluir variables indirectas (*proxies* socioeconómicos o geográficos) y restringir el puntaje únicamente para asignar programas de apoyo o reinserción social, nunca para endurecer condenas o negar fianzas.

---

## Parte 3 · Ficha de datos (`E-Commerce Customer Reviews 2026`)

* **Origen y fuente:** Dataset público descargado de Kaggle (*E-Commerce Customer Reviews 2026*, usuario `datascikhan`), recopilado para el análisis de experiencia del cliente (CX), sentimiento y detección de reseñas en comercio electrónico.
* **Tamaño y cobertura:** Consta de **100,000 registros** (reseñas) y **47 variables** (tras depuración), abarcando 18 categorías de productos, 4 plataformas digitales y 12 países durante el año 2026.
* **Variables principales:** Incluye métricas de satisfacción (`Customer_Satisfaction_Score`, `Star_Rating`), NLP/sentimiento (`Sentiment_Score`, `Emotion`, `Quality_Sentiment`), comportamiento de compra (`Verified_Purchase`, `Days_Since_Purchase`) e indicadores de confiabilidad (`Fake_Review_Score`).
* **Sesgos y limitaciones detectadas:** Presenta un fuerte desbalance hacia calificaciones positivas (70% son de 4–5 estrellas), estacionalidad marcada hacia el último trimestre (36% en Q4) y un **30% de reseñas sin compra verificada**, donde se concentra el 100% de las reseñas con alto índice de sospecha de falsedad (`Fake_Review_Score >= 0.50`).
* **Uso previsto y restricciones éticas:** Diseñado exclusivamente para análisis agregado de CX, modelado predictivo de satisfacción y filtros preventivos de moderación; no debe utilizarse para penalizar automáticamente cuentas individuales de usuarios sin revisión humana debido a la naturaleza probabilística de sus puntajes de sentimiento y fraude.