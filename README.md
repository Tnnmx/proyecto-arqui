# Intermediario de Pólizas — Proyecto final Arquitectura de Software 302

Sistema cliente-servidor para distribuir información de pólizas de seguro.
Proyecto final 2026-II, UACM. Equipo de uno: Tonatiuh Francisco del Pilar.

El portal nunca habla directo con el Sistema Dueño; solo el servidor lo
consulta por REST.

## Qué hay aquí

- `src/main/java/com/proyectoarqui/` — 3 entidades (`Cliente`, `Poliza`,
  `Beneficiario`), 3 repositorios JPA, 3 servicios y 3 controladores REST
  con las rutas ligadas a los 9 casos de uso verificados (NRM-AC, NRM-AB,
  NRM-AP, NRM-BP, NRM-CB, NRM-CP, NRM-MC, NRM-MP, PRM-GP).
- `src/main/resources/static/index.html` — página web con un formulario
  por cada uno de los 9 casos de uso.
- `src/main/resources/schema.sql` — crea las 3 tablas (`cliente`,
  `poliza`, `beneficiario`) y agrega con `ALTER TABLE ... ADD COLUMN IF
  NOT EXISTS` las columnas que falten, sin borrar los datos guardados.
- `diagrama-c4.png` — diagrama de componentes estilo C4.
- `checkstyle.xml` — reglas propias del proyecto (nombres Java 25, sin
  tabs, sin `import *`, llaves en la misma línea, líneas de 120 máx.).
- Pruebas en `src/test/java/com/proyectoarqui/`: `PolizaServiceTest` (6),
  `ClienteServiceTest` (3), `PolizaControllerTest` con MockMvc (2) y
  `PolizaRepositoryTest` con `@DataJpaTest` + H2 (1). 12 en total.

## Requisitos

- Java 25 (Temurin)
- Maven 3.10 o superior
- PostgreSQL 19, con la base de datos `proyecto_arqui` creada
- IntelliJ IDEA (el PDF dice Eclipse)

## Instalación y arranque

1. Clona el repositorio:
   `git clone https://github.com/Tnnmx/proyecto-arqui`
2. Crea la base de datos (con PostgreSQL corriendo):
   `createdb proyecto_arqui`
3. En `src/main/resources/application.properties` pon tu contraseña de
   PostgreSQL (usuario `postgres`, url
   `jdbc:postgresql://localhost:5432/proyecto_arqui`). La contraseña no
   va en el repositorio.
4. Arranca el servidor desde la carpeta del proyecto:
   `mvn spring-boot:run`
   El `schema.sql` corre antes de la validación de Hibernate
   (`spring.sql.init.mode=always`,
   `spring.jpa.defer-datasource-initialization=false`,
   `spring.jpa.hibernate.ddl-auto=validate`), así que el primer arranque
   ya no falla por tablas inexistentes.
5. Abre http://localhost:8080 — carga la página "Intermediario de
   Pólizas" con los 9 formularios. Déjalo corriendo mientras se usa.

## Endpoints (12)

| Método | Ruta | Caso de uso |
|--------|------|-------------|
| GET | /polizas | NRM-CP Consulta de póliza (lista) |
| GET | /polizas/{id} | NRM-CP Consulta de póliza |
| POST | /polizas | NRM-AP Alta de Póliza |
| PUT | /polizas/{id} | NRM-MP Modificación de póliza |
| DELETE | /polizas/{id} | NRM-BP Baja de póliza |
| GET | /clientes | Consulta de clientes (lista) |
| GET | /clientes/{id} | Consulta de cliente |
| POST | /clientes | NRM-AC Alta de cliente |
| PUT | /clientes/{id} | NRM-MC Modificación de cliente |
| GET | /beneficiarios | Consulta de beneficiarios (lista) |
| GET | /beneficiarios/{id} | NRM-CB Consulta de beneficiario |
| POST | /beneficiarios | NRM-AB Alta de beneficiario |

PRM-GP (Gestionar póliza) no tiene endpoint propio: se cubre con el
CRUD de `/polizas`. Beneficiario no tiene PUT ni DELETE porque los 9
casos de uso no los piden.

## Modelo (campos de la ERS)

- Cliente: `nombres`, `primerApellido`, `segundoApellido`, `direccion`,
  `curp`, `fechaNacimiento`.
- Póliza: `clave`, `tipo` (0 Auto, 1 Vida, 2 Médico), `montoAsegurado`,
  `descripcion`, `cliente` (id del cliente).
- Beneficiario: `poliza` (id de la póliza), `nombres`,
  `primerApellido`, `segundoApellido`, `fechaNacimiento`,
  `porcentajeBeneficio`.

El PUT de cliente no modifica la CURP y el PUT de póliza no modifica la
clave.

## Pruebas y Checkstyle

- `mvn test` — solo las 12 pruebas.
- `mvn verify` — pruebas + Checkstyle. Estado verificado 26 nov 2026:
  `BUILD SUCCESS`, `Tests run: 12, Failures: 0`, 0 violaciones de
  Checkstyle. El reporte queda en `target/checkstyle-result.xml`.

## Notas

- Si extraes un kit o zip sobre el proyecto, se sobrescribe
  `application.properties` y se pierde la contraseña de la base de
  datos. Restáuralo desde git antes de arrancar:
  `git checkout -- src/main/resources/application.properties`
- `@JsonManagedReference` en `Poliza.beneficiarios` y
  `@JsonBackReference` en `Beneficiario.poliza` evitan que los GET
  /polizas y /beneficiarios se ciclen o den error 500 al ligar un
  beneficiario.

## Historial

- 13–14 nov 2026: arranque Hito 01 (Práctica 2, 3.2 + 3.3), opción A con
  2 parches.
- 17 nov 2026: 3.4 Checkstyle + 12 pruebas.
- 26 nov 2026: modelo completado con los campos de la ERS y página web
  con los 9 casos de uso; `BUILD SUCCESS` 12/12 y 0 violaciones;
  proyecto final entregado en Classroom.
- 8 dic 2026: presentación del proyecto (modalidad no presencial).
