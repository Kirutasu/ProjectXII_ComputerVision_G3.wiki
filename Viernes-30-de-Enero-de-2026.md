Daily Scrum – Viernes 30 de Enero de 2026

Asistentes: Aroa, Nacho, Kiru y Alfonso 

**1. Tema principal:** Estado entrenamientos de modelos:
* Cada miembro continúa experimentando y entrenando modelos: yolov8s, yolov8n, yolov11n, yolo11x
* Comentamos los problemas que nos estamos encontrando



**2. Compartir limitaciones encontradas en el entrenamiento en la ejecución de los notebooks**
* La mayor limitación que nos estamos encontrando es la del hardware de nuestras máquinas (GPU) 
* Posibilidad de ejecutar los entrenamientos en Docker en local
* Limitaciones de Google Colab



### Próximos pasos (acciones)

Jugamos con distintos parámetros para ver si se consiguen mejores métricas:
============================================================
COMPARACIÓN: YOLOv8n vs YOLOv11n
============================================================

Métrica              YOLOv8n      YOLOv11n     Cambio    
------------------------------------------------------
mAP@0.50             0.2810       0.7990       +184.3%
Precision            0.3590       0.7530       +109.8%
Recall               0.3320       0.6855       +106.5%
Épocas               50           101         
------------------------------------------------------

Nos damos hasta el lunes para acordar el modelo que mejores estadísticas nos haya dado.

Compartimos otra métricas obtenidas con yolov8n y yolov11n y son peores que las alcanzadas con yolov8x de Kiru.
* Precision: 0.885
* Recall: 0.846
* mAP50: 0.927
* mAP50-95: 0.9

Paralelamente continuaremos investigando sobre los componentes del proyecto y la lógica de funcionamiento del mismo.

### Decisiones clave tomadas
* Acordamos seguir investigando más en la aquitectura del proyecto (frontend, backend, docker, BBDD, almacenamiento para vídeos)
* Se descarta de momento usar Celery Worker (Procesamiento asíncrono de vídeos con Computer Vision) y Message Broker (cola de tareas y caché de resultados), puesto que para el MVP, no se va a ser para acceso concurrente de varios usuarios subiendo un video.
