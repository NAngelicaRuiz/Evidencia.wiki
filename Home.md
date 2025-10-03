# Sistema de Administración de Citas  
Este proyecto es un sistema de administración de citas médicas desarrollado en Java. Permite registrar doctores, pacientes, y citas, gestionar la disponibilidad de doctores, y persistir datos en archivos CSV.  
El sistema incluye autenticación de administrador y está diseñado para ser portátil mediante un FAT JAR generado con Maven.

## Instalación y Configuración  
Requisitos Previos  
Java: JDK 8 o superior instalado.  
Maven: Versión 3.6.0 o superior para compilar el proyecto.  
Git: Para clonar el repositorio.  

## Pasos de Instalación
Clonar el Repositorio  
git clone <URL_DEL_REPOSITORIO>  
cd Evidencia  


## Configurar el Proyecto
El proyecto usa Maven para la gestión de dependencias y compilación. No se requieren dependencias externas, ya que usa la biblioteca estándar de Java.  
Asegúrate de que el archivo .gitignore incluya:db/*.csv  
target/db/*.csv  
target/*.*  
*.class  
.idea/  
*.iml  

Esto evita que los archivos CSV de datos y los compilados se suban al repositorio.


## Compilar el Proyecto
En la raíz del proyecto, ejecuta:mvn clean package  
Esto genera un FAT JAR en target/clinic-system-1.0-jar-with-dependencies.jar.  


## Verificar la Carpeta de Datos
El programa crea automáticamente la carpeta db/ en la raíz del proyecto (Evidencia/db/) con los archivos doctors.csv, patients.csv, y appointments.csv si no existen.  
No es necesario crear estos archivos manualmente.  

## Uso del Programa
Ejecución  
Ejecuta el JAR generado:  
java -jar target/clinic-system-1.0-jar-with-dependencies.jar  

## Autenticación
Ingresa las credenciales del administrador:  
ID: admin  
Contraseña: 1234  

Si las credenciales son incorrectas, el programa pedirá que las ingreses de nuevo.  

### Menú Principal  
Una vez autenticado, se muestra el menú con las siguientes opciones:  
1. Registrar Doctor: Ingresa ID, nombre, y especialidad del doctor. Ejemplo:ID: 1
Nombre: Angie Ruiz
Especialidad: Cardiología  

2. Registrar Paciente: Ingresa ID y nombre del paciente. Ejemplo:ID: 1  
Nombre: Juan Pérez  

3. Crear Cita: Selecciona un paciente y doctor por ID, e ingresa fecha (YYYY-MM-DD), hora (HH:MM), y motivo. Ejemplo:Pacientes disponibles:  
Paciente: Juan Pérez, ID: 1  
ID de paciente: 1  
Doctores disponibles:  
Doctor: Angie Ruiz, ID: 1, Especialidad: Cardiología  
ID de doctor: 1  
Fecha (YYYY-MM-DD): 2025-10-03  
Hora (HH:MM): 10:00  
Motivo: Consulta  

Nota: El programa verifica que el doctor esté disponible (sin citas en la misma fecha y hora).  

4. Visualizar Citas: Selecciona si quieres ver citas por doctor o paciente, luego ingresa el ID correspondiente. Ejemplo:Visualizar por (doctor/paciente):   doctor  
ID de doctor: 1  

Esto muestra todas las citas asociadas, con detalles como ID de cita, fecha, hora, motivo, doctor, y paciente.  

5. Modificar o Cancelar Cita: Ingresa el ID de la cita (mostrado en la opción 4), selecciona modificar (nueva fecha, hora, motivo) o cancelar. Ejemplo para modificar:ID de cita: <uuid>  
Acción (modificar/cancelar): modificar  
Nueva fecha (YYYY-MM-DD): 2025-10-04  
Nueva hora (HH:MM): 11:00  
Nuevo motivo: Revisión  

6. Salir: Guarda todos los datos en los archivos CSV y termina el programa.  

## Notas de Uso
Persistencia: Los datos se guardan automáticamente en db/doctors.csv, db/patients.csv, y db/appointments.csv tras cada operación.  
Errores: El programa maneja excepciones (e.g., formato de fecha inválido, ID duplicado) y muestra mensajes de error sin detenerse.  
Portabilidad: El FAT JAR es autónomo y puede ejecutarse en cualquier sistema con Java 8+.  

## Créditos
Norma Angélica Ruiz Aguilar – Estudiante Tecmilenio responsable del diseño, implementación y documentación del sistema.  

## Herramientas:  
Java (JDK 8) para el desarrollo.  
Maven para la compilación y generación del FAT JAR.  
Git y GitHub para el control de versiones.  

## Licencia
Este proyecto está licenciado bajo la Licencia MIT. Puedes usar, copiar, modificar, y distribuir este software bajo los términos de la licencia.  

MIT License  

Copyright (c) 2025 Norma Angélica Ruiz Aguilar  

Permission is hereby granted, free of charge, to any person obtaining a copy  
of this software and associated documentation files (the "Software"), to deal  
in the Software without restriction, including without limitation the rights  
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell  
copies of the Software, and to permit persons to whom the Software is  
furnished to do so, subject to the following conditions:  

The above copyright notice and this permission notice shall be included in all  
copies or substantial portions of the Software.  

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR  
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,  
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE  
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER  
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,  
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE  
SOFTWARE.
