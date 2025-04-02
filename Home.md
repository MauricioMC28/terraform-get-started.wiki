<p align='center'><img src='https://raw.githubusercontent.com/maycloud-mx/ilustraciones/0fab493b3286ec818ada37ebbed9165ccdbd169a/logotipos/terraform-logo.svg' height='50'></p>


# ¿Qué es Infraestructura como Codigo con Terraform? 📄

🔧 La herramienta Infraestructura como Codigo (IaC) permite administrar infraestructura por medio de archivos de configuración, en vez de una Interfaz gráfica.

✅ IaC permite **construir**, **cambiar**, y **administrar** infraestructura de manera segura, consistente y repetible al definir configuraciones que pueda versionar, reutilizar y compartir

Terraform es una herramienta IaC lanzada por HashiCorp. Permite definir recursos e infraestructura en archivos de configuración declarativos legibles para humanos y administra el ciclo de vida de su infraestructura.
Estás son algunas ventajas de Terraform:

- Puede administrar infraestructura en multiple platarformas Cloud
- El lenguaje de configuración es legible lo que ayuda a escribir código de infraestructura rápidamente.
- El estado de Terraform permite realizar un seguimiento de los cambios de recursos a lo largo de las implementaciones.
- Puede enviar sus configuraciones al control de versiones (GIT) para colaborar de forma segura en la infraestructura.

# Administra cualquier infraestructura.

Los plugins de Terraforms llamados proveedores permiten a Terraform interactuar con las plataformas Cloud y otros servicios por medio de sus APIs. HashiCorp y la comunidad de Terraform han escrito más de 1000 proveedores para administrar recursos en Amazon Web Services (AWS), Azure, Google Cloud Platform (GCP), Kubernetes, Helm, GitHub, Splunk, y DataDog, etc.

> [!Note]
> Encuentra proveedores para las plataformas y servicios en el siguiente enlace: [Terraform Registry](https://registry.terraform.io/browse/providers?product_intent=terraform)
> En caso de no encontrar el proveedor, puedes escribir uno propio.

# Estandariza los flujos de trabajo de implementación

Los proveedores definen unidades individuales de infraestructura como recursos, por ejemplo, _instancias de cómputo_ or _redes privadas_.
Puede componer recursos de diferentes proveedores en configuraciones reutilizables de Terraform llamados __módulos__, y gestionarlos con un lenguaje y flujo de trabajo consistente.


El lenguaje de configuración de Terraform es declarativo, es decir, describe el estado final deseado para su infraestructura.
Los proveedores de Terraform calculan automáticamente las dependencias entre recursos para crearlos o eliminarlos en el orden correcto.

![Flujo de trabajo de Terraform](https://raw.githubusercontent.com/maycloud-mx/ilustraciones/0fab493b3286ec818ada37ebbed9165ccdbd169a/diagramas-svg/terraform-diagrama-actualizado.svg)

- __Scope__ Identifica la infraestructura del proyecto
- __Author__ Escribe la configuración de la infraestructura
- __Initialize__ Instala los plugins necesarios que necesita Terraform para administrar la infraestructura
- __Plan__ Muestra la vista previa de los cambios que Terraform realizará
- __Apply__ Realiza los cambios planeados.


# Rastrea la infraestructura

Terraform registra la infraestructura en un archivo de estado, que actúa como fuente de información para el entorno. Este archivo se utiliza para determinar los cambios necesarios en la infraestructura para que coincida con la configuración.

# Colabora

Terraform permite colaborar en la infraestructura con el BackEnd de manera remota. Al usar HCP Terraform (gratuito para 5 usuarios), puedes compartir tu estado de forma segura con tus compañeros de equipo, proporcionar un entorno estable para la ejecución de Terraform y evitar situaciones de competencia cuando varias personas realizan cambios de configuración a la vez.

También puede conectar HCP Terraform a sistemas de control de versiones (VCS) como GitHub, GitLab, etc., lo que permite proponer cambios en la infraestructura al confirmar cambios de configuración en el VCS. Esto permite gestionar los cambios en la infraestructura mediante el control de versiones, como lo haría con el código de la aplicación.