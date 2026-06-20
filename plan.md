**PLAN MAESTRO DE EJECUCIÓN**  
**Sistema de Gestión Clínica y Consultoría Médica**  
**Dirigido al Agente OpenCode (DeepSeek V4 flash)**  
**Versión 2.0 — Documento Integral**  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSPBCj5fFyM6mJHAjAU2QtIq6DIzW7UHAMBfnGt1V8fXEwAAXrsexOEF35f1aEgAAAAASUVORK5CYII=)  
**ÍNDICE GENERAL**  
1. Visión General del Proyecto  
2. Stack Tecnológico y Restricciones  
3. Glosario de Términos  
4. Requisitos Funcionales (RF)  
5. Requisitos No Funcionales (RNF)  
6. Arquitectura del Sistema  
7. Diseño de Base de Datos  
8. Autenticación, Autorización y RBAC  
9. Módulo Administrador — Especificación Técnica  
10. Módulo Recepcionista — Especificación Técnica  
11. Generación de Recibos PDF  
12. Estrategia de Frontend con Livewire  
13. Estrategia de Pruebas con Pest  
14. Manejo de Errores y Logging  
15. Estrategia de Seguridad  
16. Plan de Ejecución por Fases  
17. Definición de Historias de Usuario  
18. Estimación de Entregables por Fase  
19. Criterios de Aceptación  
20. Apéndices  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OMQ2AABAAsSNhYMEBIpD4ArCJDyywEZJWQZeZOaorAAD+4l6rrTq/ngAA8Nr+AEqmA1hl45m5AAAAAElFTkSuQmCC)  
**1. VISIÓN GENERAL DEL PROYECTO**  
**1.1 Objetivo**  
Desarrollar un sistema web funcional para la gestión operativa de una clínica/consultoría médica ficticia. El sistema permitirá el registro y seguimiento de pacientes, la gestión de doctores y sus horarios, el control de ocupación de salas, la generación de recibos y la visualización de estadísticas operativas.  
**1.2 Alcance**  
El alcance incluye:  
- Sistema de autenticación con dos roles diferenciados.  
- Dashboard administrativo con métricas en tiempo real.  
- Gestión completa del ciclo de vida del paciente (registro -> atención -> alta).  
- Control de horarios de doctores con validación de conflictos.  
- Asignación de salas y seguimiento de ubicación del paciente.  
- Generación de recibos/facturas en PDF.  
- Suite de pruebas automatizadas.  
**1.3 Fuera de Alcance (en esta versión)**  
- Pagos en línea o pasarelas de pago.  
- Historia clínica detallada (diagnósticos, tratamientos, recetas).  
- Módulo de inventario o farmacia.  
- Notificaciones por correo electrónico o SMS.  
- API pública para integraciones de terceros.  
- Multi-idioma.  
- Soporte para equipos (Laravel teams).  
- Integración con Laravel Cloud.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OQQmAABRAsSdYxKY/jMFMIZ7ECt5E2BJsmZmt2gMA4C+Otbqr8+sJAACvXQ85QgYXd/O+eQAAAABJRU5ErkJggg==)  
**2. STACK TECNOLÓGICO Y RESTRICCIONES**  
| | | |  
|-|-|-|  
| **Componente** | **Versión / Tecnología** | **Observación** |   
| Framework | Laravel 12.62 | Sin teams, sin Laravel Cloud |   
| Lenguaje | PHP 8.2.12 | Uso obligatorio de strict types |   
| Base de datos | MariaDB 10.4.32 | Sin features exclusivas de MySQL 8.0+ |   
| Reactividad frontend | Livewire 3 | Exclusivamente single-file components |   
| Autenticación | Laravel built-in | Sin Laravel Jetstream/Breeze teams |   
| Testing | Pest PHP | Con pest-plugin-livewire |   
| OS | Linux Debian 13 | Entorno de desarrollo y producción |   
| Herramienta IA | OpenCode | Agente: DeepSeek V4 flash |   
| Boost IA | Laravel Boost | AI Guidelines, Agent Skills, MCP Server |   
| Generación PDF | barryvdh/laravel-dompdf | Para recibos y facturas |   
   
