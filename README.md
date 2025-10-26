# Actividad Individual: Comparativa de IDEs
### IDEs elegidos:
- **Visual Studio Code (VSC)** – Entorno de desarrollo libre
- **IntelliJ IDEA (JetBrains)** – Entorno de desarrollo propietario

### Aclariacion:
Se podria usar cualquier IDE de JetBrains, IntelliJ IDEA simplemente es por tomar uno, en mi opinion, el mas popular. Ademas es el que mas he usado por mi paso por la Universidad programando en Java.

---

## 2.1 Instalación de entornos de desarrollo (CE 2.a)

### Preguntas evaluativas

**¿Qué diferencias encontraste en el proceso de instalación entre el IDE propietario y el libre?** 

Visual Studio Code tiene un proceso de instalación más ligero y rápido. Su instalador ocupa menos espacio y permite empezar a usar el IDE casi de inmediato. Esto se debe a que VSC actua como editor de 
codigo de forma mas nativa o primitiva posible, sin embargo, el uso de caracteristicas a parte como los plugins hace que se pueda transformar en un IDE tan complejo y pesado como el usuario quiera. 
Tambien es importante destacar, que esto ultimo puede ser un arma de doble filo, ya que puede generar muchisimas complicacioes e incompatibilidades. Imagina que quieres editar un archivo liviano de 
JavaScript (JS) o Python y para ello habres el VSC cargando absolutamente todos los posibles interpretes, compiladores y entornos virtuales que has descargado en plugins.

Por otro lado, IntelliJ IDEA requiere un instalador más grande y tarda más tiempo, ya que incluye más herramientas integradas (como compiladores, depuradores y soporte para múltiples lenguajes). 
Además, IntelliJ solicita la creación o inicio de sesión con una cuenta JetBrains debido a que requiere de licencia para su uso.

**¿Qué ventajas identificaste en cada uno de los entornos durante la instalación?**

- **Visual Studio Code:** Instalación rápida, configuración mínima y posibilidad de usar una versión portátil sin instalación completa. Como he mencionado, hasta donde el usuario quiera llegar.
- **IntelliJ IDEA:** Configuración inicial más completa, con detección automática de SDKs y herramientas de desarrollo, lo que facilita empezar proyectos complejos. Tambien se aplica en todos los 
demas IDEs de Jetbrains IntelliJ IDEA es simplemente por tomar uno (el mas popular de la empresa segun mi criterio)

### Evidencia:

![Captura de pantalla 2025-10-26 181034.png](img%2FCaptura%20de%20pantalla%202025-10-26%20181034.png)

---

## 2.2 Gestión de módulos y extensiones (CE 2.b)

### Preguntas evaluativas

**¿Cómo fue el proceso de instalación de extensiones o módulos en cada IDE?**  

- En **Visual Studio Code**, el proceso es muy sencillo gracias al Marketplace integrado. Solo se necesita buscar la extensión y hacer clic en “Instalar”. Los plugins de mayor complejidad requieren reiniciar el IDE.
- En **IntelliJ IDEA**, los plugins se gestionan desde el menú de configuración o desde el Marketplace interno, siendo también un proceso intuitivo, aunque algunos plugins requieren reiniciar el IDE.
  Es cierto que es un poco menos intuitivo en mi opinion, podemos decir que se encuentra un poco mas "escondido".

**¿Qué beneficios proporcionan las extensiones o plugins que instalaste para el desarrollo de tus proyectos?** 

Las extensiones añaden soporte adicional para lenguajes y herramientas. Por ejemplo:
- En **VSC**, la extensión de Python permite ejecutar y depurar código fácilmente. Por otro lado, tenemos plugins como temas visuales y esteticos "Atom One Dark Theme", poder escuchar pistas de audio 
sin salirnos del entorno "audio-preview", ver y modificar colores en base a su hexadecimal "Color Highlight", ademas de snippets para JS, Jupyter, Live-Share como en IDEs de Jetbrains, formateadores 
de codigo "Prettier", Git de forma grafica "Git-Graph", Copilot de GitHub y un largo etc...
- En **IntelliJ IDEA**, el plugin de Kotlin proporciona un entorno completo con autocompletado, compilación y depuración nativa a parte de Java, que basicamente es de donde nace Kotlin. Otros plugins 
pueden ser: AWS Toolkit para gestion backend, Vims, Scala, Flutter, temas para cambiar la estetica, asistentes de IA, etc.. (mas de lo mismo como en VSC)

