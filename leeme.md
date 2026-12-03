# Guía de Práctica: Aprendizaje Semisupervisado — Detección de Fraude Bancario
En esta práctica resolveremos uno de los desafíos más críticos de la industria financiera: detectar transacciones fraudulentas cuando casi no tenemos ejemplos confirmados.
![alt text](image-5.png)
- En la vida real, revisar manualmente millones de movimientos bancarios es imposible; un banco suele tener apenas un 5% de transacciones auditadas (etiquetadas) y un 95% sin revisar (sin etiquetar). Aquí es donde brilla el Aprendizaje Semisupervisado, permitiéndonos aprovechar ambos mundos para entrenar un modelo de alta precisión.

# 🎯 Objetivos de Aprendizaje
Configurar un entorno aislado de trabajo en Visual Studio Code para la práctica u3-p9-ml-img-0777.
Comprender cómo el Aprendizaje Semisupervisado (Self-Training) utiliza pocos datos etiquetados para "auto-etiquetar" grandes volúmenes de datos desconocidos.
Implementar un detector funcional de fraude financiero desde cero usando scikit-learn.
## Simulación del Dataset Bancario (Etiquetado vs. No Etiquetado)
![alt text](image.png)
## RESUMEN DE ETIQUETAS INICIALES
![alt text](image-1.png)
##  Configuración y Entrenamiento Semisupervisado
## RESULTADOS TRAS EL AUTO-ENTRENAMIENTO 
![alt text](image-2.png)
## Ejemplos de fraudes descubiertos automáticamente
![alt text](image-3.png)
##  Visualización de Resultados (Antes vs. Después)
![alt text](image-4.png)