# portafolio-ciencia-datos

# Predicción de Satisfacción y Detección de Reseñas Sospechosas en E-commerce

## Pregunta
¿Qué puntaje de satisfacción (`Customer_Satisfaction_Score`) tendrá una nueva reseña a partir de los atributos operativos del pedido, la categoría del producto y el sentimiento del comentario? *(Pregunta predictiva / Tarea de regresión).*

## Datos
* **Fuente:** Dataset público *E-Commerce Customer Reviews 2026* (Kaggle).
* **Volumen:** 100,000 reseñas y 47 variables depuradas en 18 categorías, 4 plataformas y 12 países.
* **Limpieza:** Estandarización de fechas (`DD/MM/AAAA`), eliminación de identificadores sin valor analítico y depuración de columnas constantes sin varianza.

## Análisis
* **Exploración y segmentación:** Cruce de calificación en estrellas, verificación de compra, estacionalidad mensual y puntaje de sospecha (`Fake_Review_Score`).
* **Modelado predictivo (Regresión):** Entrenamiento y evaluación de modelos para estimar `Customer_Satisfaction_Score` evitando fuga de datos (`Star_Rating` y `Product_Quality_Score`). **[PENDIENTE: métricas finales RMSE/MAE del modelo seleccionado]**.

## Hallazgos
* El **70.0%** de las reseñas son positivas (4–5 estrellas) y el **44.9%** tienen 5 estrellas.
* El **30.0%** de las reseñas provienen de compras no verificadas, donde el índice promedio de sospecha sube **56%** (de 0.27 a 0.42).
* El **100%** de las reseñas de alto riesgo (`Fake_Review_Score >= 0.50`, 11,103 casos) son no verificadas; el **91.2%** tiene 5 estrellas y el **8.8%** tiene 1 estrella.
* El último trimestre (Q4) concentra el **36%** de las reseñas sospechosas; **Mobile App** y **Website** acumulan el **70%** del riesgo.

## Dashboard
* Storyboard ejecutivo de 5 cuadros en **Power BI** orientado a *Trust & Safety* y Producto Digital para activar filtros preventivos en compras no verificadas antes de Q4. **[PENDIENTE: enlace o captura del tablero]**.

## Consideraciones éticas
* **Sesgos:** Desbalance hacia calificaciones positivas (70%) y concentración estacional en diciembre.
* **Uso responsable:** Los puntajes de fraude y sentimiento son probabilísticos; sirven para priorizar revisiones preventivas, nunca para sancionar cuentas automáticamente sin validación humana.