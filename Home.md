# **Bienvenidos a la wiki de ISO25-ISO2-BC5-Testing-P2!**
   <img width="708" height="152" alt="image" src="https://github.com/user-attachments/assets/fd813529-b066-49db-8b4e-89f41cd87e25" />

# **📖Historia**

2025/26 Ingeniería del Software II

UCLM – Escuela Superior de Informática - Grupo BC5

Pareja 2: Mariam Tamayo Sánchez y Manuel Martín Tembleque 

# **🔗 Enlaces a Documentos (rama main)**
A continuación se incluyen los enlaces directos a los elementos más relevantes del proceso de testing.
Todos los documentos y resultados se encuentran en la rama master del repositorio.

## **📊 Informe de Cobertura (JaCoCo)**
📄 **[Informe HTML de cobertura (pricipal)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/jacoco/index.html)**   
Informe visual generado por JaCoCo donde se puede comprobar la cobertura de líneas, métodos y ramas del código:
![jococo](https://github.com/user-attachments/assets/2b622375-9bdd-4841-82ac-d551e44728c5)


📄 **[Informe XML de JaCoCo](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/jacoco/jacoco.xml)**  
Archivo utilizado para análisis automático de la cobertura.

📄 **[Informe CSV de JaCoCo](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/jacoco/jacoco.csv)**  
Resumen numérico de los resultados de cobertura obtenidos.

## **🧪 Resultados de las Pruebas Unitarias**
 📁 **[Informes de ejecución (Maven Surefire)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/tree/main/TarifaAerea/target/surefire-reports)**  
Contiene los informes generados tras la ejecución de las pruebas unitarias, mostrando los tests ejecutados y su resultado:
<img width="1160" height="131" alt="image" src="https://github.com/user-attachments/assets/9e12f8eb-43c6-4447-b2b6-60e63a254213" />
<img width="1899" height="415" alt="image" src="https://github.com/user-attachments/assets/aaedb4f7-c9ea-40e6-88b9-08de0cc957df" />
<img width="1901" height="391" alt="image" src="https://github.com/user-attachments/assets/ce4eaa23-4e7e-407c-82d7-00d2212fcf7f" />
<img width="1838" height="749" alt="image" src="https://github.com/user-attachments/assets/3e37fabc-2a62-4a50-a265-2b2294d7463b" />

## 📁 Código Analizado y Probado
 📄 **[Clase principal del sistema](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/src/main/java/com/tarifa/TarifaAerea.java)**  
Clase principal sobre la que se han diseñado y aplicado las pruebas unitarias.

 📄 **[Clase de pruebas unitarias (JUnit)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/src/test/java/com/tarifa/TarifaAereaTest.java)**    
Implementación de las pruebas unitarias que validan el comportamiento de la clase principal.

 📁 **[Directorio de tests](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/tree/main/TarifaAerea/src/test/java/com/tarifa)**  
Contiene las pruebas unitarias desarrolladas para el proyecto.

### ⚙️ Configuración del Testing
📄 **[Archivo de configuración Maven (pom.xml)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/pom.xml)**   
Incluye la configuración de las herramientas de testing utilizadas:
- Maven Surefire Plugin
- JaCoCo Maven Plugin

### 🛠️ Evidencias de Mantenimiento del Proyecto
Las pruebas de mantenimiento del proyecto se apoyan en los informes automáticos generados por Maven Site, ubicados en el directorio: [Mantenimiento](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/tree/main/TarifaAerea/target/site)

Desde el archivo [index](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/jacoco/index.html) se accede de forma centralizada a todas las evidencias que permiten evaluar la mantenibilidad, calidad y estructura del código

📊 Informes de mantenimiento más relevantes
[Cobertura de código (JaCoCo)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/jacoco/jacoco.xml)  
Permite comprobar la cobertura por clases y métodos, identificar código no cubierto y apoyar tareas de refactorización y mantenimiento evolutivo.

[Resultados de pruebas (Surefire)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/surefire-report.html)  
Muestra los tests ejecutados y su estado, garantizando la estabilidad del sistema tras cambios.

[Análisis estático del código](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/pmd.html)  
Detecta problemas de estilo, duplicación, malas prácticas y errores potenciales que afectan a la mantenibilidad.

[Estructura del proyecto](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/plugins.html)  
Facilita la comprensión del proyecto, sus dependencias y las herramientas configuradas.

[Documentación y navegación del código](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/tree/main/TarifaAerea/target/site/xref-test)   
Proporciona documentación JavaDoc y navegación entre clases, apoyando el mantenimiento correctivo y evolutivo.

## 📈 Análisis de Resultados
El informe de JaCoCo muestra un nivel adecuado de cobertura sobre las clases principales del proyecto, permitiendo verificar que los métodos más relevantes han sido correctamente probados.

Las pruebas unitarias se han ejecutado sin errores, lo que indica un comportamiento correcto del sistema según los casos de prueba definidos.

## 🧪 Parte Testing
En esta sección se recoge todo el trabajo relacionado con la verificación y validación del software desarrollado en la Práctica 3 de Ingeniería del Software II.

Se han aplicado pruebas unitarias automáticas utilizando JUnit 5, junto con herramientas de análisis de cobertura (JaCoCo) y ejecución de pruebas (Maven Surefire), con el objetivo de garantizar la corrección del código y medir el grado de cobertura alcanzado.


# La planificación de tareas será:  

| 📌 Problema | 👥 Pareja 1: Lucia y Carlos            | 👥 Pareja 2: Mariam y Manuel            | 👥 Pareja 3: Noelia y Roberto            |
|-------------|------------------------|------------------------|------------------------|
| **Problema 1** | Implementar programa   | Ejercicio teórico      | Prácticas de laboratorio |
| **Problema 2** | Prácticas de laboratorio | Implementar programa   | Ejercicio teórico      |
| **Problema 3** | Ejercicio teórico      | Prácticas de laboratorio | Implementar programa   |

