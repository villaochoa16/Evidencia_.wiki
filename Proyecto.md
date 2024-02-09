![image](https://github.com/villaochoa16/Evidencia_/assets/157322639/a22d1e6f-926c-4dcd-8ca1-ea224f548458)

Pseudocódigo
// Estructuras de datos
Estructura Doctor:
    idDoctor: Entero
    nombre: Cadena
    especialidad: Cadena

Estructura Paciente:
    idPaciente: Entero
    nombre: Cadena

Estructura Cita:
    idCita: Entero
    fechaHora: FechaYHora
    motivo: Cadena
    idDoctor: Entero
    idPaciente: Entero

Estructura Administrador:
    idAdmin: Entero
    nombreUsuario: Cadena
    contrasena: Cadena

// Funciones para dar de alta
Funcion DarDeAltaDoctor(nombre, especialidad):
    // Generar un identificador único para el doctor
    idDoctor = GenerarIdentificadorUnico()
    
    // Crear una instancia del Doctor con los datos proporcionados
    doctor = Doctor(idDoctor, nombre, especialidad)
    
    // Almacenar el doctor en el sistema
    AlmacenarDoctorEnArchivoCSV(doctor)

Funcion DarDeAltaPaciente(nombre):
    // Generar un identificador único para el paciente
    idPaciente = GenerarIdentificadorUnico()
    
    // Crear una instancia del Paciente con los datos proporcionados
    paciente = Paciente(idPaciente, nombre)
    
    // Almacenar el paciente en el sistema
    AlmacenarPacienteEnArchivoCSV(paciente)

// Función para crear una cita
Funcion CrearCita(fechaHora, motivo, idDoctor, idPaciente):
    // Generar un identificador único para la cita
    idCita = GenerarIdentificadorUnico()
    
    // Crear una instancia de la Cita con los datos proporcionados
    cita = Cita(idCita, fechaHora, motivo, idDoctor, idPaciente)
    
    // Almacenar la cita en el sistema
    AlmacenarCitaEnArchivoCSV(cita)

// Función para relacionar una cita con un doctor y un paciente
Funcion RelacionarCitaConDoctorYpaciente(idCita, idDoctor, idPaciente):
    // Obtener la cita desde el sistema
    cita = ObtenerCitaPorId(idCita)
    
    // Asignar el doctor y el paciente a la cita
    cita.idDoctor = idDoctor
    cita.idPaciente = idPaciente
    
    // Actualizar la cita en el sistema
    ActualizarCitaEnArchivoCSV(cita)

// Función para el control de acceso
Funcion ControlDeAcceso(nombreUsuario, contrasena):
    // Buscar el administrador en el sistema
    admin = ObtenerAdministradorPorNombreUsuario(nombreUsuario)
    
    // Verificar la contraseña
    Si admin != null Y admin.contrasena == contrasena Entonces
        Retornar Verdadero
    Sino
        Retornar Falso

// Funciones de almacenamiento en archivos
Funcion AlmacenarDoctorEnArchivoCSV(doctor):
    // Lógica para guardar el doctor en un archivo CSV

Funcion AlmacenarPacienteEnArchivoCSV(paciente):
    // Lógica para guardar el paciente en un archivo CSV

Funcion AlmacenarCitaEnArchivoCSV(cita):
    // Lógica para guardar la cita en un archivo CSV

Funcion ActualizarCitaEnArchivoCSV(cita):
    // Lógica para actualizar la cita en un archivo CSV

// Funciones de búsqueda
Funcion ObtenerCitaPorId(idCita):
    // Lógica para buscar una cita por su identificador

Funcion ObtenerAdministradorPorNombreUsuario(nombreUsuario):
    // Lógica para buscar un administrador por su nombre de usuario

// Otras funciones
Funcion GenerarIdentificadorUnico():
    // Lógica para generar un identificador único

// Ejemplo de uso
DarDeAltaDoctor("Dr. Ochoa", "Cardiología")
DarDeAltaPaciente("Jose Villanueva")
CrearCita("2024-30-01 10:00", "Revisión general", 1, 1)
RelacionarCitaConDoctorYpaciente(1, 1, 1)
ControlDeAcceso("Dochoa", "qwerty")