**2.1 Restricciones Técnicas Estrictas**  
1. Todos los componentes Livewire deben usar Heredoc/Nowdoc en el método render(). No se permiten vistas Blade separadas para componentes Livewire.  
2. Todo archivo PHP debe iniciar con declare(strict_types=1);.  
3. Todo código debe ser compatible con MariaDB 10.4.  
4. No se permite el uso de match expressions que no estén cubiertas por casos exhaustivos (usar default siempre que sea posible).  
5. No se permite SQL raw sin usar DB::raw() con bindings parametrizados.  
6. Las claves foráneas deben tener índices y restricciones ON DELETE explícitas.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OQQmAABRAsScYxpg/i2XMYARvRrCCNxG2BFtmZquOAAD4i3Ot7mr/egIAwGvXA22YBcnkstSpAAAAAElFTkSuQmCC)  
**3. GLOSARIO DE TÉRMINOS**  
| | |  
|-|-|  
| **Término** | **Definición** |   
| Paciente | Persona física registrada en el sistema para recibir atención médica. |   
| Doctor | Profesional médico registrado con horario de atención asignado. |   
| Cita | Reservación de un espacio temporal entre un paciente y un doctor. |   
| Sala | Espacio físico dentro de la clínica (sala de espera, consultorio, quirófano). |   
| Recibo | Documento PDF que detalla los servicios prestados y el monto a pagar. |   
| Estado del paciente | Fase actual del paciente: Registrado, En Clínica, Dado de Alta. |   
| Conflicto de horario | Situación donde un cambio de horario de un doctor afecta citas ya agendadas. |   
| Dashboard | Panel de control con métricas agregadas. |   
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OQQmAABRAsSfYxKK/kYXEkyk8WcGbCFuCLTOzVXsAAPzFuVZ3dXw9AQDgtesB/v8F8JQadPwAAAAASUVORK5CYII=)  
**4. REQUISITOS FUNCIONALES (RF)**  
**RF-01: Autenticación y Sesión**  
- **RF-01.1:** El sistema debe permitir el inicio de sesión mediante correo electrónico y contraseña.  
- **RF-01.2:** El sistema debe asignar un rol (admin o receptionist) a cada usuario al momento de su creación (vía seeder o comando Artisan).  
- **RF-01.3:** El sistema debe invalidar la sesión tras 120 minutos de inactividad.  
- **RF-01.4:** El sistema debe registrar el último acceso (last_login_at) de cada usuario.  
- **RF-01.5:** Tras el login exitoso, el usuario debe ser redirigido automáticamente al dashboard correspondiente a su rol.  
**RF-02: Dashboard Administrativo**  
- **RF-02.1:** Mostrar el total de pacientes registrados en el día actual.  
- **RF-02.2:** Mostrar el total de pacientes actualmente en la clínica (estado in_clinic).  
- **RF-02.3:** Mostrar el total de pacientes dados de alta en el día actual.  
- **RF-02.4:** Mostrar una tabla con los doctores activos y el número de citas pendientes para cada uno.  
- **RF-02.5:** Mostrar un resumen de ocupación de salas (salas ocupadas vs. salas disponibles).  
- **RF-02.6:** Todos los datos del dashboard deben actualizarse mediante Livewire polling cada 60 segundos o bajo demanda mediante botón de refresco.  
**RF-03: Gestión de Doctores**  
- **RF-03.1:** El administrador puede crear, editar y desactivar doctores.  
- **RF-03.2:** Cada doctor debe tener: nombre completo, especialidad, horario de inicio y horario de fin.  
- **RF-03.3:** Al editar el horario de un doctor, el sistema debe verificar que no existan citas futuras activas (estado pending o in_progress) que caigan fuera del nuevo rango horario.  
- **RF-03.4:** Si existen citas conflictivas, el sistema debe mostrar un mensaje de error claro con la cantidad de citas afectadas y no permitir el cambio.  
- **RF-03.5:** Un doctor puede ser desactivado lógicamente (is_active = false) sin eliminar sus registros históricos.  
**RF-04: Registro y Gestión de Pacientes**  
- **RF-04.1:** La recepcionista puede crear un nuevo paciente con los campos: nombre, apellido, número de identificación (DNI/cédula), teléfono, fecha de nacimiento y dirección.  
- **RF-04.2:** El número de identificación debe ser único en el sistema.  
- **RF-04.3:** La recepcionista puede buscar pacientes por nombre o número de identificación.  
- **RF-04.4:** La búsqueda debe soportar coincidencias parciales (LIKE) en nombre y apellido.  
- **RF-04.5:** La recepcionista puede cambiar el estado de un paciente de registered a in_clinic y de in_clinic a discharged.  
- **RF-04.6:** Al cambiar a in_clinic, se debe asignar obligatoriamente una sala.  
- **RF-04.7:** Al cambiar a discharged, se debe liberar la sala asignada.  
**RF-05: Gestión de Salas**  
- **RF-05.1:** El sistema debe tener un catálogo predefinido de salas (configurable vía seeder).  
- **RF-05.2:** Cada sala tiene: nombre, tipo (espera, consulta, procedimientos) y capacidad.  
- **RF-05.3:** La recepcionista puede ver en tiempo real qué salas están ocupadas y cuáles están disponibles.  
- **RF-05.4:** Una sala no puede ser asignada a más pacientes simultáneamente de los que permite su capacidad.  
**RF-06: Asignación de Citas**  
- **RF-06.1:** El administrador puede crear una cita asignando un paciente, un doctor, fecha y hora.  
- **RF-06.2:** La hora de la cita debe estar dentro del rango horario del doctor asignado.  
- **RF-06.3:** No se permite crear dos citas para el mismo doctor en la misma franja de 30 minutos.  
- **RF-06.4:** El estado de la cita evoluciona: pending -> in_progress -> completed o cancelled.  
**RF-07: Generación de Recibos**  
- **RF-07.1:** Al dar de alta a un paciente, el sistema debe permitir generar un recibo.  
- **RF-07.2:** El recibo debe incluir: datos de la clínica, datos del paciente, fecha, concepto, monto total, número de recibo único.  
- **RF-07.3:** El recibo debe generarse en formato PDF descargable.  
- **RF-07.4:** El número de recibo debe ser secuencial y único (formato: REC-YYYYMMDD-XXXX).  
- **RF-07.5:** La recepcionista puede reimprimir recibos ya generados.  
**RF-08: Visualización Doctor-Paciente**  
- **RF-08.1:** El administrador puede ver una lista de todos los pacientes en estado in_clinic con su doctor asignado actual.  
- **RF-08.2:** El administrador puede ver el historial completo de citas de un paciente específico.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OQQmAABRAsSd49m4v6wg/pwmMYQVvImwJtszMXp0BAPAX91pt1fH1BACA164Hoq8EQMMPmF8AAAAASUVORK5CYII=)  
**5. REQUISITOS NO FUNCIONALES (RNF)**  
**RNF-01: Seguridad**  
- Todas las rutas deben estar protegidas por middleware de autenticación (auth).  
- Las rutas administrativas deben tener middleware adicional de autorización por rol.  
- Los componentes Livewire deben validar autorización en el método mount() o mediante atributos #[Layout] combinados con middleware.  
- Todas las contraseñas deben ser hasheadas con el algoritmo por defecto de Laravel (bcrypt/argon2id).  
- Protección CSRF en todos los formularios (automático en Livewire).  
- Validación XSS: todo output en Blade/Livewire debe usar {{ }} (escaped) salvo casos explícitamente justificados.  
**RNF-02: Rendimiento**  
- El dashboard no debe realizar más de 5 queries por carga inicial.  
- Uso de EXPLAIN para verificar índices en queries con WHERE en status, created_at, doctor_id.  
- Tablas con más de 10,000 registros esperados (patients, appointments) deben tener índices compuestos.  
- Tiempo de respuesta objetivo: < 500ms para páginas estándar, < 1s para el dashboard.  
**RNF-03: Disponibilidad y Resiliencia**  
- El sistema debe manejar excepciones de base de datos con mensajes de usuario amigables, nunca exponiendo stack traces en producción.  
- Uso de transacciones de base de datos (DB::transaction) para operaciones que modifiquen más de una tabla.  
- Implementación de rate limiting en el login (máximo 5 intentos por minuto).  
**RNF-04: Usabilidad**  
- Interfaz responsiva (funcional en pantallas de escritorio y tablets).  
- Mensajes flash de éxito/error tras cada operación CRUD.  
- Confirmación antes de acciones destructivas (eliminar, cambiar estado a alta).  
**RNF-05: Mantenibilidad**  
- Código documentado con PHPDoc en métodos públicos.  
- Naming conventions estrictas: modelos en singular PascalCase, tablas en plural snake_case, componentes Livewire en PascalCase.  
- Separación clara de responsabilidades: componentes Livewire para UI y lógica ligera, Services para lógica de negocio compleja, Repositories si la complejidad lo justifica.  
**RNF-06: Testing**  
- Cobertura mínima: 80% de las rutas críticas.  
- Cada RF debe tener al menos un test de feature que valide el happy path y un test que valide el caso de error principal.  
- Los tests deben ser independientes entre sí (cada test limpia su estado).  
- Uso de RefreshDatabase trait en todos los tests de feature.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OQQmAABRAsSdYxZ4/mJjEsxE8W8GbCFuCLTOzVXsAAPzFuVZ3dXw9AQDgtesBxPEF3bv7x0IAAAAASUVORK5CYII=)  
**6. ARQUITECTURA DEL SISTEMA**  
**6.1 Patrón General**  
El sistema sigue el patrón MVC enriquecido de Laravel, donde:  
- **Modelos (Eloquent):** Representación de las entidades de base de datos.  
- **Componentes Livewire:** Actúan como controladores reactivos y vistas (single-file).  
- **Servicios (Services):** Clases dedicadas a lógica de negocio compleja (validación de horarios, generación de recibos).  
- **Policies:** Autorización por modelo.  
- **Enums:** Estados y roles tipados.  
- **Form Requests:** Validación de entrada (usados en acciones Livewire o rutas tradicionales).  
**6.2 Estructura de Directorios Extendida**  
app/  
 ├── Console/  
 │   └── Commands/  
 │       └── CreateAdminUser.php  
 ├── Enums/  
 │   ├── PatientStatus.php  
 │   ├── AppointmentStatus.php  
 │   ├── UserRole.php  
 │   └── RoomType.php  
 ├── Exceptions/  
 │   └── ScheduleConflictException.php  
 ├── Http/  
 │   ├── Middleware/  
 │   │   └── EnsureUserRole.php  
 │   └── Controllers/  
 │       └── Auth/  
 │           └── LoginController.php  
 ├── Livewire/  
 │   ├── Admin/  
 │   │   ├── DashboardStats.php  
 │   │   ├── DoctorManager.php  
 │   │   ├── DoctorScheduleEditor.php  
 │   │   ├── PatientDoctorView.php  
 │   │   └── RoomOccupancy.php  
 │   ├── Receptionist/  
 │   │   ├── PatientRegistration.php  
 │   │   ├── PatientSearch.php  
 │   │   ├── PatientStatusManager.php  
 │   │   ├── RoomAssignment.php  
 │   │   └── ReceiptGenerator.php  
 │   └── Shared/  
 │       └── FlashMessage.php  
 ├── Models/  
 │   ├── User.php  
 │   ├── Doctor.php  
 │   ├── Patient.php  
 │   ├── Appointment.php  
 │   ├── Room.php  
 │   └── Receipt.php  
 ├── Policies/  
 │   ├── DoctorPolicy.php  
 │   ├── PatientPolicy.php  
 │   └── ReceiptPolicy.php  
 ├── Services/  
 │   ├── DoctorScheduleService.php  
 │   ├── PatientFlowService.php  
 │   └── ReceiptGenerationService.php  
 └── Providers/  
     └── AppServiceProvider.php  
   
 database/  
 ├── migrations/  
 ├── factories/  
 └── seeders/  
     ├── DatabaseSeeder.php  
     ├── UserSeeder.php  
     ├── RoomSeeder.php  
     └── DoctorSeeder.php  
   
 resources/  
 └── views/  
     ├── layouts/  
     │   └── app.blade.php  
     ├── components/  
     │   ├── nav-bar.blade.php  
     │   └── sidebar.blade.php  
     └── receipts/  
         └── template.blade.php  (Para DomPDF, no es Livewire)  
   
 routes/  
 └── web.php  
   
 tests/  
 ├── Feature/  
 │   ├── Auth/  
 │   │   └── LoginTest.php  
 │   ├── Admin/  
 │   │   ├── DashboardAccessTest.php  
 │   │   ├── DoctorScheduleTest.php  
 │   │   └── PatientDoctorViewTest.php  
 │   └── Receptionist/  
 │       ├── PatientRegistrationTest.php  
 │       ├── PatientStatusTest.php  
 │       └── ReceiptGenerationTest.php  
 └── Unit/  
     ├── Services/  
     │   ├── DoctorScheduleServiceTest.php  
     │   └── PatientFlowServiceTest.php  
     └── Enums/  
         └── PatientStatusTest.php  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OQQmAABRAsSeYxKS/kJkED6bwYAVvImwJtszMVu0BAPAXx1rd1fn1BACA164HHDwF+DpPyKwAAAAASUVORK5CYII=)  
**7. DISEÑO DE BASE DE DATOS**  
**7.1 Diagrama Entidad-Relación (Descripción Textual)**  
users (1) ──── (0..N) receipts (generados por)  
 doctors (1) ──── (0..N) appointments  
 patients (1) ──── (0..N) appointments  
 patients (1) ──── (0..N) receipts  
 rooms (1) ──── (0..N) patients (asignación temporal)  
   
**7.2 Migraciones Detalladas**  
***7.2.1 Tabla: users (modificación de la migración por defecto)***  
// database/migrations/2024_01_01_000001_add_role_to_users_table.php  
 <?php  
   
 declare(strict_types=1);  
   
 use Illuminate\Database\Migrations\Migration;  
 use Illuminate\Database\Schema\Blueprint;  
 use Illuminate\Support\Facades\Schema;  
   
 return new class extends Migration  
 {  
     public function up(): void  
     {  
         Schema::table('users', function (Blueprint $table) {  
             $table->enum('role', ['admin', 'receptionist'])->default('receptionist')->after('password');  
             $table->timestamp('last_login_at')->nullable()->after('role');  
         });  
     }  
   
     public function down(): void  
     {  
         Schema::table('users', function (Blueprint $table) {  
             $table->dropColumn(['role', 'last_login_at']);  
         });  
     }  
 };  
   
