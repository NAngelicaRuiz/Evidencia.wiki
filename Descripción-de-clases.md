# Documentación de Clases
Este documento describe las clases del sistema de administración de citas médicas, su propósito, variables, y métodos. El sistema está desarrollado en Java, usa Maven para generar un FAT JAR, y persiste datos en archivos CSV en la carpeta db/.

## Person (Clase Abstracta)
Propósito: Clase base abstracta para representar entidades con ID y nombre (doctores y pacientes). Define atributos y métodos comunes.  

### Variables:  
id (String, private): Identificador único de la persona.  
name (String, private): Nombre completo de la persona.  

### Métodos:
Person(String id, String name): Constructor que inicializa id y name.  
getId(): Retorna el ID.  
getName(): Retorna el nombre.  
displayInfo() (abstracto): Método abstracto que las subclases implementan para mostrar información específica.  
equals(Object o): Compara personas por ID.  
hashCode(): Genera hash basado en el ID.  

## Doctor (Extiende Person)
Propósito: Representa un doctor en el sistema, con especialidad y citas asociadas. Extiende Person para heredar ID y nombre.  

### Variables:
specialty (String, private): Especialidad médica del doctor (e.g., "Cardiología").  
appointments (List, private): Lista de citas asignadas al doctor.  

### Métodos:
Doctor(String id, String name, String specialty): Constructor que inicializa ID, nombre, y especialidad.  
getSpecialty(): Retorna la especialidad.  
addAppointment(Appointment app): Añade una cita a la lista.  
removeAppointment(Appointment app): Elimina una cita de la lista.  
getAppointments(): Retorna una copia de la lista de citas.  
isAvailable(LocalDate date, LocalTime time): Verifica si el doctor está disponible en la fecha y hora (sin citas coincidentes).  
displayInfo(): Muestra ID, nombre, y especialidad.  

## Patient (Extiende Person)
Propósito: Representa un paciente en el sistema, con citas asociadas. Extiende Person para heredar ID y nombre.  

### Variables:
appointments (List, private): Lista de citas del paciente.  

### Métodos:
Patient(String id, String name): Constructor que inicializa ID y nombre.  
addAppointment(Appointment app): Añade una cita a la lista.  
removeAppointment(Appointment app): Elimina una cita de la lista.  
getAppointments(): Retorna una copia de la lista de citas.  
displayInfo(): Muestra ID y nombre.  

## Appointment
Propósito: Representa una cita médica, asociando un doctor, paciente, fecha, hora, y motivo.  

### Variables:
id (String, private): Identificador único de la cita (UUID).  
date (LocalDate, private): Fecha de la cita.  
time (LocalTime, private): Hora de la cita.  
reason (String, private): Motivo de la cita (e.g., "Consulta").  
doctor (Doctor, private): Doctor asignado.  
patient (Patient, private): Paciente asignado.  

### Métodos:
Appointment(LocalDate date, LocalTime time, String reason, Doctor doctor, Patient patient): Constructor que genera un ID único y asigna los datos.  
Appointment(String id, LocalDate date, LocalTime time, String reason, Doctor doctor, Patient patient): Constructor con ID específico (para carga desde CSV).  
getId(): Retorna el ID.  
getDate(), setDate(LocalDate): Acceso y modificación de la fecha.  
getTime(), setTime(LocalTime): Acceso y modificación de la hora.  
getReason(), setReason(String): Acceso y modificación del motivo.  
getDoctor(): Retorna el doctor.  
getPatient(): Retorna el paciente.  
displayDetails(): Muestra todos los detalles de la cita, incluyendo doctor y paciente.  

## Administrator
Propósito: Gestiona la autenticación del administrador para acceder al sistema.  

### Variables:  
id (String, private): ID del administrador.  
password (String, private): Contraseña del administrador.  

### Métodos:
Administrator(String id, String password): Constructor que inicializa ID y contraseña.  
getId(): Retorna el ID.  
authenticate(String inputId, String inputPassword): Verifica si las credenciales ingresadas coinciden.  