### Evidencia:
![Captura de pantalla 2025-10-26 181303.png](img%2FCaptura%20de%20pantalla%202025-10-26%20181303.png)
![Captura de pantalla 2025-10-26 181339.png](img%2FCaptura%20de%20pantalla%202025-10-26%20181339.png)
![Captura de pantalla 2025-10-26 181407.png](img%2FCaptura%20de%20pantalla%202025-10-26%20181407.png)
---

## 2.3 Personalización y automatización del entorno (CE 2.c)

### Preguntas evaluativas

**¿Qué aspectos del entorno personalizaste y cómo mejoró tu experiencia de desarrollo?**  

Este punto ya lo he mencionado en el anterior, sin embargo, voy a destacar las ideas.
- En **Visual Studio Code**, se personalizó el tema de color, la tipografía y los atajos de teclado. Esto mejoró la legibilidad y la productividad.  
- En **IntelliJ IDEA**, se modificó el esquema de colores y el layout del panel de proyectos, lo que permitió una navegación más cómoda.

**¿Cómo configuraste la automatización de tareas y en qué te benefició durante el trabajo?** 

En **VSC**, se configuró una tarea en el archivo `tasks.json` o `settings.json` para ejecutar scripts automáticamente. Tambien podemos añadir los plugins de snippets que podemos instalar.
En **IntelliJ IDEA**, se configuró una acción de “Run Configuration” para compilar y ejecutar proyectos de forma automática con un solo clic, basicamente esta integrado ya de forma mas intuitiva por el IDE.
Esto ahorró tiempo y redujo errores manuales.

### Evidencia:
![Captura de pantalla 2025-10-26 181551.png](img%2FCaptura%20de%20pantalla%202025-10-26%20181551.png)
![Captura de pantalla 2025-10-26 181703.png](img%2FCaptura%20de%20pantalla%202025-10-26%20181703.png)
![Captura de pantalla 2025-10-26 181740.png](img%2FCaptura%20de%20pantalla%202025-10-26%20181740.png)
![Captura de pantalla 2025-10-26 181815.png](img%2FCaptura%20de%20pantalla%202025-10-26%20181815.png)
---

## 2.4 Configuración del sistema de actualización (CE 2.d)

### Preguntas evaluativas

**¿Cómo configuraste las actualizaciones automáticas en cada IDE?**

- En **Visual Studio Code**, se activó la opción de actualizaciones automáticas desde el menú de configuración general. Realmente es curioso que este mismo menu es el mismo archivo que `settings.json`,
es una interfaz visual extrayendo informacion del archivo para que sea mas comodo e intuitivo editarlo por el usuario
- En **IntelliJ IDEA**, se configuró la opción de actualización estable desde: Aparencia → Configuracion del sistema → Actualizaciones, permitiendo notificaciones automáticas.

**¿Por qué es importante mantener el IDE actualizado en proyectos de desarrollo?**

Mantener el IDE actualizado garantiza la compatibilidad con nuevas versiones de lenguajes, corrige vulnerabilidades y mejora el rendimiento general del entorno. Además, las actualizaciones suelen 
incluir nuevas herramientas y funcionalidades que facilitan el desarrollo. Es en esencia como cualquier actualizacion de cualquier software, siempre es recomendable actualizar a la version mas estable.

### Evidencia:
![Captura de pantalla 2025-10-26 181941.png](img%2FCaptura%20de%20pantalla%202025-10-26%20181941.png)
![Captura de pantalla 2025-10-26 182026.png](img%2FCaptura%20de%20pantalla%202025-10-26%20182026.png)
---

## 2.5 Generación de ejecutables a partir de código fuente en distintos lenguajes (CE 2.e)