***7.2.2 Tabla: doctors***  
// database/migrations/2024_01_01_000002_create_doctors_table.php  
 <?php  
   
 declare(strict_types=1);  
   
 use Illuminate\Database\Migrations\Migration;  
 use Illuminate\Database\Schema\Blueprint;  
 use Illuminate\Support\Facades\Schema;  
   
 return new class extends Migration  
 {  
     public function up(): void  
     {  
         Schema::create('doctors', function (Blueprint $table) {  
             $table->id();  
             $table->string('first_name', 100);  
             $table->string('last_name', 100);  
             $table->string('specialty', 150);  
             $table->time('schedule_start')->nullable();  
             $table->time('schedule_end')->nullable();  
             $table->boolean('is_active')->default(true);  
             $table->timestamps();  
             $table->softDeletes();  
   
             $table->index('is_active');  
         });  
     }  
   
     public function down(): void  
     {  
         Schema::dropIfExists('doctors');  
     }  
 };  
   
***7.2.3 Tabla: rooms***  
// database/migrations/2024_01_01_000003_create_rooms_table.php  
 <?php  
   
 declare(strict_types=1);  
   
 use Illuminate\Database\Migrations\Migration;  
 use Illuminate\Database\Schema\Blueprint;  
 use Illuminate\Support\Facades\Schema;  
   
 return new class extends Migration  
 {  
    public function up(): void  
     {  
         Schema::create('rooms', function (Blueprint $table) {  
             $table->id();  
             $table->string('name', 50)->unique();  
             $table->enum('type', ['waiting', 'consultation', 'procedure']);  
             $table->unsignedTinyInteger('capacity')->default(1);  
             $table->boolean('is_active')->default(true);  
             $table->timestamps();  
         });  
     }  
   
     public function down(): void  
     {  
         Schema::dropIfExists('rooms');  
     }  
 };  
   
***7.2.4 Tabla: patients***  
// database/migrations/2024_01_01_000004_create_patients_table.php  
 <?php  
   
 declare(strict_types=1);  
   
 use Illuminate\Database\Migrations\Migration;  
 use Illuminate\Database\Schema\Blueprint;  
 use Illuminate\Support\Facades\Schema;  
   
 return new class extends Migration  
 {  
     public function up(): void  
     {  
         Schema::create('patients', function (Blueprint $table) {  
             $table->id();  
             $table->string('first_name', 100);  
             $table->string('last_name', 100);  
             $table->string('id_number', 20)->unique();  
             $table->string('phone', 20)->nullable();  
             $table->date('birth_date')->nullable();  
             $table->string('address', 255)->nullable();  
             $table->enum('status', ['registered', 'in_clinic', 'discharged'])->default('registered');  
             $table->foreignId('room_id')->nullable()->constrained('rooms')->nullOnDelete();  
             $table->foreignId('admitted_by')->nullable()->constrained('users')->nullOnDelete();  
             $table->timestamp('admitted_at')->nullable();  
             $table->timestamp('discharged_at')->nullable();  
             $table->timestamps();  
   
             $table->index('status');  
             $table->index('created_at');  
             $table->index(['status', 'room_id']);  
         });  
     }  
   
     public function down(): void  
     {  
         Schema::dropIfExists('patients');  
     }  
 };  
   
***7.2.5 Tabla: appointments***  
// database/migrations/2024_01_01_000005_create_appointments_table.php  
 <?php  
   
 declare(strict_types=1);  
   
 use Illuminate\Database\Migrations\Migration;  
 use Illuminate\Database\Schema\Blueprint;  
 use Illuminate\Support\Facades\Schema;  
   
 return new class extends Migration  
 {  
     public function up(): void  
     {  
         Schema::create('appointments', function (Blueprint $table) {  
             $table->id();  
             $table->foreignId('patient_id')->constrained('patients')->cascadeOnDelete();  
             $table->foreignId('doctor_id')->constrained('doctors')->cascadeOnDelete();  
             $table->dateTime('scheduled_at');  
             $table->unsignedTinyInteger('duration_minutes')->default(30);  
             $table->enum('status', ['pending', 'in_progress', 'completed', 'cancelled'])->default('pending');  
             $table->text('notes')->nullable();  
             $table->timestamps();  
   
             $table->index(['doctor_id', 'scheduled_at']);  
             $table->index(['patient_id', 'status']);  
             $table->index('status');  
         });  
     }  
   
     public function down(): void  
     {  
         Schema::dropIfExists('appointments');  
     }  
 };  
   
***7.2.6 Tabla: receipts***  
// database/migrations/2024_01_01_000006_create_receipts_table.php  
 <?php  
   
 declare(strict_types=1);  
   
 use Illuminate\Database\Migrations\Migration;  
 use Illuminate\Database\Schema\Blueprint;  
 use Illuminate\Support\Facades\Schema;  
   
 return new class extends Migration  
 {  
     public function up(): void  
     {  
         Schema::create('receipts', function (Blueprint $table) {  
             $table->id();  
             $table->string('receipt_number', 20)->unique();  
             $table->foreignId('patient_id')->constrained('patients')->cascadeOnDelete();  
             $table->foreignId('issued_by')->constrained('users')->cascadeOnDelete();  
             $table->decimal('amount', 10, 2);  
             $table->text('concept')->nullable();  
             $table->string('pdf_path', 255)->nullable();  
             $table->timestamp('issued_at');  
             $table->timestamps();  
   
             $table->index('patient_id');  
             $table->index('issued_at');  
         });  
     }  
   
     public function down(): void  
     {  
         Schema::dropIfExists('receipts');  
     }  
 };  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OQQmAABRAsScYxpg/h5VMYARvRrCCNxG2BFtmZquOAAD4i3Ot7mr/egIAwGvXA224BcUMk6pDAAAAAElFTkSuQmCC)  
**8. AUTENTICACIÓN, AUTORIZACIÓN Y RBAC**  
**8.1 Enum de Roles**  
// app/Enums/UserRole.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Enums;  
   
 enum UserRole: string  
 {  
     case ADMIN = 'admin';  
     case RECEPTIONIST = 'receptionist';  
   
     public function label(): string  
     {  
         return match($this) {  
             self::ADMIN => 'Administrador',  
             self::RECEPTIONIST => 'Recepcionista',  
         };  
     }  
   
     public function isAdmin(): bool  
     {  
         return $this === self::ADMIN;  
     }  
 }  
   
**8.2 Middleware de Rol**  
// app/Http/Middleware/EnsureUserRole.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Http\Middleware;  
   
 use Closure;  
 use Illuminate\Http\Request;  
 use Symfony\Component\HttpFoundation\Response;  
   
 class EnsureUserRole  
 {  
     public function handle(Request $request, Closure $next, string ...$roles): Response  
     {  
         $user = $request->user();  
   
         if (!$user || !in_array($user->role, $roles, true)) {  
             abort(403, 'No tiene permisos para acceder a este recurso.');  
         }  
   
         return $next($request);  
     }  
 }  
   
**8.3 Registro del Middleware**  
// En bootstrap/app.php (Laravel 12)  
 use App\Http\Middleware\EnsureUserRole;  
   
 ->withMiddleware(function (Middleware $middleware) {  
     $middleware->alias([  
         'role' => EnsureUserRole::class,  
     ]);  
 })  
   
**8.4 Definición de Rutas**  
// routes/web.php  
 <?php  
   
 declare(strict_types=1);  
   
 use Illuminate\Support\Facades\Route;  
 use App\Livewire\Admin\DashboardStats;  
 use App\Livewire\Admin\DoctorManager;  
 use App\Livewire\Admin\DoctorScheduleEditor;  
 use App\Livewire\Admin\PatientDoctorView;  
 use App\Livewire\Admin\RoomOccupancy;  
 use App\Livewire\Receptionist\PatientRegistration;  
 use App\Livewire\Receptionist\PatientSearch;  
 use App\Livewire\Receptionist\PatientStatusManager;  
 use App\Livewire\Receptionist\ReceiptGenerator;  
   
 Route::middleware('auth')->group(function () {  
   
     // --- Rutas de Administrador ---  
     Route::middleware('role:admin')->prefix('admin')->name('admin.')->group(function () {  
         Route::get('/dashboard', DashboardStats::class)->name('dashboard');  
         Route::get('/doctors', DoctorManager::class)->name('doctors');  
         Route::get('/doctors/{doctor}/schedule', DoctorScheduleEditor::class)->name('doctors.schedule');  
         Route::get('/patients-doctors', PatientDoctorView::class)->name('patients-doctors');  
         Route::get('/rooms', RoomOccupancy::class)->name('rooms');  
     });  
   
     // --- Rutas de Recepcionista ---  
     Route::middleware('role:receptionist')->prefix('reception')->name('reception.')->group(function () {  
         Route::get('/patients/register', PatientRegistration::class)->name('patients.register');  
         Route::get('/patients/search', PatientSearch::class)->name('patients.search');  
         Route::get('/patients/{patient}/status', PatientStatusManager::class)->name('patients.status');  
         Route::get('/receipts', ReceiptGenerator::class)->name('receipts');  
     });  
   
     // --- Ruta raíz: redirigir según rol ---  
     Route::get('/', function () {  
         if (auth()->user()->role === 'admin') {  
             return redirect()->route('admin.dashboard');  
         }  
         return redirect()->route('reception.patients.search');  
     })->name('home');  
 });  
   
 require __DIR__.'/auth.php';  
   