## FileManager
Propósito: Maneja la persistencia de datos en archivos CSV (db/doctors.csv, db/patients.csv, db/appointments.csv). Crea la carpeta db/ si no existe.  

### Variables:
DB_DIR (String, static final): Ruta absoluta a la carpeta db/ (basada en user.dir).  
DOCTORS_FILE (String, static final): Ruta a doctors.csv.  
PATIENTS_FILE (String, static final): Ruta a patients.csv.  
APPOINTMENTS_FILE (String, static final): Ruta a appointments.csv.  

### Métodos:
FileManager(): Constructor que crea la carpeta db/ y los archivos CSV si no existen.  
createFileIfNotExists(String filePath): Crea un archivo si no existe.  
saveDoctors(List<Doctor>): Guarda la lista de doctores en doctors.csv.  
loadDoctors(): Carga doctores desde doctors.csv.  
savePatients(List<Patient>): Guarda la lista de pacientes en patients.csv.  
loadPatients(): Carga pacientes desde patients.csv.  
saveAppointments(List<Appointment>, List<Doctor>, List<Patient>): Guarda citas en appointments.csv.  
loadAppointments(List<Doctor>, List<Patient>): Carga citas desde appointments.csv y las asocia con doctores y pacientes.  
findDoctorById(List<Doctor>, String id): Busca un doctor por ID (usado en carga de citas).  
findPatientById(List<Patient>, String id): Busca un paciente por ID (usado en carga de citas).  

## ClinicManager
Propósito: Gestiona la lógica del sistema, incluyendo autenticación, registro de doctores/pacientes, y manejo de citas. Coordina con FileManager para persistencia.  

### Variables:
doctors (List, private): Lista de doctores registrados.  
patients (List, private): Lista de pacientes registrados.  
appointments (List, private): Lista de citas programadas.  
admin (Administrator, private): Administrador para autenticación.  
fileManager (FileManager, private): Instancia para persistencia.  

### Métodos:
ClinicManager(Administrator admin, FileManager fileManager): Constructor que inicializa el administrador y carga datos.  
authenticateAdmin(String id, String password): Verifica credenciales del administrador.  
addDoctor(Doctor doc): Registra un doctor si el ID no existe.  
addPatient(Patient pat): Registra un paciente si el ID no existe.  
scheduleAppointment(Appointment app): Programa una cita si el doctor está disponible.  
cancelAppointment(String appId): Cancela una cita por ID.  
viewAppointmentsByDoctor(String docId): Retorna citas de un doctor por ID.  
viewAppointmentsByPatient(String patId): Retorna citas de un paciente por ID.  
saveData(): Guarda todos los datos (doctores, pacientes, citas) usando FileManager.  
loadData(): Carga todos los datos desde los archivos CSV.  
getDoctors(): Retorna una copia de la lista de doctores.  
getPatients(): Retorna una copia de la lista de pacientes.  
findAppointmentById(String id): Busca una cita por ID.  

## Main
Propósito: Clase principal con el punto de entrada del programa. Implementa el menú interactivo en consola para interactuar con el sistema.  

### Variables:
Ninguna (usa variables locales en el método main).

### Métodos:
main(String[] args): Punto de entrada. Inicializa el administrador (admin/1234), FileManager, y ClinicManager. Muestra un menú con opciones:  
1: Registrar doctor.  
2: Registrar paciente.  
3: Crear cita.  
4: Visualizar citas (por doctor o paciente).  
5: Modificar o cancelar cita.  
6: Salir (guarda datos).  
Maneja entrada del usuario con Scanner, valida datos, y muestra mensajes de error.  

## Diagrama de flujo del programa
<img width="3840" height="3139" alt="Untitled diagram _ Mermaid Chart-2025-09-26-050453" src="https://github.com/user-attachments/assets/e125f08f-3739-4ef6-bbaf-4a117f8efa83" />