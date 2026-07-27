# necesdades-basicas02
# Microservicios Maestros

```
╔══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                       MICROSERVICIOS MAESTROS                                                      ║
╠══════════════════╦══════════════════════════════════════════════════════╦═══════════╦══════╦═══════════════════════╣
║  Microservicio   ║  Descripción                                        ║     DB    ║ Port ║  Responsable          ║
╠══════════════════╬══════════════════════════════════════════════════════╬═══════════╬══════╬═══════════════════════╣
║  ms-users        ║  Administración de usuarios, autenticación,         ║  MongoDB  ║ 8081 ║  Jesús Sánchez        ║
║                  ║  perfiles, roles y permisos.                        ║           ║      ║                       ║
╠══════════════════╬══════════════════════════════════════════════════════╬═══════════╬══════╬═══════════════════════╣
║  ms-suppliers    ║  Registro y mantenimiento de proveedores de         ║ PostgreSQL║ 8082 ║  Marilyn Vilcapuma    ║
║                  ║  medicamentos y productos.                          ║           ║      ║                       ║
╠══════════════════╬══════════════════════════════════════════════════════╬═══════════╬══════╬═══════════════════════╣
║  ms-patients     ║  Registro de pacientes con datos personales e       ║  MongoDB  ║ 8083 ║  Marco Infante        ║
║                  ║  información médica.                                ║           ║      ║                       ║
╠══════════════════╬══════════════════════════════════════════════════════╬═══════════╬══════╬═══════════════════════╣
║  ms-doctors      ║  Información de médicos, datos profesionales y      ║ PostgreSQL║ 8084 ║  Jesús Huaripaucar    ║
║                  ║  especialidad.                                      ║           ║      ║                       ║
╠══════════════════╬══════════════════════════════════════════════════════╬═══════════╬══════╬═══════════════════════╣
║  ms-medications  ║  Catálogo de medicamentos: nombre, presentación,    ║  MongoDB  ║ 8088 ║  Luis Rivas /         ║
║                  ║  concentración y stock.                             ║           ║      ║  Lionel Huamani       ║
╠══════════════════╬══════════════════════════════════════════════════════╬═══════════╬══════╬═══════════════════════╣
║  ms-products     ║  Catálogo de productos comercializados por la       ║ PostgreSQL║ 8086 ║  Asumi Peñafiel       ║
║                  ║  institución.                                       ║           ║      ║                       ║
╠══════════════════╬══════════════════════════════════════════════════════╬═══════════╬══════╬═══════════════════════╣
║  ms-specialties  ║  Especialidades del sistema: salud, educación y     ║  MongoDB  ║ 8087 ║  Alonso /             ║
║                  ║  terapias.                                          ║           ║      ║  Snayder Vicente      ║
╚══════════════════╩══════════════════════════════════════════════════════╩═══════════╩══════╩═══════════════════════╝
```