**8.5 Modelo User con Cast de Enum**  
// app/Models/User.php (fragmento relevante)  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Models;  
   
 use App\Enums\UserRole;  
 use Illuminate\Foundation\Auth\User as Authenticatable;  
 use Illuminate\Notifications\Notifiable;  
   
 class User extends Authenticatable  
 {  
     use Notifiable;  
   
     protected $fillable = [  
         'name',  
         'email',  
         'password',  
         'role',  
         'last_login_at',  
     ];  
   
     protected $hidden = [  
         'password',  
         'remember_token',  
     ];  
   
     protected function casts(): array  
     {  
         return [  
             'email_verified_at' => 'datetime',  
             'password' => 'hashed',  
             'role' => UserRole::class,  
             'last_login_at' => 'datetime',  
         ];  
     }  
   
     public function isAdmin(): bool  
     {  
         return $this->role === UserRole::ADMIN;  
     }  
   
     public function isReceptionist(): bool  
     {  
         return $this->role === UserRole::RECEPTIONIST;  
     }  
 }  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OQQmAABRAsad4EEtY9QcxnUms4E2ELcGWmTmrKwAA/uLeqrU6vp4AAPDa/gDzXgM37EF77AAAAABJRU5ErkJggg==)  
**9. MÓDULO ADMINISTRADOR — ESPECIFICACIÓN TÉCNICA**  
**9.1 Componente: DoctorScheduleEditor**  
Este es uno de los componentes más críticos. Implementa la regla de negocio de que un cambio de horario no debe afectar citas existentes.  
// app/Livewire/Admin/DoctorScheduleEditor.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Livewire\Admin;  
   
 use App\Models\Doctor;  
 use App\Services\DoctorScheduleService;  
 use App\Exceptions\ScheduleConflictException;  
 use Livewire\Component;  
   
 class DoctorScheduleEditor extends Component  
 {  
     public Doctor $doctor;  
     public string $scheduleStart = '';  
     public string $scheduleEnd = '';  
     public string $errorMessage = '';  
     public string $successMessage = '';  
   
     public function mount(Doctor $doctor): void  
     {  
         $this->authorize('update', $doctor);  
         $this->doctor = $doctor;  
         $this->scheduleStart = $doctor->schedule_start ?? '08:00';  
        $this->scheduleEnd = $doctor->schedule_end ?? '17:00';  
     }  
   
     public function updateSchedule(DoctorScheduleService $service): void  
     {  
         $this->reset(['errorMessage', 'successMessage']);  
   
         $this->validate([  
             'scheduleStart' => ['required', 'date_format:H:i'],  
             'scheduleEnd' => ['required', 'date_format:H:i', 'after:scheduleStart'],  
         ]);  
   
         try {  
             $service->updateSchedule($this->doctor, $this->scheduleStart, $this->scheduleEnd);  
             $this->successMessage = 'Horario actualizado correctamente.';  
         } catch (ScheduleConflictException $e) {  
             $this->errorMessage = $e->getMessage();  
         }  
     }  
   
     public function render()  
     {  
         return <<<'HTML'  
         <div class="max-w-2xl mx-auto p-6">  
             <h2 class="text-2xl font-bold mb-6">  
                 Editar Horario: Dr(a). {{ $doctor->first_name }} {{ $doctor->last_name }}  
             </h2>  
   
             @if($errorMessage)  
                 <div class="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded mb-4">  
                     {{ $errorMessage }}  
                 </div>  
             @endif  
   
             @if($successMessage)  
                 <div class="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded mb-4">  
                     {{ $successMessage }}  
                 </div>  
             @endif  
   
             <form wire:submit="updateSchedule" class="space-y-4">  
                 <div>  
                     <label class="block text-sm font-medium text-gray-700">Hora de Inicio</label>  
                     <input type="time" wire:model="scheduleStart"  
                         class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500">  
                     @error('scheduleStart') <span class="text-red-500 text-sm">{{ $message }}</span> @enderror  
                 </div>  
   
                 <div>  
                     <label class="block text-sm font-medium text-gray-700">Hora de Fin</label>  
                     <input type="time" wire:model="scheduleEnd"  
                         class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500">  
                     @error('scheduleEnd') <span class="text-red-500 text-sm">{{ $message }}</span> @enderror  
                 </div>  
   
                 <button type="submit"  
                     class="bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"  
                     wire:loading.attr="disabled">  
                     <span wire:loading.remove>Guardar Horario</span>  
                     <span wire:loading>Guardando...</span>  
                 </button>  
             </form>  
         </div>  
         HTML;  
     }  
 }  
   
**9.2 Servicio: DoctorScheduleService (versión ampliada)**  
// app/Services/DoctorScheduleService.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Services;  
   
 use App\Models\Doctor;  
 use App\Models\Appointment;  
 use App\Exceptions\ScheduleConflictException;  
 use Carbon\Carbon;  
 use Illuminate\Support\Facades\DB;  
   
 class DoctorScheduleService  
 {  
     /**  
      * Actualiza el horario de un doctor validando que no existan  
      * citas futuras activas fuera del nuevo rango.  
      */  
     public function updateSchedule(Doctor $doctor, string $newStart, string $newEnd): void  
     {  
         $conflictingCount = Appointment::where('doctor_id', $doctor->id)  
             ->whereIn('status', ['pending', 'in_progress'])  
             ->where('scheduled_at', '>=', Carbon::now())  
             ->where(function ($query) use ($newStart, $newEnd) {  
                 $query->whereRaw('TIME(scheduled_at) < ?', [$newStart])  
                       ->orWhereRaw('TIME(scheduled_at) > ?', [$newEnd]);  
             })->count();  
   
         if ($conflictingCount > 0) {  
             throw new ScheduleConflictException(  
                 "No se puede modificar el horario. Existen {$conflictingCount} cita(s) futuras activas que caerían fuera del nuevo rango horario ({$newStart} - {$newEnd})."  
             );  
         }  
   
         DB::transaction(function () use ($doctor, $newStart, $newEnd) {  
             $doctor->schedule_start = $newStart;  
             $doctor->schedule_end = $newEnd;  
             $doctor->save();  
         });  
     }  
 }  
   
**9.3 Excepción Personalizada**  
// app/Exceptions/ScheduleConflictException.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Exceptions;  
   
 use RuntimeException;  
   
 class ScheduleConflictException extends RuntimeException  
 {  
 }  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OMQ2AABAAsSNBACPiUML0NpGACyywEZJWQZeZ2aszAAD+4l6rrTq+ngAA8Nr1AL/SBEZwuCSwAAAAAElFTkSuQmCC)  
**10. MÓDULO RECEPCIONISTA — ESPECIFICACIÓN TÉCNICA**  
**10.1 Componente: PatientRegistration**  
// app/Livewire/Receptionist/PatientRegistration.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Livewire\Receptionist;  
   
 use App\Models\Patient;  
 use App\Enums\PatientStatus;  
 use Livewire\Component;  
 use Illuminate\Validation\Rule;  
   
 class PatientRegistration extends Component  
 {  
     public string $firstName = '';  
     public string $lastName = '';  
     public string $idNumber = '';  
     public string $phone = '';  
     public string $birthDate = '';  
     public string $address = '';  
     public string $successMessage = '';  
   
     protected function rules(): array  
     {  
         return [  
             'firstName' => ['required', 'string', 'max:100'],  
             'lastName' => ['required', 'string', 'max:100'],  
             'idNumber' => ['required', 'string', 'max:20', Rule::unique('patients', 'id_number')],  
             'phone' => ['nullable', 'string', 'max:20'],  
             'birthDate' => ['nullable', 'date', 'before:today'],  
             'address' => ['nullable', 'string', 'max:255'],  
         ];  
     }  
   
     public function register(): void  
     {  
         $this->reset('successMessage');  
         $validated = $this->validate();  
   
         Patient::create([  
             'first_name' => $validated['firstName'],  
             'last_name' => $validated['lastName'],  
             'id_number' => $validated['idNumber'],  
             'phone' => $validated['phone'] ?: null,  
             'birth_date' => $validated['birthDate'] ?: null,  
             'address' => $validated['address'] ?: null,  
             'status' => PatientStatus::REGISTERED,  
             'admitted_by' => auth()->id(),  
         ]);  
   
         $this->reset(['firstName', 'lastName', 'idNumber', 'phone', 'birthDate', 'address']);  
         $this->successMessage = 'Paciente registrado exitosamente.';  
     }  
   
    public function render()  
     {  
         return <<<'HTML'  
         <div class="max-w-3xl mx-auto p-6">  
             <h2 class="text-2xl font-bold mb-6">Registro de Nuevo Paciente</h2>  
   
             @if($successMessage)  
                 <div class="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded mb-4">  
                     {{ $successMessage }}  
                 </div>  
             @endif  
   
             <form wire:submit="register" class="space-y-4">  
                 <div class="grid grid-cols-1 md:grid-cols-2 gap-4">  
                     <div>  
                         <label class="block text-sm font-medium text-gray-700">Nombre *</label>  
                         <input type="text" wire:model="firstName"  
                             class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">  
                         @error('firstName') <span class="text-red-500 text-sm">{{ $message }}</span> @enderror  
                     </div>  
                     <div>  
                         <label class="block text-sm font-medium text-gray-700">Apellido *</label>  
                         <input type="text" wire:model="lastName"  
                             class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">  
                         @error('lastName') <span class="text-red-500 text-sm">{{ $message }}</span> @enderror  
                     </div>  
                 </div>  
   
                 <div class="grid grid-cols-1 md:grid-cols-2 gap-4">  
                     <div>  
                         <label class="block text-sm font-medium text-gray-700">No. Identificación *</label>  
                         <input type="text" wire:model="idNumber"  
                             class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">  
                         @error('idNumber') <span class="text-red-500 text-sm">{{ $message }}</span> @enderror  
                     </div>  
                     <div>  
                         <label class="block text-sm font-medium text-gray-700">Teléfono</label>  
                         <input type="text" wire:model="phone"  
                             class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">  
                     </div>  
                 </div>  
   
                 <div class="grid grid-cols-1 md:grid-cols-2 gap-4">  
                     <div>  
                         <label class="block text-sm font-medium text-gray-700">Fecha de Nacimiento</label>  
                         <input type="date" wire:model="birthDate"  
                             class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">  
                     </div>  
                     <div>  
                         <label class="block text-sm font-medium text-gray-700">Dirección</label>  
                         <input type="text" wire:model="address"  
                             class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">  
                     </div>  
                 </div>  
   
                 <button type="submit"  
                     class="bg-blue-600 text-white px-6 py-2 rounded-md hover:bg-blue-700"  
                     wire:loading.attr="disabled">  
                     <span wire:loading.remove>Registrar Paciente</span>  
                     <span wire:loading>Registrando...</span>  
                 </button>  
             </form>  
         </div>  
         HTML;  
     }  
 }  
   
