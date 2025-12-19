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
<img width="1231" height="284" alt="image" src="https://github.com/user-attachments/assets/a1bc9ca6-9a4e-4146-8ea0-d6b7ec206318" />

Informe visual generado por JaCoCo donde se puede comprobar la cobertura de líneas, métodos y ramas del código.

📄 **[Informe XML de JaCoCo](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/jacoco/jacoco.xml)**  
Archivo utilizado para análisis automático de la cobertura.

📄 **[Informe CSV de JaCoCo](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/jacoco/jacoco.csv)**  
Resumen numérico de los resultados de cobertura obtenidos.

## **🧪 Resultados de las Pruebas Unitarias**
 📁 **[Informes de ejecución (Maven Surefire)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/tree/main/TarifaAerea/target/surefire-reports)**  
**[Archivo HTML](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/surefire-reports/com.tarifa.TarifaAereaTest.txt)** 
<img width="989" height="123" alt="image" src="https://github.com/user-attachments/assets/f1bfcdde-c95e-4f2c-b80f-d7bcc101b847" />
<img width="1600" height="815" alt="image" src="https://github.com/user-attachments/assets/5248e94e-1747-4d96-9490-6a15e335c489" />
<img width="1600" height="822" alt="image" src="https://github.com/user-attachments/assets/1b73124c-12d6-4920-96cd-1502721d7ec3" />


Contiene los informes generados tras la ejecución de las pruebas unitarias, mostrando los tests ejecutados y su resultado.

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
📄 checkstyle.html · pmd.html · cpd.html · spotbugs.html  
Detecta problemas de estilo, duplicación, malas prácticas y errores potenciales que afectan a la mantenibilidad.

[Estructura del proyecto](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/blob/main/TarifaAerea/target/site/plugins.html)  
📄 project-info.html · dependencies.html · plugins.html  
Facilita la comprensión del proyecto, sus dependencias y las herramientas configuradas.

[Documentación y navegación del código](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P2/tree/main/TarifaAerea/target/site/xref-test)  
📁 apidocs/ · testapidocs/ · xref/ · xref-test/  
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

