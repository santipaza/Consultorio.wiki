## Acerca de: 

Programa que sirve para agendar citas de un consultorio relacionando los pacientes y con el doctor 

## Proyecto

 ### Diagrama de Flujo 
 
 ### Descripción de Clases

     - SistemaCitas:
       - Propósito: Clase principal que gestiona la lógica del sistema de citas médicas.
       - Métodos: verificarYCrearArchivos(),cargarDatos()
       - Variables: doctores, pacientes, citas

     - Doctor:
       - Propósito: Representa a un doctor en el sistema.
       - Métodos: getNombre(), getEspecialidad(), getId().
       - Variables: id, nombre, especialidad.

     - Paciente:
       - Propósito: Representa a un paciente.
       - Métodos: getNombre(), getId().
       - Variables: id, nombre.

     -Citas:
       -Proposito: Representan las citas agendadas en el consultorio
       -Variables:  Id, FechaHora, Motivo, Doctor, Paciente