**10.2 Componente: PatientStatusManager**  
// app/Livewire/Receptionist/PatientStatusManager.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Livewire\Receptionist;  
   
 use App\Models\Patient;  
 use App\Models\Room;  
 use App\Enums\PatientStatus;  
 use App\Services\PatientFlowService;  
 use Livewire\Component;  
   
 class PatientStatusManager extends Component  
 {  
     public Patient $patient;  
     public ?int $selectedRoomId = null;  
     public string $errorMessage = '';  
     public string $successMessage = '';  
   
     public function mount(Patient $patient): void  
     {  
         $this->patient = $patient;  
     }  
   
     public function admitToClinic(PatientFlowService $service): void  
     {  
         $this->reset(['errorMessage', 'successMessage']);  
   
         if (!$this->selectedRoomId) {  
             $this->errorMessage = 'Debe seleccionar una sala antes de admitir al paciente.';  
             return;  
         }  
   
         try {  
             $service->admitPatient($this->patient, $this->selectedRoomId);  
             $this->patient->refresh();  
             $this->successMessage = 'Paciente admitido en la clínica.';  
         } catch (\InvalidArgumentException $e) {  
             $this->errorMessage = $e->getMessage();  
         }  
     }  
   
     public function dischargePatient(PatientFlowService $service): void  
     {  
         $this->reset(['errorMessage', 'successMessage']);  
   
         try {  
             $service->dischargePatient($this->patient);  
             $this->patient->refresh();  
             $this->successMessage = 'Paciente dado de alta.';  
         } catch (\InvalidArgumentException $e) {  
             $this->errorMessage = $e->getMessage();  
         }  
     }  
   
     public function render()  
     {  
         $availableRooms = Room::where('is_active', true)  
             ->where('type', '!=', 'waiting')  
             ->get();  
   
         return <<<'HTML'  
         <div class="max-w-2xl mx-auto p-6">  
             <h2 class="text-2xl font-bold mb-2">  
                 {{ $patient->first_name }} {{ $patient->last_name }}  
             </h2>  
             <p class="text-gray-500 mb-6">ID: {{ $patient->id_number }} | Estado: {{ $patient->status->label() }}</p>  
   
             @if($errorMessage)  
                 <div class="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded mb-4">{{ $errorMessage }}</div>  
             @endif  
             @if($successMessage)  
                 <div class="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded mb-4">{{ $successMessage }}</div>  
             @endif  
   
             @if($patient->status->value === 'registered')  
                 <div class="space-y-4">  
                     <label class="block text-sm font-medium text-gray-700">Asignar Sala</label>  
                     <select wire:model="selectedRoomId" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">  
                         <option value="">-- Seleccione una sala --</option>  
                         @foreach($availableRooms as $room)  
                             <option value="{{ $room->id }}">{{ $room->name }} ({{ $room->type }})</option>  
                         @endforeach  
                     </select>  
                     <button wire:click="admitToClinic" class="bg-yellow-500 text-white px-4 py-2 rounded-md hover:bg-yellow-600">  
                         Admitir en Clínica  
                     </button>  
                 </div>  
             @endif  
   
             @if($patient->status->value === 'in_clinic')  
                 <div class="bg-blue-50 p-4 rounded-lg mb-4">  
                     <p><strong>Sala asignada:</strong> {{ $patient->room?->name ?? 'Sin sala' }}</p>  
                     <p><strong>Admitido a las:</strong> {{ $patient->admitted_at?->format('d/m/Y H:i') ?? 'N/A' }}</p>  
                 </div>  
                 <button wire:click="dischargePatient"  
                     wire:confirm="¿Está seguro de dar de alta a este paciente? Se liberará su sala."  
                     class="bg-green-600 text-white px-4 py-2 rounded-md hover:bg-green-700">  
                     Dar de Alta  
                 </button>  
             @endif  
   
             @if($patient->status->value === 'discharged')  
                 <p class="text-gray-600">Paciente dado de alta el {{ $patient->discharged_at?->format('d/m/Y H:i') ?? 'N/A' }}.</p>  
             @endif  
         </div>  
         HTML;  
     }  
 }  
   
**10.3 Servicio: PatientFlowService**  
// app/Services/PatientFlowService.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Services;  
   
 use App\Models\Patient;  
 use App\Models\Room;  
 use App\Enums\PatientStatus;  
 use Illuminate\Support\Facades\DB;  
 use InvalidArgumentException;  
   
 class PatientFlowService  
 {  
     public function admitPatient(Patient $patient, int $roomId): void  
     {  
         if ($patient->status !== PatientStatus::REGISTERED) {  
             throw new InvalidArgumentException('Solo se pueden admitir pacientes en estado "Registrado".');  
         }  
   
         $room = Room::findOrFail($roomId);  
   
         $currentOccupancy = Patient::where('room_id', $roomId)  
             ->where('status', PatientStatus::IN_CLINIC)  
             ->count();  
   
         if ($currentOccupancy >= $room->capacity) {  
             throw new InvalidArgumentException("La sala '{$room->name}' ha alcanzado su capacidad máxima ({$room->capacity}).");  
         }  
   
         DB::transaction(function () use ($patient, $roomId) {  
             $patient->update([  
                 'status' => PatientStatus::IN_CLINIC,  
                 'room_id' => $roomId,  
                 'admitted_at' => now(),  
             ]);  
         });  
     }  
   
     public function dischargePatient(Patient $patient): void  
     {  
         if ($patient->status !== PatientStatus::IN_CLINIC) {  
             throw new InvalidArgumentException('Solo se pueden dar de alta pacientes en estado "En Clínica".');  
         }  
   
         DB::transaction(function () use ($patient) {  
             $patient->update([  
                 'status' => PatientStatus::DISCHARGED,  
                 'room_id' => null,  
                 'discharged_at' => now(),  
             ]);  
         });  
     }  
 }  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSPBCUZfEnoYmFDBhAU2QtIq6DIzW7UHAMBfnGt1V8fXEwAAXrse/wcF74lXkIsAAAAASUVORK5CYII=)  
**11. GENERACIÓN DE RECIBOS PDF**  
**11.1 Dependencia**  
composer require barryvdh/laravel-dompdf  
   
**11.2 Servicio de Generación**  
// app/Services/ReceiptGenerationService.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace App\Services;  
   
 use App\Models\Patient;  
 use App\Models\Receipt;  
 use Barryvdh\DomPDF\Facade\Pdf;  
 use Illuminate\Support\Facades\DB;  
 use Illuminate\Support\Str;  
   
 class ReceiptGenerationService  
 {  
     public function generate(Patient $patient, float $amount, string $concept, int $issuedById): Receipt  
     {  
         return DB::transaction(function () use ($patient, $amount, $concept, $issuedById) {  
             $receiptNumber = $this->generateReceiptNumber();  
   
             $receipt = Receipt::create([  
                 'receipt_number' => $receiptNumber,  
                 'patient_id' => $patient->id,  
                 'issued_by' => $issuedById,  
                 'amount' => $amount,  
                 'concept' => $concept,  
                 'issued_at' => now(),  
             ]);  
   
             $pdfPath = "receipts/{$receiptNumber}.pdf";  
   
             $pdf = Pdf::loadView('receipts.template', [  
                 'receipt' => $receipt,  
                 'patient' => $patient,  
                 'clinicName' => config('app.name', 'Clínica Central'),  
             ]);  
   
             $pdf->save(storage_path("app/public/{$pdfPath}"));  
   
             $receipt->update(['pdf_path' => $pdfPath]);  
   
             return $receipt;  
         });  
     }  
   
     private function generateReceiptNumber(): string  
     {  
         $date = now()->format('Ymd');  
         $lastReceipt = Receipt::whereDate('issued_at', today())  
             ->orderBy('id', 'desc')  
             ->first();  
   
         $sequence = $lastReceipt ? (intval(substr($lastReceipt->receipt_number, -4)) + 1) : 1;  
   
         return sprintf('REC-%s-%04d', $date, $sequence);  
     }  
 }  
   
