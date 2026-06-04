Descripción de Clases y Métodos
El sistema fue construido aplicando los pilares de la Programación Orientada a Objetos (Herencia, Polimorfismo, Abstracción y Encapsulamiento):

Paquete interfaces
Identificable: Obliga a las clases a implementar el método getId().
Exportable: Obliga a implementar toCSV() y getEncabezadoCSV() para asegurar que cualquier modelo pueda guardarse en la base de datos.
Paquete modelos
Persona (Abstracta): Clase base que contiene id y nombreCompleto.
Doctor: Hereda de Persona y agrega el atributo especialidad.
Paciente: Hereda de Persona, representa a los clientes del consultorio.
Cita: Relaciona a un Doctor y un Paciente mediante sus IDs. Guarda la fechaHora y el motivo.
Administrador: Contiene credenciales (password) para el login.
Paquete servicios
GestorArchivos<T>: Clase genérica encargada de la persistencia. Valida la existencia de la carpeta db y los archivos, y usa genéricos (<T extends Exportable>) para leer/escribir cualquier modelo.
GestorDoctores y GestorPacientes: Mantienen la lista en memoria de los registros y se comunican con GestorArchivos.
GestorCitas: Además de guardar, implementa la validación de negocio para evitar citas duplicadas en un mismo horario.
ServicioAutenticacion: Valida credenciales contra la base de datos de administradores, generando uno por defecto (admin/1234) si el archivo es nuevo.