### Descripción de la tarea
Se escribió un programa que cuenta de 10 a 0 y luego imprime “¡Despegue!” utilizando **Java** y **Kotlin** en **IntelliJ IDEA**.

### Preguntas evaluativas

**¿Cuál fue el proceso para ejecutar el mismo programa en diferentes lenguajes dentro del mismo IDE?**  

En IntelliJ IDEA, se crearon dos proyectos: uno en Java y otro en Kotlin. El proceso de compilación y ejecución fue similar, ya que el IDE detecta automáticamente el lenguaje y configura las 
dependencias necesarias porque IntelliJ una de sus especialidades es justamente estos 2 lenguajes.

**¿Qué diferencias encontraste en la generación del ejecutable entre los dos lenguajes?**
- En **Java**, el ejecutable se genera como un archivo `.class` dentro de la carpeta `out/production`.
- En **Kotlin**, el compilador también genera bytecode Java, pero los archivos resultantes se ubican en una estructura de carpetas ligeramente diferente.  
  Ambos se ejecutan sobre la Java Virtual Machine (JVM), ya lo hemos visto en el anterior tema, pero Kotlin requiere menos líneas de código para lograr el mismo resultado, 
que supongo que lo veremos en un futuro proximo.

### Evidencia:
![Captura de pantalla 2025-10-26 182132.png](img%2FCaptura%20de%20pantalla%202025-10-26%20182132.png)
![Captura de pantalla 2025-10-26 182202.png](img%2FCaptura%20de%20pantalla%202025-10-26%20182202.png)~~~~
---

## 2.6 Generación de ejecutables con diferentes IDEs a partir del mismo código fuente (CE 2.f)

### Descripción de la tarea
Se escribió un programa en **Python** que cuenta de 10 a 0 y luego imprime “¡Despegue!”.  
El mismo código se ejecutó en **Visual Studio Code** y **IntelliJ IDEA**.

### Preguntas evaluativas

**¿Qué diferencias encontraste al ejecutar el mismo código fuente en diferentes IDEs?** 

En **Visual Studio Code**, la ejecución del script es inmediata usando la terminal integrada o el botón de ejecución del intérprete Python antes habiendo instalado los plugins para su interpretacion.
En **IntelliJ IDEA**, fue necesario configurar un “Run Configuration” específico para Python, pero ofrece una depuración más potente y un entorno más estructurado. Sin embargo, es necesario instalar 
plugins para poder ejecutarlo, seleccionar interprete etc.. si hubiesemos usado JetBrains PyCharms esto seria de forma automatica, tan facil como ejecutar Java o Kotlin en JetBrains IntelliJ IDEA.

**¿Cuál de los IDEs te pareció más cómodo o eficiente para ejecutar el código Python o el lenguaje que hayas elegido? ¿Por qué?**  

Vamos a recapitular, para proyectos simples o scripts, **Visual Studio Code** es más cómodo y rápido gracias a su ligereza y flexibilidad. Sin embargo, para proyectos grandes o con múltiples dependencias,
**IntelliJ IDEA** es más eficiente por su integración avanzada, refactorización automática y potente depurador. Podemos decir, que esta es la gran diferencia de ambos. Viendo esta perspectiva creo que 
seria mas optimo usar VSC para ejecutar este simple codigo de Python. 

### Evidencia:
![Captura de pantalla 2025-10-26 182912.png](img%2FCaptura%20de%20pantalla%202025-10-26%20182912.png)
![Captura de pantalla 2025-10-26 182202.png](img%2FCaptura%20de%20pantalla%202025-10-26%20182202.png)
---

## Conclusión

Visual Studio Code destaca por su ligereza, simplicidad y rapidez, ideal para desarrolladores que buscan flexibilidad. IntelliJ IDEA, en cambio, ofrece un entorno más completo y robusto, con herramientas 
integradas que facilitan el trabajo en proyectos complejos.Ambos IDEs son altamente personalizables y potentes, pero la elección entre uno y otro depende del tipo de proyecto y las necesidades del desarrollador.

---