**11.3 Plantilla Blade para PDF**  
{{-- resources/views/receipts/template.blade.php --}}  
 <!DOCTYPE html>  
 <html>  
 <head>  
     <meta charset="utf-8">  
     <title>Recibo {{ $receipt->receipt_number }}</title>  
     <style>  
         body { font-family: Arial, sans-serif; font-size: 14px; color: #333; }  
         .header { text-align: center; border-bottom: 2px solid #333; padding-bottom: 10px; margin-bottom: 20px; }  
         .header h1 { margin: 0; font-size: 22px; }  
         .header p { margin: 5px 0 0; color: #666; }  
         .info-table { width: 100%; margin-bottom: 20px; }  
        .info-table td { padding: 4px 8px; vertical-align: top; }  
         .info-table .label { font-weight: bold; width: 40%; }  
         .total-section { text-align: right; font-size: 18px; font-weight: bold; margin-top: 30px; border-top: 2px solid #333; padding-top: 10px; }  
         .footer { text-align: center; margin-top: 60px; font-size: 12px; color: #999; }  
     </style>  
 </head>  
 <body>  
     <div class="header">  
         <h1>{{ $clinicName }}</h1>  
         <p>Recibo Oficial</p>  
     </div>  
   
     <table class="info-table">  
         <tr><td class="label">No. de Recibo:</td><td>{{ $receipt->receipt_number }}</td></tr>  
         <tr><td class="label">Fecha de Emisión:</td><td>{{ $receipt->issued_at->format('d/m/Y H:i') }}</td></tr>  
         <tr><td class="label">Paciente:</td><td>{{ $patient->first_name }} {{ $patient->last_name }}</td></tr>  
         <tr><td class="label">No. Identificación:</td><td>{{ $patient->id_number }}</td></tr>  
         <tr><td class="label">Concepto:</td><td>{{ $receipt->concept }}</td></tr>  
     </table>  
   
     <div class="total-section">  
         Total: ${{ number_format($receipt->amount, 2) }}  
     </div>  
   
     <div class="footer">  
         Este documento es un comprobante oficial de pago.<br>  
         Gracias por su confianza.  
     </div>  
 </body>  
 </html>  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNhYMMAKlD4OzrxgQU2QtIq6DIzR3UFAMBf3Gu1VefXEwAAXtsfSqADWz4G/HUAAAAASUVORK5CYII=)  
**12. ESTRATEGIA DE FRONTEND CON LIVEWIRE**  
**12.1 Layout Principal**  
{{-- resources/views/layouts/app.blade.php --}}  
 <!DOCTYPE html>  
 <html lang="es">  
 <head>  
     <meta charset="utf-8">  
     <meta name="viewport" content="width=device-width, initial-scale=1">  
     <title>{{ config('app.name') }}</title>  
    @vite(['resources/css/app.css', 'resources/js/app.js'])  
     @livewireStyles  
 </head>  
 <body class="bg-gray-100 min-h-screen">  
     <nav class="bg-white shadow-sm">  
         <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">  
             <div class="flex justify-between h-16 items-center">  
                 <div class="font-bold text-xl text-blue-600">{{ config('app.name') }}</div>  
                 <div class="flex items-center space-x-4">  
                     <span class="text-sm text-gray-500">  
                         {{ auth()->user()->name }} ({{ auth()->user()->role->label() }})  
                     </span>  
                     <form method="POST" action="{{ route('logout') }}">  
                         @csrf  
                         <button type="submit" class="text-sm text-red-600 hover:text-red-800">Cerrar Sesión</button>  
                     </form>  
                 </div>  
             </div>  
         </div>  
     </nav>  
   
     <main class="py-6">  
         {{ $slot }}  
     </main>  
   
     @livewireScripts  
 </body>  
 </html>  
   
**12.2 Convenciones para Componentes Livewire**  
1. Cada componente debe declarar el layout:  
#[Layout('layouts.app')]  
 class DashboardStats extends Component { ... }  
   
1. Los nombres de componentes en rutas usan kebab-case automático de Livewire.  
2. La validación debe ejecutarse siempre antes de cualquier operación de escritura en base de datos.  
3. Los mensajes flash deben implementarse como propiedades del componente ($successMessage, $errorMessage), no con sesiones, para mantener la consistencia en componentes reactivos.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNhZscZXlheJwqQgQU2QtIq6DIze3UGAMBf3Gu1VcfXEwAAXrseop8EQrmJduIAAAAASUVORK5CYII=)  
**13. ESTRATEGIA DE PRUEBAS CON PEST**  
**13.1 Archivo de Configuración Pest**  
// tests/Pest.php  
 <?php  
   
 declare(strict_types=1);  
   
 use Illuminate\Foundation\Testing\RefreshDatabase;  
 use Tests\TestCase;  
   
 uses(TestCase::class, RefreshDatabase::class)->in('Feature');  
 uses(TestCase::class)->in('Unit');  
   
**13.2 Tests de Autenticación**  
// tests/Feature/Auth/LoginTest.php  
 <?php  
   
 declare(strict_types=1);  
   
 use App\Models\User;  
 use App\Enums\UserRole;  
   
 use function Pest\Laravel\post;  
 use function Pest\Laravel\get;  
 use function Pest\Laravel\assertAuthenticated;  
   
 it('allows admin to login and redirects to admin dashboard', function () {  
     $admin = User::factory()->create([  
         'role' => UserRole::ADMIN,  
         'password' => bcrypt('password'),  
     ]);  
   
     post('/login', [  
         'email' => $admin->email,  
         'password' => 'password',  
     ])->assertRedirect(route('admin.dashboard'));  
   
     assertAuthenticated();  
 });  
   
 it('redirects unauthenticated users to login page', function () {  
     get(route('admin.dashboard'))->assertRedirect('/login');  
     get(route('reception.patients.register'))->assertRedirect('/login');  
 });  
   
 it('prevents receptionist from accessing admin routes', function () {  
     $receptionist = User::factory()->create(['role' => UserRole::RECEPTIONIST]);  
   
     get(route('admin.dashboard'))  
         ->actingAs($receptionist)  
         ->assertForbidden();  
 });  
   
**13.3 Tests de Servicio: DoctorScheduleService**  
// tests/Unit/Services/DoctorScheduleServiceTest.php  
 <?php  
   
 declare(strict_types=1);  
   
 use App\Models\Doctor;  
 use App\Models\Appointment;  
 use App\Services\DoctorScheduleService;  
 use App\Exceptions\ScheduleConflictException;  
   
 beforeEach(function () {  
     $this->service = new DoctorScheduleService();  
     $this->doctor = Doctor::factory()->create([  
         'schedule_start' => '08:00',  
         'schedule_end' => '17:00',  
     ]);  
 });  
   
 it('updates schedule when no conflicting appointments exist', function () {  
     $this->service->updateSchedule($this->doctor, '09:00', '18:00');  
   
     $this->doctor->refresh();  
     expect($this->doctor->schedule_start)->toBe('09:00')  
         ->and($this->doctor->schedule_end)->toBe('18:00');  
 });  
   
 it('throws exception when conflicting appointments exist', function () {  
     $patient = \App\Models\Patient::factory()->create();  
   
     Appointment::create([  
         'patient_id' => $patient->id,  
         'doctor_id' => $this->doctor->id,  
         'scheduled_at' => now()->addDay()->setTime(7, 30),  
         'status' => 'pending',  
     ]);  
   
     $this->service->updateSchedule($this->doctor, '08:00', '17:00');  
 })->throws(ScheduleConflictException::class);  
   
 it('allows schedule change if conflicting appointment is completed', function () {  
     $patient = \App\Models\Patient::factory()->create();  
   
     Appointment::create([  
         'patient_id' => $patient->id,  
         'doctor_id' => $this->doctor->id,  
         'scheduled_at' => now()->addDay()->setTime(7, 30),  
         'status' => 'completed',  
     ]);  
   
     $this->service->updateSchedule($this->doctor, '08:00', '17:00');  
   
     $this->doctor->refresh();  
     expect($this->doctor->schedule_start)->toBe('08:00');  
 });  
   
**13.4 Tests de Servicio: PatientFlowService**  
// tests/Unit/Services/PatientFlowServiceTest.php  
 <?php  
   
 declare(strict_types=1);  
   
 use App\Models\Patient;  
 use App\Models\Room;  
 use App\Enums\PatientStatus;  
 use App\Services\PatientFlowService;  
   
 beforeEach(function () {  
     $this->service = new PatientFlowService();  
     $this->room = Room::factory()->create(['capacity' => 2]);  
 });  
   
 it('admits a registered patient to a room', function () {  
     $patient = Patient::factory()->create(['status' => PatientStatus::REGISTERED]);  
   
     $this->service->admitPatient($patient, $this->room->id);  
   
     $patient->refresh();  
     expect($patient->status)->toBe(PatientStatus::IN_CLINIC)  
         ->and($patient->room_id)->toBe($this->room->id)  
         ->and($patient->admitted_at)->not->toBeNull();  
 });  
   
 it('rejects admission if room is at capacity', function () {  
     Patient::factory()->count(2)->create([  
         'status' => PatientStatus::IN_CLINIC,  
         'room_id' => $this->room->id,  
     ]);  
   
     $newPatient = Patient::factory()->create(['status' => PatientStatus::REGISTERED]);  
   
     $this->service->admitPatient($newPatient, $this->room->id);  
 })->throws(InvalidArgumentException::class, 'capacidad máxima');  
   
 it('discharges a patient and frees the room', function () {  
     $patient = Patient::factory()->create([  
         'status' => PatientStatus::IN_CLINIC,  
         'room_id' => $this->room->id,  
     ]);  
   
     $this->service->dischargePatient($patient);  
   
     $patient->refresh();  
     expect($patient->status)->toBe(PatientStatus::DISCHARGED)  
         ->and($patient->room_id)->toBeNull()  
         ->and($patient->discharged_at)->not->toBeNull();  
 });  
   
**13.5 Test Livewire: DashboardStats**  
// tests/Feature/Admin/DashboardAccessTest.php  
 <?php  
   
 declare(strict_types=1);  
   
 use App\Models\User;  
 use App\Models\Patient;  
 use App\Enums\UserRole;  
 use App\Enums\PatientStatus;  
 use App\Livewire\Admin\DashboardStats;  
   
 use function Pest\Livewire\livewire;  
   
 it('displays correct patient statistics', function () {  
     $admin = User::factory()->create(['role' => UserRole::ADMIN]);  
   
     Patient::factory()->count(3)->create(['status' => PatientStatus::IN_CLINIC]);  
     Patient::factory()->count(2)->create(['status' => PatientStatus::DISCHARGED]);  
   
     livewire(DashboardStats::class)  
         ->actingAs($admin)  
         ->assertSuccessful()  
         ->assertSee('3')  // in_clinic  
         ->assertSee('2'); // discharged  
 });  
   
 it('prevents receptionist from rendering admin dashboard', function () {  
     $receptionist = User::factory()->create(['role' => UserRole::RECEPTIONIST]);  
   
     livewire(DashboardStats::class)  
         ->actingAs($receptionist)  
         ->assertForbidden();  
 });  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OQQmAABRAsSfYxZo/kSGMYQLPJrCCNxG2BFtmZquOAAD4i3Ot7mr/egIAwGvXA4qrBdGuSdJuAAAAAElFTkSuQmCC)  
**14. MANEJO DE ERRORES Y LOGGING**  
**14.1 Manejador Global de Excepciones**  
// bootstrap/app.php (fragmento)  
 ->withExceptions(function (Exceptions $exceptions) {  
     $exceptions->render(function (ScheduleConflictException $e, Request $request) {  
         if ($request->hasHeader('X-Livewire')) {  
             return response()->json(['error' => $e->getMessage()], 422);  
         }  
         return back()->withErrors(['schedule' => $e->getMessage()]);  
     });  
   
     $exceptions->render(function (InvalidArgumentException $e, Request $request) {  
         if ($request->hasHeader('X-Livewire')) {  
             return response()->json(['error' => $e->getMessage()], 422);  
         }  
         return back()->withErrors(['general' => $e->getMessage()]);  
     });  
 })  
   
**14.2 Logging de Acciones Críticas**  
// En DoctorScheduleService, agregar después del DB::transaction:  
 Log::info('Horario de doctor actualizado', [  
     'doctor_id' => $doctor->id,  
     'old_start' => $doctor->getOriginal('schedule_start'),  
     'old_end' => $doctor->getOriginal('schedule_end'),  
     'new_start' => $newStart,  
     'new_end' => $newEnd,  
     'changed_by' => auth()->id(),  
 ]);  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OQQmAABRAsSd4NIGJjPWxpgGsYQVvImwJtszMXp0BAPAX91pt1fH1BACA164HhZwEOFrXVOsAAAAASUVORK5CYII=)  
**15. ESTRATEGIA DE SEGURIDAD**  
**15.1 Rate Limiting en Login**  
// En bootstrap/app.php o RouteServiceProvider  
 use Illuminate\Cache\RateLimiting\Limit;  
 use Illuminate\Support\Facades\RateLimiter;  
 use Illuminate\Http\Request;  
   
 RateLimiter::for('login', function (Request $request) {  
     return Limit::perMinute(5)->by($request->email . $request->ip());  
 });  
   
**15.2 Validación de Mass Assignment**  
Todos los modelos deben declarar $fillable de forma explícita. Nunca usar $guarded = [].  
**15.3 SQL Injection Prevention**  
- Nunca concatenar variables directamente en queries.  
- Usar siempre bindings: ->whereRaw('TIME(scheduled_at) < ?', [$time]).  
- Livewire automáticamente escapa output con {{ }}.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OUQmAABBAsSdYxKbXxlpGEAOIFfwTYUuwZWa2ag8AgL841uquzq8nAAC8dj05VAYO3phhoQAAAABJRU5ErkJggg==)  
**16. PLAN DE EJECUCIÓN POR FASES**  
**Fase 1: Configuración del Proyecto (Día 1)**  
**Tareas:**  
1. Configurar .env con credenciales de MariaDB 10.4.  
2. Instalar Livewire (si hace falta): composer require livewire/livewire  
3. Instalar DomPDF (si hace falta): composer require barryvdh/laravel-dompdf  
4. Instalar Pest (si hace falta): composer require pestphp/pest --dev y php artisan pest:install  
5. Instalar plugin Livewire para Pest (si hace falta): composer require pestphp/pest-plugin-livewire --dev  
6. Configurar Tailwind CSS y Vite.  
7. Crear archivo AGENTS.md en la raíz del proyecto.  
8. Crear estructura de directorios: app/Enums, app/Services, app/Exceptions.  
9. Configurar middleware alias role en bootstrap/app.php.  
**Entregable:** Proyecto Laravel funcional con dependencias instaladas y php artisan serve operativo.  
**Fase 2: Base de Datos y Modelos (Día 2)**  
**Tareas:**  
1. Crear todos los Enums (UserRole, PatientStatus, AppointmentStatus, RoomType).  
2. Crear todas las migraciones según la Sección 7.  
3. Crear todos los modelos con relaciones Eloquent, casts y fillables.  
4. Crear factories para todos los modelos.  
5. Crear seeders (usuarios iniciales: 1 admin, 2 recepcionistas; 5 salas predefinidas; 5 doctores de ejemplo).  
6. Ejecutar php artisan migrate:fresh --seed.  
**Entregable:** Base de datos poblada con datos de prueba y modelos funcionales.  
**Fase 3: Autenticación y RBAC (Día 3)**  
**Tareas:**  
1. Generar vistas de autenticación nativas de Laravel.  
2. Implementar middleware EnsureUserRole.  
3. Definir todas las rutas con middleware de rol en routes/web.php.  
4. Implementar redirección post-login según rol.  
5. Crear layout Blade principal.  
6. Escribir tests de autenticación y RBAC.  
**Entregable:** Sistema de login funcional con separación estricta de rutas por rol.  
**Fase 4: Módulo Recepcionista (Días 4-5)**  
**Tareas:**  
1. Crear componente PatientRegistration.  
2. Crear componente PatientSearch (con búsqueda en tiempo real vía Livewire).  
3. Crear componente PatientStatusManager.  
4. Implementar PatientFlowService.  
5. Crear componente ReceiptGenerator.  
6. Implementar ReceiptGenerationService.  
7. Crear plantilla PDF.  
8. Escribir tests de feature y unit para todo el módulo.  
**Entregable:** Recepcionista puede registrar, buscar, admitir, dar de alta pacientes y generar recibos.  
**Fase 5: Módulo Administrador (Días 6-7)**  
**Tareas:**  
1. Crear componente DashboardStats.  
2. Crear componente DoctorManager (CRUD de doctores).  
3. Crear componente DoctorScheduleEditor.  
4. Implementar DoctorScheduleService.  
5. Crear ScheduleConflictException.  
6. Crear componente PatientDoctorView.  
7. Crear componente RoomOccupancy.  
8. Escribir tests de feature y unit para todo el módulo.  
**Entregable:** Administrador tiene acceso completo a dashboard, gestión de doctores, horarios y visualización de pacientes activos.  
**Fase 6: Pulido, Seguridad y Pruebas Finales (Día 8)**  
**Tareas:**  
1. Revisar que todos los componentes Livewire tengan autorización en mount().  
2. Ejecutar suite completa de tests: ./vendor/bin/pest.  
3. Verificar cobertura y agregar tests faltantes.  
4. Implementar rate limiting.  
5. Agregar logging en acciones críticas.  
6. Configurar manejo de excepciones.  
7. Prueba manual de flujo completo (end-to-end).  
8. Documentar variables de entorno necesarias.  
**Entregable:** Sistema funcional, probado y documentado.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OQQmAABRAsSdYxKa/jL0MIR7FCt5E2BJsmZmt2gMA4C+Otbqr8+sJAACvXQ85SAYUQNBTfQAAAABJRU5ErkJggg==)  
**17. DEFINICIÓN DE HISTORIAS DE USUARIO**  
**HU-01: Como administrador, quiero ver un dashboard con estadísticas en tiempo real para monitorear la operación de la clínica.**  
- **Criterio de aceptación:** El dashboard muestra pacientes registrados hoy, en clínica y dados de alta. Se actualiza cada 60 segundos.  
**HU-02: Como administrador, quiero modificar el horario de un doctor sin afectar citas ya programadas.**  
- **Criterio de aceptación:** Si existen citas futuras activas fuera del nuevo rango, el sistema bloquea el cambio y muestra un mensaje con el número de citas afectadas.  
**HU-03: Como recepcionista, quiero registrar un nuevo paciente con sus datos básicos.**  
- **Criterio de aceptación:** El paciente se guarda con estado "Registrado". El número de identificación es único. Se muestra mensaje de éxito.  
**HU-04: Como recepcionista, quiero admitir a un paciente en la clínica asignándole una sala.**  
- **Criterio de aceptación:** El paciente cambia a estado "En Clínica". La sala se registra. Si la sala está llena, se muestra error.  
**HU-05: Como recepcionista, quiero dar de alta a un paciente y liberar su sala.**  
- **Criterio de aceptación:** El paciente cambia a estado "Dado de Alta". La sala queda disponible. Se registra la hora de alta.  
**HU-06: Como recepcionista, quiero generar un recibo PDF para un paciente dado de alta.**  
- **Criterio de aceptación:** Se genera un PDF con número de recibo único, datos del paciente, concepto y monto. El archivo es descargable.  
**HU-07: Como administrador, quiero ver qué doctor está atendiendo a cada paciente activo.**  
- **Criterio de aceptación:** Se muestra una tabla con paciente, doctor asignado, sala y hora de admisión.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OQQmAABRAsSdYxKa/jL0MIR7FCt5E2BJsmZmt2gMA4C+Otbqr8+sJAACvXQ85SAYUQNBTfQAAAABJRU5ErkJggg==)  
**18. ESTIMACIÓN DE ENTREGABLES POR FASE**  
| | | | |  
|-|-|-|-|  
| **Fase** | **Archivos PHP estimados** | **Tests estimados** | **Duración estimada** |   
| 1. Configuración | 3-5 | 0 | 1 día |   
| 2. Base de datos | 18-22 (migraciones, modelos, factories, seeders, enums) | 2-3 (unit) | 1 día |   
| 3. Auth/RBAC | 4-6 (middleware, rutas, views) | 4-6 | 1 día |   
| 4. Recepcionista | 8-12 (componentes, servicios, views) | 10-14 | 2 días |   
| 5. Administrador | 10-14 (componentes, servicios, excepciones) | 10-14 | 2 días |   
| 6. Pulido | 2-4 (handlers, config) | 5-8 (integration) | 1 día |   
| **Total** | **45-63** | **31-45** | **8 días** |   
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OsQ1AABRAwSdRaPXGMOCv7WkPK+hEcjfBLTNzVFcAAPzFvVZbdX49AQDgtf0BSpoDXv5TGXgAAAAASUVORK5CYII=)  
**19. CRITERIOS DE ACEPTACIÓN GLOBAL**  
1. **Funcionalidad:** Todos los RF del 01 al 08 están implementados y verificables.  
2. **Seguridad:** Un usuario recepcionista no puede acceder a ninguna ruta ni componente del administrador (ni por URL directa ni por manipulación de Livewire).  
3. **Integridad de datos:** No es posible crear citas fuera del horario del doctor. No es posible asignar pacientes a salas llenas. No es posible cambiar horarios que afecten citas activas.  
4. **Pruebas:**./vendor/bin/pest pasa al 100% sin errores ni warnings.  
5. **Código:** Todos los archivos PHP inician con declare(strict_types=1);. No hay code smells críticos (métodos de más de 50 líneas, clases de más de 300 líneas).  
6. **Documentación:** El AGENTS.md está actualizado y refleja la estructura real del proyecto.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OQQmAABRAsScYxpg/i2XMYARvRrCCNxG2BFtmZquOAAD4i3Ot7mr/egIAwGvXA22YBcnkstSpAAAAAElFTkSuQmCC)  
**20. APÉNDICES**  
**Apéndice A: Factories de Ejemplo**  
// database/factories/PatientFactory.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace Database\Factories;  
   
 use App\Models\Patient;  
 use App\Enums\PatientStatus;  
 use Illuminate\Database\Eloquent\Factories\Factory;  
   
 class PatientFactory extends Factory  
 {  
     protected $model = Patient::class;  
   
     public function definition(): array  
     {  
         return [  
             'first_name' => fake()->firstName(),  
             'last_name' => fake()->lastName(),  
             'id_number' => fake()->unique()->numerify('##########'),  
             'phone' => fake()->phoneNumber(),  
             'birth_date' => fake()->date('Y-m-d', '2000-12-31'),  
             'address' => fake()->address(),  
             'status' => PatientStatus::REGISTERED,  
            'room_id' => null,  
         ];  
     }  
   
     public function inClinic(): static  
     {  
         return $this->state(fn () => [  
             'status' => PatientStatus::IN_CLINIC,  
             'admitted_at' => now()->subHours(rand(1, 8)),  
         ]);  
     }  
   
     public function discharged(): static  
     {  
         return $this->state(fn () => [  
             'status' => PatientStatus::DISCHARGED,  
             'admitted_at' => now()->subDays(rand(1, 30)),  
             'discharged_at' => now(),  
         ]);  
     }  
 }  
   
