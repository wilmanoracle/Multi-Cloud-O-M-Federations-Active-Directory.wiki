Welcome to the Multi-Cloud-O&M-Federations-Active-Directory wiki!

![image](https://user-images.githubusercontent.com/125857013/220032857-50f8f4e1-425d-4e8a-ad02-68aca14a1143.png)

### ### ### TALLER Observability & Management
1. Ingrese a su tenant en la siguiente url: https://cloud.oracle.com/

2. Dirigase a Observability & Management

3. Configure  alarma de umbral para detectar instancias informáticas que funcionen con umbrales no óptimos

3.1 Abra el menú de navegación y haga clic en Observación y gestión.

3.2 En Supervisión, haga clic en Definiciones de alarma.

3.3  Haga clic en Crear alarma.

3.3. En la página Crear alarma, en Definir alarma, complete o actualice la configuración de la alarma:

Datos de Configuracion 

* Nombre de alarma: alarma no óptima
* Gravedad de alarma: Advertencia
* Cuerpo de la alarma: se ha detectado una utilización no óptima. Una aplicación o proceso puede consumir más CPU del habitual.
* Descripción de la métrica:
* Compartimento: (seleccione el compartimento)
* Espacio de nombres de métrica: oci_computeagent
* Nombre de métrica: CpuUtilization
* Intervalo: 1 m

**Nota:**Los intervalos de alarma válidos dependen de la frecuencia con la que se emite la métrica. Por ejemplo, una métrica emitida cada cinco minutos requiere un intervalo de alarma de 5 minutos o superior. La mayoría de las métricas se emiten cada minuto, lo que significa que la mayoría de las métricas admiten cualquier intervalo de alarma


* Estadística: recuento
* Disparar regla:
* operador: entre
* Valor: 60
* Valor: 80
* Minutos de retraso del disparador: 10
* Configure una notificación por correo electrónico en Definir notificaciones de alarma, Destino:
* Servicio de destino: Notificaciones
* Compartimento: (seleccione el compartimento)
* Tema: Haga clic en Crear nuevo tema
* Nombre del tema: Equipo de operaciones
* Descripción del tema: Canal de supervisión de recursos
* Protocolo de suscripción: Correo electrónico
* Correo electrónico de suscripción: (escriba aquí una dirección de correo electrónico para el equipo de operaciones)
* Formato de mensaje: Enviar mensajes con formato
* Se enviará una notificación por correo electrónico cada vez que se resuelva la regla de disparador.
* Repetir notificaciones cada día:
* ¿Repetir notificación?: (seleccione esta opción)
* Frecuencia de notificación: 24 horas
* clic en Guardar alarma.

**NOTA:** Al terminar tome captura del correo de alarma.

### ### ### TALLER DE OBSERVACION CON PREGUNTAS(Multi-Cloud-O&M-Federations-Active-Directory)

4.Ingrese al link preguntas,  [Formulario de Preguntas]( https://forms.gle/YxHzYKF4gVD7aKYb7)
 por favor  vaya contestando a medida que navegue en la consola de Oracle Cloud 

aCargue el correo de notificacion de la alarma en el siguiente link [Formulario de Preguntas]( https://forms.gle/YxHzYKF4gVD7aKYb7)


b.Nombre dos proveedores que ofrecen el servicio  para  conexiones multicloud

**TIP**

![image](https://user-images.githubusercontent.com/125857013/220038337-7a717b51-2c23-45df-b5ab-1e79ee650971.png)


c.Navegue hasta el modulo de Federacion y responda, ¿ Que otros tipos de federacion existen a parte de la de Microsoft Active Directory Federation Service (ADFS), por favor escribalas?

** TIP**
![federacion1](https://user-images.githubusercontent.com/125857013/220046023-2c5c389e-c0ba-48f1-bbfe-9736353643ae.png)

d. Como se llama el componente de red, que permite la conexion multicloud.

Este se encuentra en el siguiente modulo

**TIP**![networking](https://user-images.githubusercontent.com/125857013/220046436-4249c2de-76ad-42e5-a909-3794abf1d734.png)

e. Cual es el nombre que se le asigna cuando se tiene una arquitectura onpremise - cloud

**TIP** Recuerde la respuesta se dio en el entrenamiento.


Gracias por participar




![Encuesta](https://user-images.githubusercontent.com/125857013/220051210-73624cae-9c82-41f6-9c47-e21d76c92ddd.png)

![racing](https://user-images.githubusercontent.com/125857013/220048414-072a9afc-b8e8-44d5-8446-7970fbf6f022.png)
