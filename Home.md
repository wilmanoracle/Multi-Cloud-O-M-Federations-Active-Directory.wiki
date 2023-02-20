Welcome to the Multi-Cloud-O&M-Federations-Active-Directory wiki!

![image](https://user-images.githubusercontent.com/125857013/220032857-50f8f4e1-425d-4e8a-ad02-68aca14a1143.png)

### ### ### TALLER O&M
1. Ingrese a su tenant en la url https://cloud.oracle.com/

2. Dirigase a Obs
3.Configure  una alarma de umbral para una instancia informática, configure una alarma de umbral para detectar instancias informáticas que funcionen con umbrales no óptimos comprobando los valores de métrica fuera de un rango definido.

3.1 Abra el menú de navegación y haga clic en Observación y gestión.
3.2 En Supervisión, haga clic en Definiciones de alarma.
3.3  Haga clic en Crear alarma.
3.3. En la página Crear alarma, en Definir alarma, complete o actualice la configuración de la alarma:

## ## ## Nombre de alarma: alarma no óptima
## ## ## Gravedad de alarma: Advertencia
## ## ## Cuerpo de la alarma: se ha detectado una utilización no óptima. Una aplicación o proceso puede consumir más CPU del habitual.
## ## ## Descripción de la métrica:
## ## ## Compartimento: (seleccione el compartimento)
## ## ## Espacio de nombres de métrica: oci_computeagent
## ## ## Nombre de métrica: CpuUtilization
## ## ## Intervalo: 1 m

Nota:Los intervalos de alarma válidos dependen de la frecuencia con la que se emite la métrica. Por ejemplo, una métrica emitida cada cinco minutos requiere un intervalo de alarma de 5 minutos o superior. La mayoría de las métricas se emiten cada minuto, lo que significa que la mayoría de las métricas admiten cualquier intervalo de alarma.
## ## ## Estadística: recuento
## ## ## Disparar regla:
## ## ## operador: entre
## ## ## Valor: 60
## ## ## Valor: 80
## ## ## ## Minutos de retraso del disparador: 10
## ## ## ## Configure una notificación por correo electrónico en Definir notificaciones de alarma, Destino:
## ## ## ## Servicio de destino: Notificaciones
## ## ## ## Compartimento: (seleccione el compartimento)
## ## ## ## Tema: Haga clic en Crear nuevo tema
## ## ## ## Nombre del tema: Equipo de operaciones
## ## ## ## Descripción del tema: Canal de supervisión de recursos
## ## ## ## Protocolo de suscripción: Correo electrónico
## ## ## ## Correo electrónico de suscripción: (escriba aquí una dirección de correo electrónico para el equipo de operaciones)
## ## ## ## Formato de mensaje: Enviar mensajes con formato
## ## ## ## Se enviará una notificación por correo electrónico cada vez que se resuelva la regla de disparador.
## ## ## ## Repetir notificaciones cada día:
## ## ## ## ¿Repetir notificación?: (seleccione esta opción)
## ## ## ## Frecuencia de notificación: 24 horas
## ## ## ## Haga clic en Guardar alarma.