**Apéndice B: Seeder de Datos Iniciales**  
// database/seeders/DatabaseSeeder.php  
 <?php  
   
 declare(strict_types=1);  
   
 namespace Database\Seeders;  
   
 use App\Models\User;  
 use App\Models\Doctor;  
 use App\Models\Room;  
 use App\Enums\UserRole;  
 use Illuminate\Database\Seeder;  
 use Illuminate\Support\Facades\Hash;  
   
 class DatabaseSeeder extends Seeder  
 {  
     public function run(): void  
     {  
         // Usuarios  
         User::create([  
             'name' => 'Administrador General',  
             'email' => 'admin@clinica.test',  
             'password' => Hash::make('password'),  
             'role' => UserRole::ADMIN,  
         ]);  
   
         User::create([  
             'name' => 'Recepcionista 1',  
             'email' => 'recepcion@clinica.test',  
             'password' => Hash::make('password'),  
             'role' => UserRole::RECEPTIONIST,  
         ]);  
   
         // Salas  
         $rooms = [  
             ['name' => 'Sala de Espera General', 'type' => 'waiting', 'capacity' => 20],  
             ['name' => 'Consultorio 1', 'type' => 'consultation', 'capacity' => 1],  
             ['name' => 'Consultorio 2', 'type' => 'consultation', 'capacity' => 1],  
             ['name' => 'Consultorio 3', 'type' => 'consultation', 'capacity' => 1],  
             ['name' => 'Sala de Procedimientos', 'type' => 'procedure', 'capacity' => 2],  
         ];  
   
         foreach ($rooms as $room) {  
             Room::create($room);  
         }  
   
         // Doctores  
         $doctors = [  
             ['first_name' => 'María', 'last_name' => 'González', 'specialty' => 'Medicina General', 'schedule_start' => '08:00', 'schedule_end' => '16:00'],  
             ['first_name' => 'Carlos', 'last_name' => 'Ramírez', 'specialty' => 'Cardiología', 'schedule_start' => '09:00', 'schedule_end' => '17:00'],  
             ['first_name' => 'Ana', 'last_name' => 'López', 'specialty' => 'Pediatría', 'schedule_start' => '08:00', 'schedule_end' => '14:00'],  
             ['first_name' => 'Roberto', 'last_name' => 'Mendoza', 'specialty' => 'Traumatología', 'schedule_start' => '10:00', 'schedule_end' => '18:00'],  
             ['first_name' => 'Laura', 'last_name' => 'Hernández', 'specialty' => 'Dermatología', 'schedule_start' => '08:00', 'schedule_end' => '15:00'],  
         ];  
   
         foreach ($doctors as $doctor) {  
             Doctor::create($doctor);  
         }  
     }  
 }  
   
**Apéndice C: Variables de Entorno Requeridas (.env)**  
APP_NAME="Clínica Central"  
 APP_ENV=local  
 APP_KEY= # Generar con php artisan key:generate  
 APP_DEBUG=true  
 APP_URL=http://localhost:8000  
   
 DB_CONNECTION=mysql  
 DB_HOST=127.0.0.1  
 DB_PORT=3306  
 DB_DATABASE=clinic_db  
 DB_USERNAME=root  
 DB_PASSWORD= # Contraseña de MariaDB  
   
 SESSION_LIFETIME=120  
   
**Apéndice D: Comandos de Verificación Rápida**  
# Verificar que todo compila  
 php artisan route:list  
   
 # Ejecutar migraciones y seeders  
 php artisan migrate:fresh --seed  
   
 # Ejecutar suite de pruebas  
 ./vendor/bin/pest  
   
 # Ejecutar pruebas con cobertura  
 ./vendor/bin/pest --coverage  
   
 # Iniciar servidor de desarrollo  
 php artisan serve  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OMQ2AABAAsSPBCj5fFgpQwYwEZiywEZJWQZeZ2ao9AAD+4lyruzq+ngAA8Nr1AMTRBeEgNK9YAAAAAElFTkSuQmCC)  
**Fin del Plan Maestro de Ejecución v2.0**  
   
 **Documento preparado para el Agente OpenCode (DeepSeek V4 flash)**  
   
 **Stack: Laravel 12.62 / PHP 8.2.12 / MariaDB 10.4.32 / Livewire 3 / Pest**  
