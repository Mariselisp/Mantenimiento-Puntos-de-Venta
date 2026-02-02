# Documentación: EJEMPLO1 (MCPI009)

## Resumen Ejecutivo

**¿Qué hace el programa?**
Este programa RPG IV gestiona el **Mantenimiento del Maestro de Puntos de Venta (POS)** instalados en comercios. Permite registrar, modificar, eliminar y consultar terminales POS, incluyendo sus equipos asociados (impresoras, PIN PAD, MPOS) y configuraciones técnicas.

**¿Cuándo se usa?**
Se utiliza cuando el personal autorizado necesita administrar la información de terminales POS en comercios afiliados, incluyendo matriculación de nuevos equipos, actualización de datos técnicos, y gestión de equipos MPOS (Mobile POS) y equipos no transaccionales.

**Resultado principal**
Mantiene actualizado el archivo maestro **MCFV030** con información completa de terminales POS, generando registros de auditoría en tablas de log y sincronizando datos con sistemas relacionados (AS400, MCCENTER, CRM).

---

## Descripción General

### Propósito Detallado

El programa **EJEMPLO1** es una aplicación interactiva de mantenimiento que:

1. **Presenta un subfile** (lista paginada) con todos los terminales POS registrados
2. **Permite operaciones CRUD** (Crear, Leer, Actualizar, Eliminar) sobre registros de POS
3. **Valida datos críticos** como códigos de comercio, números de serie, modelos de equipos
4. **Gestiona equipos especiales** como MPOS (terminales móviles) y equipos PPPAAA
5. **Registra auditoría completa** de todas las operaciones en tablas de log
6. **Sincroniza información** con tablas relacionadas (comercios, activos fijos, homologaciones)

### Flujo General de Ejecución

### Flujo de Proceso de Gestión de Registros

1. **Inicialización** de variables y archivos ↓
2. **Carga de registros** en subfile (lista paginada) ↓
3. **Presentación** de pantalla principal con opciones ↓
4. **Interacción del Usuario**: Selecciona opción ↓
    * `2` = Modificar
    * `4` = Eliminar
    * `6` = Agregar
    * `7` = Duplicar
5. **Validación** de datos ingresados/modificados ↓
6. **Procesamiento** según opción:
    * **Agregar**: Crea nuevo registro + log
    * **Modificar**: Actualiza registro + log antes/después
    * **Eliminar**: Borra registro + desvincula equipos
    * **Duplicar**: Copia registro existente ↓
7. **Actualización** de tablas relacionadas (auditoría, homologación) ↓
8. **Retorno** a la pantalla principal ↓ 

**FIN** (F3=Salir)


---

## Glosario de Términos AS400/RPG IV

### Términos de RPG IV

| Término | Definición | Ejemplo en el Código |
|---------|-----------|---------------------|
| **KLIST** | Lista de campos que forman una clave compuesta para acceder a archivos | `KEY1 KLIST` con campos MCCOCO, MCTIEN, MCTERM |
| **CHAIN** | Operación que busca un registro específico por clave | `CHAIN(N) RMCFV30` busca en archivo MCFV030 |
| **SETLL** | Posiciona el puntero del archivo en el primer registro >= clave | `SETLL MCFV030` para iniciar lectura |
| **READE** | Lee el siguiente registro con la misma clave parcial | `READE(n) mcfv030` lee registros del mismo comercio |
| **UPDATE** | Actualiza el registro actual en el archivo | `UPDATE RMCFV30` guarda cambios |
| **WRITE** | Escribe un nuevo registro en el archivo | `WRITE RMCFV30` crea registro |
| **DELETE** | Elimina el registro actual del archivo | `DELETE RMCFV30` borra registro |
| **EXSR** | Ejecuta una subrutina interna | `EXSR RUTAVA` llama subrutina RUTAVA |
| **BEGSR/ENDSR** | Marca inicio y fin de una subrutina | `RUTADD BEGSR ... ENDSR` |
| **SFLCTL** | Registro de control del subfile (lista paginada) | `SFLCTL01` controla el subfile SFL01 |
| **SFILE** | Subfile, lista de registros mostrados en pantalla | `SFL01` muestra lista de POS |
| **EXFMT** | Muestra pantalla y espera entrada del usuario | `EXFMT IMG01` muestra pantalla IMG01 |
| **INFDS** | Estructura de datos con información del archivo | `INFDS(FILEDS)` captura posición cursor |
| **PREFIX** | Renombra campos de archivo con prefijo | `PREFIX(d_)` campos empiezan con d_ |
| **%FOUND** | Función que indica si CHAIN encontró registro | `%FOUND(mcfv030e)` verifica existencia |
| **%EOF** | Función que indica fin de archivo | `%EOF(mcfv030)` detecta fin lectura |
| **%TRIM** | Elimina espacios en blanco de cadena | `%TRIM(D2MPSER)` limpia espacios |
| **%SUBST** | Extrae subcadena de una cadena | `%SUBST(D2MPSER:1:8)` primeros 8 caracteres |
| **%CHAR** | Convierte número a cadena | `%CHAR(MCCOCO)` convierte código a texto |
| **%DEC** | Convierte cadena a número | `%DEC(sSerieNew:8:0)` convierte a numérico |
| **%EDITC** | Formatea número según código de edición | `%EDITC(MCCOCO:'X')` sin separadores |
| **EVAL** | Asigna valor a variable (formato libre) | `EVAL nPos = 1` |
| **IF/ELSE/ENDIF** | Estructura condicional | `IF OPCION = 2 ... ENDIF` |
| **DOW/ENDDO** | Bucle mientras condición sea verdadera | `DOW NOT *IN99 ... ENDDO` |
| **SELECT/WHEN/ENDSL** | Estructura de selección múltiple | `SELECT WHEN ESTADO=1 ... ENDSL` |

### Términos de AS400

| Término | Definición | Uso en el Programa |
|---------|-----------|-------------------|
| **POS** | Point of Sale, terminal de punto de venta | Equipo principal gestionado |
| **MPOS** | Mobile Point of Sale, terminal móvil | Terminales con prefijo "81" |
| **PPPAAA** | Código especial de facilitador (253357) | Comercios con equipos especiales |
| **PIN PAD** | Dispositivo para ingreso de PIN | Equipo asociado al POS |
| **PRINTER** | Impresora asociada al POS | Equipo periférico |
| **MODEM** | Dispositivo de comunicación | Equipo de conectividad |
| **Comercio** | Establecimiento afiliado que usa POS | Identificado por MCCOCO |
| **Terminal** | Número de terminal dentro del comercio | Identificado por MCTERM |
| **Tienda** | Sucursal del comercio | Identificado por MCTIEN |
| **Serie** | Número de serie del equipo | Identificador único físico |
| **Facilitador** | Entidad que provee servicios POS | Identificado por MEPFID |
| **Activo Fijo** | Registro patrimonial del equipo | Tabla AKLM001A |
| **Giro** | Rubro o actividad del comercio | Código MEMCC |
| **RUC** | Registro Único de Contribuyentes | Identificador fiscal MERUCE |
| **Homologación** | Sincronización de datos entre sistemas | Proceso de actualización masiva |
| **Log/Auditoría** | Registro de cambios (antes/después) | Tablas MCFV30LA, MCFV30LD |

### Términos de Negocio

| Término | Definición | Contexto |
|---------|-----------|----------|
| **Matriculación** | Registro inicial de un nuevo POS | Opción 6 del menú |
| **Propina** | Funcionalidad de cobro de propina | Activada según giro del comercio |
| **Transaccional** | Equipo que procesa transacciones | POS, MPOS |
| **No Transaccional** | Equipo que no procesa transacciones | Equipos de soporte (routers, etc.) |
| **Comercio Equivalente** | Comercio en otra moneda (dólares) | Para comercios con doble moneda |
| **Terminal Virtual** | Terminal lógico (código 9999) | No requiere serie física |
| **Biomoneda** | Sistema de monedero electrónico | Validaciones especiales |
| **Arisale** | Sistema específico de ventas | Requiere equipos no transaccionales |

---

## Estructuras de Datos

### Archivos Utilizados

| Archivo | Tipo | Propósito |
|---------|------|-----------|
| **MCFV030** | UF (Update/Full) | **Maestro principal de POS** - Contiene datos básicos de cada terminal |
| **MCFV030E** | UF | **Datos MPOS** - Información específica de terminales móviles |
| **MCFV030F** | UF | **Equipos no transaccionales** - Routers, modems, etc. |
| **MCFV30LA** | UF | **Log auditoría ANTES** - Valores originales antes de modificar |
| **MCFV30LD** | UF | **Log auditoría DESPUÉS** - Valores nuevos después de modificar |
| **MCFV30ELA/ELD** | UF | **Log auditoría MPOS** - Antes/después para tabla MCFV030E |
| **MCFV30FLA/FLD** | UF | **Log auditoría equipos** - Antes/después para tabla MCFV030F |
| **MCFM019I** | UF | **Maestro de comercios** - Datos del establecimiento |
| **MCFV031** | IF (Input/Full) | **Grupos de usuarios** - Códigos de grupo para validación |
| **MCFV032** | IF | **Tabla de equipos** - Modelos de POS, impresoras, PIN PAD |
| **MCFV075** | IF | **Tabla de parámetros** - Configuraciones y validaciones |
| **MCLM003** | IF | **Cadenas de comercios** - Relación comercio-cadena |
| **AKLM001A** | UF | **Activo fijo** - Registro patrimonial de equipos |
| **AKFMLOGI/N** | UF | **Log activo fijo** - Auditoría de cambios en activos |
| **AKFMARTI** | IF | **Artículos activo fijo** - Tipos de equipos |
| **MCFM027** | UF | **Datos adicionales comercio** - Tipo comercio, facilitador |
| **MCFM019** | UF | **Maestro comercios (actualizable)** - Para homologación |
| **MCLV030D1** | IF | **Vista comercios dólares** - Comercios equivalentes |
| **MCFT0120/E** | UF | **Tablas auxiliares** - Datos complementarios |
| **MCDI009** | CF (Combined) | **Pantalla WORKSTN** - Interfaz de usuario |

### Variables Principales

#### Variables de Control de Flujo

```rpg
NEXT (2,0)      - Controla qué subrutina ejecutar (10, 20, 30, 40, 50)
OPCION (1,0)    - Opción seleccionada por usuario (2=Modificar, 4=Eliminar, 6=Adicionar, 7=Duplicar)
ACC (1)         - Tipo de acceso: 'A'=Adicionar, 'M'=Modificar
GRABA (1)       - Indicador de grabación exitosa: '0'=No, '1'=Sí
W_EXIT (1)      - Controla salida de pantalla IMG02: '0'=Continuar, '1'=Salir
ADDDEL (1)      - Indica si viene de adicionar/eliminar: 'S'=Sí, 'N'=No
```text

#### Variables de Identificación de POS

```rpg
MCCOCO (9,0)    - Código de comercio (establecimiento)
MCTIEN (4,0)    - Código de tienda/sucursal
MCTERM (4,0)    - Número de terminal dentro del comercio
d1cest (9,0)    - Código de comercio (usado en pantallas)
TIENDA (4,0)    - Tienda (usado en pantallas)
TERMIN (4,0)    - Terminal (usado en pantallas)
```text

#### Variables de Datos del POS

```rpg
ESTADO (1,0)    - Estado del POS: 1=Activo, 2=Inactivo
MONEDA (2,0)    - Moneda: 01=Soles, 02=Dólares
CUENTA (9,0)    - Número de cuenta asociada
FECHAI (8,0)    - Fecha de instalación (formato pantalla DDMMAAAA)
NOMPOS (30)     - Nombre/ubicación física del POS
LOCALI (30)     - Localidad donde está instalado
PANTAL (10)     - Código de pantalla asignada (ej: MC001)
USUARI (10)     - Código de grupo de usuario
```text

#### Variables de Versión y Software

```rpg
D1TVER (1)      - Tipo de versión: 'I'=Ingenicom, 'V'=Verifone, 'C'=Cajas
D1NVER (3,0)    - Número de versión: 000, 100, 200, 400
D1CESD (9,0)    - Código comercio equivalente en dólares
D1DESD (30)     - Descripción comercio equivalente
```text

#### Variables de Equipos Asociados

```rpg
D2PSER (8,0)    - Número de serie del POS
D2PMOD (8)      - Modelo del POS (ej: VX520)
D2PMRG (15)     - Marca del POS (ej: VERIFONE)
D2ISER (8,0)    - Número de serie de impresora
D2IMOD (8)      - Modelo de impresora
D2IMRG (15)     - Marca de impresora
D2KSER (8,0)    - Número de serie de PIN PAD
D2KMOD (8)      - Modelo de PIN PAD
D2KMRG (15)     - Marca de PIN PAD
D2TCOM (10)     - Tipo de comunicación (GPRS, ETHERNET, etc.)
```text

#### Variables MPOS (Terminales Móviles)

```rpg
D2MPSER (15)    - Número de serie del MPOS (puede ser alfanumérico)
D2MPTERR (4,0)  - Número de terminal real asociado
nPos (2,0)      - Posición donde se encuentra "81" en código comercio
codCom (9,0)    - Código de comercio para validaciones MPOS
iExists (N)     - Indicador si existe registro MPOS: *ON/*OFF
nFlgSerAlf (1,0)- Flag serie alfanumérica: 0=No, 1=Sí
sSerieNew (15)  - Serie procesada/limpiada
```text

#### Variables de Equipos No Transaccionales

```rpg
D2RSER (15)     - Número de serie equipo no transaccional
D2RMOD (8)      - Modelo equipo no transaccional
D2RMRG (15)     - Marca equipo no transaccional
```text

#### Variables de Auditoría

```rpg
nFecact (8,0)   - Fecha actual (AAAAMMDD)
Anoact (4,0)    - Año actual
Mesact (2,0)    - Mes actual
Diaact (2,0)    - Día actual
nHora (6,0)     - Hora actual (HHMMSS)
TIPMOV (1)      - Tipo movimiento: 'I'=Insert, 'U'=Update, 'D'=Delete
USER (10)       - Usuario que ejecuta el programa
IOPGM (10)      - Nombre del programa ejecutándose
WSID (10)       - Identificador de estación de trabajo
```text

#### Variables de Validación

```rpg
*IN60-*IN99     - Indicadores de error/validación (60-99)
*IN90           - Indicador general de error
*IN92           - Indicador de operación exitosa
*IN82           - Indicador comercio es MPOS
*IN83           - Indicador comercio es PPPAAA
*IN86           - Indicador registro no encontrado
WMSG (70)       - Mensaje a mostrar en pantalla
```text

#### Variables de Subfile (Lista Paginada)

```rpg
SLN1 (4,0)      - Número de línea en subfile principal
SFLSIZ (4,0)    - Tamaño del subfile (cantidad de registros)
UBICA (4,0)     - Posición para ubicar cursor
COD (9,0)       - Código comercio en subfile
TIE (4,0)       - Tienda en subfile
TER (4,0)       - Terminal en subfile
```text

### Constantes Importantes

```rpg
KCDES = '8B62C863ABD3CF07'  - Clave DES para encriptación
PPPAAA = 253357              - Código facilitador especial
TERM_VIRTUAL = 9999          - Código terminal virtual
COM_MPOS = '81'              - Prefijo comercios MPOS
```text

---

## Análisis Detallado del Código

### BLOQUE 1: Especificaciones de Control y Archivos

```rpg
hdatfmt (*iso) datedit(*ymd)
```text

**Explicación:**
- Define formato de fecha ISO (AAAA-MM-DD) para todo el programa
- Establece edición de fechas en formato año-mes-día

**Concepto Clave:** En RPG IV formato fijo, la línea H (Header) configura opciones globales del programa.

---

```rpg
FMCFV030   UF A E           K DISK
FMCFV30LA  UF A E           K DISK
FMCFV30LD  UF A E           K DISK
```text

**Explicación:**
- **F** = Especificación de archivo
- **UF** = Update Full (permite leer, escribir, actualizar, eliminar)
- **A** = Arrival sequence (acceso por llegada, no solo por clave)
- **E** = Manejo de errores externo (no aborta si hay error)
- **K** = Keyed (archivo con clave, permite acceso directo)
- **DISK** = Archivo físico en disco

**MCFV030** es el archivo maestro principal de POS
**MCFV30LA/LD** son archivos de log (antes/después de cambios)

**Nota:** El sufijo "LA" significa "Log Antes" y "LD" significa "Log Después".

---

```rpg
FMCFV030e  UF A E           K DISK    prefix(d_)
FMCFV30ELA UF A E           K DISK    prefix(d_)
FMCFV30ELD UF A E           K DISK    prefix(d_)
```text

**Explicación:**
- **prefix(d_)** = Todos los campos del archivo se renombran con prefijo "d_"
- Ejemplo: Campo MDCOCO se accede como d_MDCOCO
- Esto evita conflictos de nombres cuando se usan múltiples archivos con campos similares

**MCFV030E** contiene datos específicos de MPOS (terminales móviles)

---

```rpg
FMCFV030F  UF A E           K DISK    PREFIX(F_)
FMCFV30FLA UF A E           K DISK    prefix(F_)
FMCFV30FLD UF A E           K DISK    prefix(F_)
```text

**Explicación:**
- Similar al bloque anterior pero con prefijo "F_"
- **MCFV030F** almacena datos de equipos no transaccionales (routers, modems)

---

```rpg
FMCLV030FA IF   E           K DISK    PREFIX(L_)
F                                     RENAME(RMCFV030F:LMCFV030F)
```text

**Explicación:**
- **IF** = Input Full (solo lectura)
- **RENAME** = Renombra el formato de registro de RMCFV030F a LMCFV030F
- Se usa para leer el mismo archivo físico con diferente nombre lógico

**Atención:** RENAME es necesario cuando se abre el mismo archivo físico dos veces en el mismo programa.

---

```rpg
FMCFM019I  UF   E           K DISK
FMCFV031   IF   E           K DISK
FMCFV032   IF   E           K DISK
FMCFV075   IF   E           K DISK
```text

**Explicación:**
- **MCFM019I** = Maestro de comercios (actualizable)
- **MCFV031** = Tabla de grupos de usuarios
- **MCFV032** = Tabla de modelos de equipos (POS, impresoras, PIN PAD)
- **MCFV075** = Tabla de parámetros y configuraciones

---

```rpg
FMCDI009   CF   E             WORKSTN
F                                     INFDS(FILEDS)
F                                     SFILE(SFL01:SLN1)
F                                     SFILE(SFLDEL:SLN2)
```text

**Explicación:**
- **CF** = Combined File (archivo combinado de entrada/salida)
- **WORKSTN** = Archivo de pantalla (display file)
- **INFDS(FILEDS)** = Estructura de datos con información del archivo (posición cursor, teclas función)
- **SFILE(SFL01:SLN1)** = Define subfile SFL01 con número de línea relativo SLN1
- Un **subfile** es una lista paginada de registros mostrados en pantalla

**Concepto Clave:** Los subfiles permiten mostrar múltiples registros en pantalla, similar a una tabla HTML o grid.

---

### BLOQUE 2: Estructuras de Datos (Data Structures)

```rpg
D PGSTAT         SDS
D  PROGST           *STATUS
D  IOPGM                  1     10
D  WSID                 244    253
D  USER                 254    263
```text

**Explicación:**
- **SDS** = System Data Structure (estructura de datos del sistema)
- **PROGST** = Estado del programa (códigos de error)
- **IOPGM** = Nombre del programa ejecutándose (posiciones 1-10 del SDS)
- **WSID** = Identificador de la estación de trabajo (posiciones 244-253)
- **USER** = Usuario que ejecuta el programa (posiciones 254-263)

**Nota:** El SDS es una estructura predefinida por el sistema que contiene información del entorno de ejecución.

---

```rpg
D T               S             60    DIM(5) CTDATA PERRCD(1)
D MSG             S             70    DIM(70) CTDATA PERRCD(1)
```text

**Explicación:**
- **S** = Standalone (variable independiente)
- **DIM(5)** = Array de 5 elementos
- **CTDATA** = Datos de compilación (se definen al final del código con **)
- **PERRCD(1)** = 1 registro por línea de datos

**T** contiene títulos de pantallas
**MSG** contiene mensajes de error/información (70 mensajes)

---

```rpg
d nPos            s              2  0
d codCom          s              9  0
d codComx         s              9a
d nroTerm         s              4  0
d iExists         s               n   inz(*off)
```text

**Explicación:**
- Variables para manejo de MPOS
- **nPos** = Posición donde se encuentra "81" en código de comercio
- **codCom** = Código de comercio numérico
- **codComx** = Código de comercio alfanumérico (para búsquedas)
- **iExists** = Indicador booleano (*on/*off) si existe registro

**Concepto Clave:** En RPG IV, el tipo 'N' representa un indicador booleano (*on = verdadero, *off = falso).

---

```rpg
d fecAct          s              8  0
d horAct          s              6  0
d sPgTipo         s              6A
d sPgCodi         s              6A
d nActTip         s              1  0 inz(*zeros)
```text

**Explicación:**
- **fecAct** = Fecha actual en formato numérico AAAAMMDD
- **horAct** = Hora actual en formato numérico HHMMSS
- **sPgTipo** = Tipo de parámetro para búsqueda en tabla MCFV075
- **sPgCodi** = Código de parámetro
- **nActTip** = Flag para actualizar tipo de comercio (0=No, 1=Sí)

---

```rpg
d dfecha          s               d
d sfechas         s             10a   Inz(*Blanks)
d tHora           s               t
d sHoras          s              8a   Inz(*Blanks)
```text

**Explicación:**
- **d** = Tipo fecha (date)
- **t** = Tipo hora (time)
- **dfecha** = Variable de fecha en formato nativo
- **sfechas** = Fecha convertida a cadena (AAAA-MM-DD)
- **tHora** = Variable de hora en formato nativo
- **sHoras** = Hora convertida a cadena (HH:MM:SS)

**Concepto Clave:** RPG IV tiene tipos de datos nativos para fecha/hora que facilitan cálculos y conversiones.

---

```rpg
d letras          s             27a   inz('ABCDEFGHIJKLMNÑOPQRSTUVWXYZ')
d ceros           s             27a   inz('000000000000000000000000000')
d COM_MPOS        c                   const('81')
```text

**Explicación:**
- **letras/ceros** = Cadenas para operación XLATE (traducir caracteres)
- Se usan para convertir series alfanuméricas a numéricas
- **COM_MPOS** = Constante que identifica comercios MPOS (prefijo "81")
- **c** = Constante (no puede cambiar en tiempo de ejecución)

---

```rpg
D                 DS
D  KEYMER                 1      9
D  MORG                   1      2P 0
D  MCTA                   3      7P 0
D  MREC                   8      9  0
```text

**Explicación:**
- **DS** = Data Structure (estructura de datos)
- Define campos superpuestos en memoria
- **KEYMER** ocupa posiciones 1-9 (9 bytes)
- **MORG** ocupa posiciones 1-2 (organización)
- **MCTA** ocupa posiciones 3-7 (cuenta)
- **MREC** ocupa posiciones 8-9 (registro)
- **P** = Packed decimal (formato comprimido, 2 dígitos por byte)

**Concepto Clave:** Las DS permiten ver los mismos datos de diferentes formas (overlay), útil para descomponer claves compuestas.

---

```rpg
D                 DS
D  FECARC                 1      8  0
D  FECARA                 1      4  0
D  FECARM                 5      6  0
D  FECARD                 7      8  0
```text

**Explicación:**
- Estructura para manejar fechas en formato archivo (AAAAMMDD)
- **FECARC** = Fecha completa (8 dígitos)
- **FECARA** = Año (posiciones 1-4)
- **FECARM** = Mes (posiciones 5-6)
- **FECARD** = Día (posiciones 7-8)

**Nota:** Permite acceder a partes de la fecha sin usar funciones de substring.

---

```rpg
D                 DS
D  FECPAN                 1      8  0
D  FECPAD                 1      2  0
D  FECPAM                 3      4  0
D  FECPAA                 5      8  0
```text

**Explicación:**
- Estructura para manejar fechas en formato pantalla (DDMMAAAA)
- **FECPAN** = Fecha completa (8 dígitos)
- **FECPAD** = Día (posiciones 1-2)
- **FECPAM** = Mes (posiciones 3-4)
- **FECPAA** = Año (posiciones 5-8)

**Atención:** Observe que el orden es diferente al formato archivo (día primero vs año primero).

---

```rpg
D FILEDS          ds
D    binlin             370    370
D    binpos             371    371
D BINARY          ds
D    binval               1      2B 0
```text

**Explicación:**
- **FILEDS** = Estructura de información del archivo de pantalla
- **binlin** = Posición 370 contiene línea del cursor (formato binario)
- **binpos** = Posición 371 contiene columna del cursor
- **BINARY** = Estructura auxiliar para convertir binario a decimal
- **B** = Tipo binario (2 bytes)

**Uso:** Permite detectar dónde hizo clic el usuario para activar ayuda contextual (F4).

---

```rpg
D KCDES           C                   CONST('8B62C863ABD3CF07')
D PPPAAA          C                   CONST(253357)
D TERM_VIRTUAL    C                   CONST(9999)
```text

**Explicación:**
- **KCDES** = Clave DES para encriptación (Working Key Single DES)
- **PPPAAA** = Código de facilitador especial (comercio 253357)
- **TERM_VIRTUAL** = Código de terminal virtual (no requiere serie física)

---

### BLOQUE 3: Módulo Manejador de Rutinas (Main Loop)

```rpg
C     *IN03         DOWEQ     '0'
C     NEXT          CASEQ     10            SUB10
C     NEXT          CASEQ     20            SUB20
C     NEXT          CASEQ     30            SUB30
C     NEXT          CASEQ     40            SUB40
C     NEXT          CASEQ     50            SUB50
C     NEXT          CASEQ     60            SUB60
C                   CAS                     *PSSR
C                   ENDCS
C                   ENDDO
```text

**Explicación:**
- **Bucle principal** del programa que se ejecuta mientras F3 (*IN03) no esté presionado
- **NEXT** es la variable de control que determina qué subrutina ejecutar
- **CASEQ** = Case Equal (si NEXT es igual a...)
- **SUB10** = Carga inicial de datos
- **SUB20** = Presenta subfile y captura opciones
- **SUB30** = Valida opciones seleccionadas
- **SUB40** = Procesa las opciones (modificar/eliminar/adicionar)
- **SUB50** = Maneja caso de archivo vacío
- ***PSSR** = Rutina de manejo de errores

**Concepto Clave:** Este es el patrón "State Machine" donde NEXT controla el flujo del programa.

---

```rpg
C                   CLOSE     *ALL
C                   MOVE      '1'           *INLR
C                   RETURN
```text

**Explicación:**
- **CLOSE *ALL** = Cierra todos los archivos abiertos
- **MOVE '1' *INLR** = Activa indicador LR (Last Record = fin de programa)
- **RETURN** = Retorna al programa llamador o al sistema

**Nota:** *INLR='1' libera recursos y cierra archivos automáticamente.

---

### BLOQUE 4: SUB10 - Carga Inicial

```rpg
C     SUB10         BEGSR
C                   Z-ADD     *ZEROS        SLN1              4 0
C                   Z-ADD     *ZEROS        SFLSIZ            4 0
C                   MOVE      IOPGM         SCNID
```text

**Explicación:**
- **BEGSR** = Begin Subroutine (inicio de subrutina)
- **Z-ADD** = Zero and Add (pone cero y suma, equivale a asignar)
- **SLN1** = Número de línea del subfile (se inicializa en 0)
- **SFLSIZ** = Tamaño del subfile (cantidad de registros cargados)
- **SCNID** = Identificador de pantalla (se copia nombre del programa)

---

```rpg
C     ADDDEL        IFEQ      'S'
C                   MOVE      'N'           ADDDEL
C                   ELSE
C                   Z-ADD     *ZEROS        MCCOCO
C                   Z-ADD     *ZEROS        MCTIEN
C                   Z-ADD     *ZEROS        MCTERM
C                   ENDIF
```text

**Explicación:**
- **ADDDEL** = Flag que indica si se viene de adicionar/eliminar
- Si es 'S', mantiene la posición actual (no resetea claves)
- Si es 'N', resetea las claves de búsqueda a cero (empieza desde el principio)

**Concepto Clave:** Esto permite que después de adicionar/eliminar, el usuario vuelva a la misma posición en la lista.

---

```rpg
C                   EXSR      RUTAVA
C     SFLSIZ        IFEQ      *ZEROS
C                   Z-ADD     50            NEXT
C                   ELSE
C                   Z-ADD     1             SLN1
C                   Z-ADD     1             UBICA
C                   Z-ADD     20            NEXT
C                   ENDIF
C                   ENDSR
```text

**Explicación:**
- **EXSR RUTAVA** = Ejecuta subrutina RUTAVA (carga registros en subfile)
- Si SFLSIZ = 0 (no hay registros), va a SUB50 (NEXT=50)
- Si hay registros, posiciona en línea 1 y va a SUB20 (NEXT=20)

---

### BLOQUE 5: SUB20 - Presenta Subfile

```rpg
C     SUB20         BEGSR
C                   MOVE      *BLANKS       SITUAR
C                   SETON                                        5253
C                   WRITE     HEADER
C                   WRITE     FOOTER
C                   WRITE     MSG00
C                   EXFMT     SFLCTL01
C                   EXSR      CLRMSG
```text

**Explicación:**
- **SITUAR** = Campo para posicionamiento de búsqueda (se limpia)
- **SETON 5253** = Activa indicadores 52 y 53 (controlan visualización)
- **WRITE HEADER** = Escribe encabezado de pantalla
- **WRITE FOOTER** = Escribe pie de pantalla
- **WRITE MSG00** = Escribe área de mensajes
- **EXFMT SFLCTL01** = Muestra pantalla de control del subfile y espera entrada
- **EXSR CLRMSG** = Limpia mensajes después de mostrar

**Concepto Clave:** EXFMT = Execute Format (muestra pantalla y espera que el usuario presione Enter o una tecla de función).

---

```rpg
C                   SELECT
C                   WHEN      *IN94
C     SFLSIZ        CHAIN     SFL01                              99
C  N99              Z-ADD     COD           MCCOCO
C  N99              Z-ADD     TIE           MCTIEN
C  N99              Z-ADD     TER           MCTERM
C  N55              EXSR      RUTAVA
```text

**Explicación:**
- **SELECT/WHEN/ENDSL** = Estructura de selección múltiple (como switch/case)
- ***IN94** = Indicador activado cuando usuario presiona ROLL UP (avanzar página)
- **CHAIN SFLSIZ SFL01** = Lee el último registro del subfile
- **N99** = Indicador negado (si NO es 99, es decir, si encontró el registro)
- Guarda las claves del último registro y ejecuta RUTAVA para cargar la siguiente página

**Atención:** ROLL UP permite navegar hacia adelante en la lista de registros.

---

```rpg
C                   WHEN      *IN95
C     1             CHAIN     SFL01                              99
C  N99              Z-ADD     COD           MCCOCO
C  N99              Z-ADD     TIE           MCTIEN
C  N99              Z-ADD     TER           MCTERM
C                   EXSR      RUTRET
```text

**Explicación:**
- ***IN95** = Indicador activado cuando usuario presiona ROLL DOWN (retroceder página)
- **CHAIN 1 SFL01** = Lee el primer registro del subfile
- Guarda las claves y ejecuta RUTRET (rutina de retroceso)

---

```rpg
C                   WHEN      *IN45 AND SITUAR <> *ZEROS
C                   Z-ADD     SITUAR        MCCOCO
C                   Z-ADD     *ZEROS        MCTIEN
C                   Z-ADD     *ZEROS        MCTERM
C                   MOVE      '0'           *IN15
C                   Z-ADD     1             UBICA
C                   EXSR      RUTAVA
```text

**Explicación:**
- ***IN45** = Indicador de posicionamiento (usuario ingresó código en campo SITUAR)
- Toma el código ingresado y lo usa como clave de búsqueda
- Resetea tienda y terminal a cero (busca desde el primer terminal de ese comercio)
- Recarga el subfile desde esa posición

**Concepto Clave:** Permite al usuario "saltar" a un comercio específico sin navegar página por página.

---

```rpg
C                   WHEN      *IN05
C                   Z-ADD     10            NEXT
```text

**Explicación:**
- ***IN05** = Indicador de F5 (Refresh/Actualizar)
- Vuelve a SUB10 para recargar todo desde el principio

---

```rpg
C                   WHEN      *IN09
C                   EXSR      SRTERMINALES
```text

**Explicación:**
- ***IN09** = Indicador de F9 (función especial)
- Llama a programa MCCI170 para mantenimiento de terminales de corresponsalía IBK

---

```rpg
C                   WHEN      *IN13
C                   Z-ADD     1             SLN1
C                   Z-ADD     *ZEROS        OPCSAV
C     OPCSAV        DOWEQ     *ZEROS
C                   READC     SFL01                                  99
C                   MOVE      OPCION        OPCSAV            1 0
C                   ENDDO
```text

**Explicación:**
- ***IN13** = Indicador de F13 (repetir opción)
- **READC** = Read Changed (lee solo registros modificados del subfile)
- Busca el primer registro con opción ingresada y guarda esa opción en OPCSAV

---

```rpg
C     *IN99         IFEQ      '0'
C     SLN1          DOWLE     SFLSIZ
C     SLN1          CHAIN     SFL01                              98
C                   Z-ADD     OPCSAV        OPCION
C                   UPDATE    SFL01
C                   ADD       1             SLN1
C                   ENDDO
C                   ENDIF
```text

**Explicación:**
- Si encontró una opción, recorre TODOS los registros del subfile
- Asigna la misma opción a todos los registros
- **UPDATE SFL01** = Actualiza el registro en el subfile

**Concepto Clave:** Permite aplicar la misma acción (ej: eliminar) a múltiples registros de una vez.

---

```rpg
C                   WHEN      *IN06
C                   MOVE      *OFF          *IN92
C                   SETON                                        18
C                   EXSR      CLEAR
C                   SETOFF                                       18
C                   MOVE      0             PLZPLZ
C                   EXSR      RUTADD
```text

**Explicación:**
- ***IN06** = Indicador de F6 (Adicionar)
- **SETON 18** = Activa indicador 18 (modo adición)
- **EXSR CLEAR** = Limpia campos de pantalla
- **EXSR RUTADD** = Ejecuta rutina de adición

---

```rpg
C                   WHEN      *IN10
C                   MOVE      '1'           *IN15
```text

**Explicación:**
- ***IN10** = Indicador de F10 (función especial)
- Activa indicador 15 (propósito específico del programa)

---

```rpg
C                   WHEN      *IN01
C                   EXSR      RUTAYU
```text

**Explicación:**
- ***IN01** = Indicador de F1 (Ayuda)
- Muestra pantallas de ayuda

---

```rpg
C                   OTHER
C                   Z-ADD     30            NEXT
C                   ENDSL
C                   ENDSR
```text

**Explicación:**
- **OTHER** = Caso por defecto (si no es ninguna tecla especial)
- Va a SUB30 para validar opciones ingresadas

---

### BLOQUE 6: SUB30 - Validación de Opciones

```rpg
C     SUB30         BEGSR
C                   MOVE      '0'           *IN90
C                   READC     SFL01                                  99
```text

**Explicación:**
- **READC** = Lee solo registros modificados del subfile
- ***IN90** = Indicador de error (se inicializa en '0' = sin error)

---

```rpg
C     *IN99         DOWEQ     '0'
C                   IF        OPCION <> 0 AND OPCION <> 2 AND
C                             OPCION <> 4 AND OPCION <> 7
C                   MOVE      '1'           *IN90
C                   MOVE      '1'           *IN78
C                   Z-ADD     SLN1          UBICA
C                   MOVEL     MSG(3)        WMSG
C                   ENDIF
```text

**Explicación:**
- Valida que la opción sea válida: 0 (ninguna), 2 (modificar), 4 (eliminar), 7 (duplicar)
- Si es inválida, activa *IN90 (error) y *IN78 (resalta campo)
- Guarda posición del error en UBICA
- Carga mensaje de error MSG(3)

**Nota:** Las opciones válidas son: 2=Actualizar, 4=Eliminar, 7=Duplicar.

---

```rpg
C                   UPDATE    SFL01
C                   MOVE      '0'           *IN78
C                   READC     SFL01                                  99
C                   ENDDO
```text

**Explicación:**
- Actualiza el registro del subfile (con indicador de error si aplica)
- Apaga indicador 78
- Lee siguiente registro modificado

---

```rpg
C  N90              Z-ADD     40            NEXT
C   90              Z-ADD     20            NEXT
C                   ENDSR
```text

**Explicación:**
- Si NO hay error (*IN90='0'), va a SUB40 (procesar opciones)
- Si hay error (*IN90='1'), vuelve a SUB20 (mostrar pantalla con error)

---

### BLOQUE 7: SUB40 - Procesar Opciones

```rpg
C     SUB40         BEGSR
C     *IN20         IFEQ      '1'
C                   MOVEA     *ZEROS        *IN
C                   MOVE      '1'           *IN20
C                   ELSE
C                   MOVEA     *ZEROS        *IN
C                   END
```text

**Explicación:**
- **MOVEA** = Move Array (mueve a todos los indicadores)
- Si *IN20 está activo, lo mantiene; si no, apaga todos los indicadores
- Esto resetea el estado de la pantalla

---

```rpg
C                   MOVE      '1'           *IN54
C                   WRITE     CTLDEL
C                   MOVE      '0'           *IN54
C                   Z-ADD     *ZEROS        SIZE              4 0
C                   Z-ADD     *ZEROS        SLN2              4 0
C                   MOVE      '0'           ERASE             1
```text

**Explicación:**
- ***IN54** = Indicador para control de subfile de eliminación
- **WRITE CTLDEL** = Escribe control del subfile de eliminación
- Inicializa variables de control

---

```rpg
C                   ADD       1             UBICA
C                   ADD       1             SLN1
C                   READC     SFL01                                  99
C                   DOW       NOT *IN99 AND NOT *IN03 AND NOT *IN12
C     OPCION        CASEQ     2             RUTACT                   92
C     OPCION        CASEQ     4             RUTELI
C     OPCION        CASEQ     7             RUTADD                   92
C                   ENDCS
C                   READC     SFL01                                  99
C                   ENDDO
```text

**Explicación:**
- Lee registros modificados del subfile
- Según la opción, ejecuta:
  - **OPCION=2** → RUTACT (actualizar/modificar)
  - **OPCION=4** → RUTELI (eliminar)
  - **OPCION=7** → RUTADD (duplicar)
- ***IN92** se activa si la operación fue exitosa

---

```rpg
C     *IN92         IFEQ      *ON
C                   Z-ADD     d1cest        MCCOCO
C                   Z-ADD     TIENDA        MCTIEN
C                   Z-ADD     TERMIN        MCTERM
C                   ENDIF
C                   Z-ADD     10            NEXT
C                   ENDSR
```text

**Explicación:**
- Si hubo modificación/duplicación exitosa (*IN92=*ON)
- Guarda las claves del registro procesado para reposicionar
- Vuelve a SUB10 para recargar el subfile

---

### BLOQUE 8: SUB50 - Archivo Vacío

```rpg
C     SUB50         BEGSR
C                   MOVEA     *ZEROS        *IN
C                   MOVE      '1'           *IN52
C                   DOW       NOT *IN06 AND NOT *IN03 AND NOT *IN12
C                   MOVEL     *BLANKS       SITUAR
C                   WRITE     HEADER
C                   WRITE     NODATA
C                   WRITE     FOOTER
C                   WRITE     MSG00
C                   EXFMT     SFLCTL01
C                   EXSR      CLRMSG
```text

**Explicación:**
- Se ejecuta cuando no hay registros en el archivo
- Muestra pantalla con mensaje "NODATA" (sin datos)
- Espera que usuario presione F6 (adicionar), F3 (salir) o F12 (cancelar)

---

```rpg
C     *IN12         IFEQ      '1'
C                   Z-ADD     10            NEXT
C                   ENDIF
C     *IN06         IFEQ      '1'
C                   SETON                                        18
C                   EXSR      CLEAR
C                   SETOFF                                       18
C                   EXSR      RUTADD
C                   MOVE      '1'           *IN06
C                   ENDIF
C                   ENDDO
C                   ENDSR
```text

**Explicación:**
- Si presiona F12, vuelve a SUB10 (intentar recargar)
- Si presiona F6, ejecuta RUTADD para adicionar el primer registro

---

### BLOQUE 9: @AutoGen - Autogenerar Código de Terminal

```rpg
c     @AutoGen      begsr
c                   If        OPCION =*Zeros
c                   z-add     1             nVal              4 0
c                   eval      nCon += 1
c                   if        nCon = 1 and TERMIN=*Zeros
```text

**Explicación:**
- Esta subrutina autogenera el código de terminal cuando es cero
- **nVal** = Valor candidato para el nuevo terminal (empieza en 1)
- **nCon** = Contador de ejecuciones (solo ejecuta la primera vez)
- Solo se ejecuta si TERMIN está en ceros

---

```rpg
c     d1cest        setll     mcfv030
c     d1cest        reade(n)  mcfv030
c                   dow       not %eof(mcfv030)
c                   If        mcterm = 1
c                   Eval      D1CESD = MCCESD
c                   Endif
```text

**Explicación:**
- **SETLL** = Posiciona en el primer registro del comercio
- **READE** = Lee registros del mismo comercio
- Si encuentra terminal 1, copia el código de comercio equivalente en dólares

---

```rpg
c                   if        mcterm = nVal
c                   eval      nVal += 1
c                   else
c                   if        mcterm > nVal
c                   leave
c                   endif
c                   endif
c     d1cest        reade(n)  mcfv030
c                   enddo
c                   z-add     nVal          TERMIN
```text

**Explicación:**
- Busca el primer número de terminal disponible
- Si encuentra un terminal con el número candidato (nVal), incrementa nVal
- Si encuentra un terminal con número mayor, significa que nVal está libre (sale del bucle)
- Asigna el número encontrado a TERMIN

**Concepto Clave:** Esto genera automáticamente números de terminal secuenciales, llenando "huecos" si existen.

---

```rpg
c                   endif
c                   endif
c                   endif
C                   movel     MENCOM        NOMPOS
C                   movel     MEDIST        LOCALI
c                   endsr
```text

**Explicación:**
- Copia nombre del comercio (MENCOM) a ubicación del POS (NOMPOS)
- Copia distrito (MEDIST) a localidad (LOCALI)
- Esto pre-llena campos con datos del comercio

---

### BLOQUE 10: RUTADD - Adición de Registros

```rpg
C     RUTADD        BEGSR
C     *IN92         IFEQ      '0'
C                   MOVEL     '0'           *IN90
C                   MOVEL     T(1)          TITULO
C                   MOVE      *ZEROS        *IN
C                   MOVE      '0'           *IN12
C                   MOVE      '0'           *IN30
c                   z-add     0             nCon
C                   SETON                                            60
C                   ELSE
C                   MOVE      'S'           ADDDEL
C                   MOVEL     T(4)          TITULO
C                   END
```text

**Explicación:**
- Si *IN92='0', es una adición normal (título "MATRICULA DE REGISTROS")
- Si *IN92='1', es una duplicación (título "DUPLICACION DE REGISTROS")
- **ADDDEL='S'** indica que viene de adicionar/duplicar (para mantener posición)
- Activa *IN60 (modo adición)

---

```rpg
C     *IN12         DOWEQ     '0'
C     SLN1          IFEQ      *ZEROS
C                   WRITE     NODATA
C                   MOVEA     '10'          *IN(52)
C                   ELSE
C                   MOVEA     '11'          *IN(52)
C                   ENDIF
```text

**Explicación:**
- Bucle que se ejecuta hasta que usuario presione F12
- Si no hay registros en subfile (SLN1=0), muestra "NODATA"
- Activa indicadores 52 y 53 para controlar visualización

---

```rpg
C                   Z-ADD     1             UBICA
C                   Z-ADD     F             FECHAI
C     *IN92         IFEQ      '1'
C                   EXSR      RUTMAW
C                   END
```text

**Explicación:**
- Posiciona cursor en línea 1
- Carga fecha actual en campo FECHAI
- Si es duplicación (*IN92='1'), ejecuta RUTMAW para cargar datos del registro original

---

```rpg
C                   WRITE     HEADER
C                   WRITE     MSG00
C                   EXFMT     IMG01
C                   EXSR      CLRMSG
C                   MOVE      '0'           *IN90
```text

**Explicación:**
- Muestra pantalla IMG01 (pantalla de adición/modificación)
- **EXFMT** espera que usuario ingrese datos
- Limpia mensajes y resetea indicador de error

---

```rpg
C     *IN12         IFEQ      '1'
C     SFLSIZ        IFEQ      *ZEROS
C                   MOVE      '1'           *IN90
C                   Z-ADD     50            NEXT
C                   ELSE
C                   MOVE      '1'           *IN90
C                   Z-ADD     20            NEXT
C                   ENDIF
C                   ENDIF
```text

**Explicación:**
- Si usuario presiona F12 (cancelar)
- Si no hay registros, va a SUB50 (pantalla vacía)
- Si hay registros, vuelve a SUB20 (lista de registros)

---

```rpg
C     *IN04         IFEQ      '1'
C                   CALL      'MCPI009A'
C                   ENDIF
```text

**Explicación:**
- Si usuario presiona F4 (ayuda)
- Llama a programa MCPI009A (consulta de códigos de grupo)

---

```rpg
C     *IN93         IFEQ      '0'
C                   MOVE      'A'           ACC               1
C                   EXSR      RUTCHK
C     *IN90         IFEQ      '0'
C     *IN93         ANDEQ     '0'
c                   EXSR      SRIMG02
```text

**Explicación:**
- Si no presionó F12 (*IN93='0')
- Ejecuta RUTCHK con ACC='A' (modo adición) para validar datos
- Si no hay errores (*IN90='0'), muestra pantalla IMG02 (datos adicionales)

---

```rpg
C                   CLEAR                   RMCFV30
C                   EXSR      RUTMWA
C                   MOVEL     USER          MCUCRE
c                   MOVE      *DATE         MCFCRE
C                   TIME                    MCHCRE
C                   MOVEL     KCDES         MWRKSD
C                   WRITE     RMCFV30
```text

**Explicación:**
- **CLEAR RMCFV30** = Limpia el registro
- **EXSR RUTMWA** = Mueve datos de pantalla a archivo
- Graba datos de auditoría:
  - **MCUCRE** = Usuario que creó
  - **MCFCRE** = Fecha de creación
  - **MCHCRE** = Hora de creación
  - **MWRKSD** = Clave DES
- **WRITE RMCFV30** = Escribe el nuevo registro

---

```rpg
c                   Exsr      SbrFecReg
c                   eval      TIPMOV='I'
C                   EXSR      GrbLogD30
c                   Eval      pClave1=%editc(MCCOCO:'X')
c                   Eval      pClave2=%editc(MCTIEN:'X')
c                   Eval      pClave3=%editc(MCTERM:'X')
c                   Eval      pClave4='MCFV030'
c                   Eval      pTipMov='W'
c                   Eval      pTabla1='MCFV030'
c                   exsr      sbrGralog
```text

**Explicación:**
- **SbrFecReg** = Obtiene fecha/hora actual
- **TIPMOV='I'** = Tipo movimiento Insert (inserción)
- **GrbLogD30** = Graba log en tabla MCFV30LD (valores después)
- Prepara parámetros para log general:
  - **pClave1/2/3** = Claves del registro (comercio, tienda, terminal)
  - **pTipMov='W'** = Tipo movimiento Write
- **sbrGralog** = Llama a programa IZPA170 para grabar log centralizado

**Concepto Clave:** Se graban múltiples logs: uno específico de la tabla (MCFV30LD) y uno centralizado (IZPA170).

---

```rpg
c                   exsr      srGrabTMpos
c                   exsr      srGrabNTran
c                   Exsr      Homologar
```text

**Explicación:**
- **srGrabTMpos** = Graba datos de MPOS en tabla MCFV030E
- **srGrabNTran** = Graba datos de equipos no transaccionales en tabla MCFV030F
- **Homologar** = Sincroniza datos con otras tablas relacionadas

---

```rpg
C                   EXSR      CLEAR
C                   MOVEL     MSG(5)        WMSG
C                   SETON                                            60
C                   EXSR      RUTAVA
```text

**Explicación:**
- Limpia campos de pantalla
- Muestra mensaje de éxito MSG(5) = "Registro Adicionado..."
- Recarga el subfile para mostrar el nuevo registro

---

### BLOQUE 11: RUTACT - Actualización de Registros

```rpg
C     RUTACT        BEGSR
C                   MOVEA     *ZEROS        *IN
C                   SETON                                        6330
C                   SETOFF                                       90
C                   MOVE      '0'           GRABA             1
C                   MOVEL     T(2)          TITULO
```text

**Explicación:**
- Resetea indicadores
- Activa *IN63 y *IN30 (controles de pantalla)
- **GRABA='0'** = Indicador de grabación exitosa (inicialmente no)
- Carga título "MODIFICACION DE REGISTROS"

---

```rpg
C                   Z-ADD     COD           MCCOCO
C                   Z-ADD     TIE           MCTIEN
C                   Z-ADD     TER           MCTERM
C     KEY1          CHAIN(N)  RMCFV30                            99
```text

**Explicación:**
- Toma las claves del registro seleccionado en el subfile (COD, TIE, TER)
- **CHAIN(N)** = Lee el registro sin bloquear el archivo
- ***IN99** se activa si no encuentra el registro

---

```rpg
C                   DOW       NOT *IN99 AND NOT *IN03 AND NOT *IN12
c                                       AND GRABA = '0'
C     *IN90         IFEQ      '0'
C                   EXSR      RUTMAW
C                   ENDIF
```text

**Explicación:**
- Bucle que se ejecuta mientras:
  - Registro existe (*IN99='0')
  - No presiona F3 (*IN03='0')
  - No presiona F12 (*IN12='0')
  - No se ha grabado (GRABA='0')
- **RUTMAW** = Mueve datos del archivo a la pantalla (carga datos actuales)

---

```rpg
C                   WRITE     HEADER
C                   WRITE     MSG00
C                   EXFMT     IMG01
C                   EXSR      CLRMSG
C                   MOVE      'M'           ACC
C   04              CALL      'MCPI009A'
C                   EXSR      RUTCHK
```text

**Explicación:**
- Muestra pantalla IMG01 con datos actuales
- Si presiona F4, llama a ayuda
- **RUTCHK** con ACC='M' (modo modificación) valida cambios

---

```rpg
C                   IF        NOT *IN93 AND NOT *IN90
C                   EXSR      SRIMG02
C                   IF        NOT *IN90
C     KEY1          CHAIN     RMCFV30                            99
c                   Exsr      SbrFecReg
c                   eval      TIPMOV='U'
C                   EXSR      GrbLogA30
```text

**Explicación:**
- Si no hay errores, muestra pantalla IMG02 (datos adicionales)
- **CHAIN** = Lee el registro nuevamente (ahora con bloqueo para actualizar)
- **TIPMOV='U'** = Tipo movimiento Update
- **GrbLogA30** = Graba log ANTES de modificar (valores originales)

---

```rpg
C  N99              EXSR      RUTMWA
C                   MOVEL     USER          MCUMOD
c                   MOVE      *DATE         MCFMOD
C                   TIME                    MCHMOD
C                   UPDATE    RMCFV30
C                   EXSR      GrbLogD30
```text

**Explicación:**
- **RUTMWA** = Mueve datos de pantalla a archivo (valores nuevos)
- Graba datos de auditoría de modificación:
  - **MCUMOD** = Usuario que modificó
  - **MCFMOD** = Fecha de modificación
  - **MCHMOD** = Hora de modificación
- **UPDATE** = Actualiza el registro en el archivo
- **GrbLogD30** = Graba log DESPUÉS de modificar (valores nuevos)

**Concepto Clave:** Se graban dos logs: uno con valores originales (ANTES) y otro con valores nuevos (DESPUÉS).

---

```rpg
c                   Eval      pClave1=%editc(MCCOCO:'X')
c                   Eval      pClave2=%editc(MCTIEN:'X')
c                   Eval      pClave3=%editc(MCTERM:'X')
c                   Eval      pTipMov='U'
c                   Eval      pTabla1='MCFV030'
c                   exsr      sbrGralog
c                   exsr      srGrabTMpos
c                   exsr      srGrabNTran
c                   Exsr      Homologar
C                   MOVEL     '1'           GRABA
```text

**Explicación:**
- Graba log centralizado con tipo 'U' (Update)
- Actualiza tablas relacionadas (MPOS, equipos no transaccionales)
- Ejecuta homologación (sincroniza con otras tablas)
- **GRABA='1'** = Marca que la grabación fue exitosa (sale del bucle)

---

```rpg
C                   Z-ADD     SLN1          UBICA
C                   MOVE      ' '           OPCION
C                   UPDATE    SFL01
C                   FEOD      MCFV030
C                   SETON                                        92
C                   MOVE      'S'           ADDDEL
C                   ENDSR
```text

**Explicación:**
- Guarda posición del registro modificado (UBICA)
- Limpia la opción en el subfile
- **UPDATE SFL01** = Actualiza el registro en el subfile
- **FEOD** = Force End of Data (libera bloqueos del archivo)
- ***IN92='1'** = Indica operación exitosa
- **ADDDEL='S'** = Mantiene posición al recargar

---

### BLOQUE 12: RUTELI - Eliminación de Registros

```rpg
c     RUTELI        BEGSR
c                   Movea     *Zeros        *IN
c                   Seton                                        6330
c                   Setoff                                       90
c                   Move      'N'           ADDDEL            1
```text

**Explicación:**
- Resetea indicadores
- Activa *IN63 y *IN30
- **ADDDEL='N'** = No mantiene posición (recarga desde el principio)

---

```rpg
c                   Z-ADD     COD           MCCOCO
c                   Z-ADD     TIE           MCTIEN
c                   Z-ADD     TER           MCTERM
c     KEY1          Chain     RMCFV30                            99
c     *IN99         IfEq      '0'
c                   Eval      pClave1=%editc(MCCOCO:'X')
c                   Eval      pClave2=%editc(MCTIEN:'X')
c                   Eval      pClave3=%editc(MCTERM:'X')
c                   Delete    RMCFV30
```text

**Explicación:**
- Lee el registro a eliminar
- Si existe (*IN99='0')
- Prepara claves para log
- **DELETE RMCFV30** = Elimina el registro del archivo principal

---

```rpg
c                   Eval      pTipMov='D'
c                   Eval      pTabla1='MCFV030'
c                   exsr      sbrGralog
c                   Eval      codcom = COD
c                   Exsr      srVal_MPos
```text

**Explicación:**
- Graba log con tipo 'D' (Delete)
- **srVal_MPos** = Valida si es comercio MPOS o PPPAAA (activa *IN82 o *IN83)

---

```rpg
c                   If        *in82 or *in83
c                   Eval      d_MDCOCO = COD
c                   Eval      d_MDTIEN = MCTIEN
c                   Eval      d_MDTERM = MCTERM
c     kmcfv30e      Chain     mcfv030e
c                   If        %Found(mcfv030e)
c                   Eval      pClave1=%editc(d_MDCOCO:'X')
c                   Eval      pClave2=%editc(d_MDTIEN:'X')
c                   Eval      pClave3=%editc(d_MDTERM:'X')
c                   Delete    rmcfv030e
c                   Eval      pTipMov='D'
c                   Eval      pTabla1='MCFV030E'
c                   exsr      sbrGralog
c                   Exsr      sbrActivaSerie
c                   EndIf
```text

**Explicación:**
- Si es MPOS o PPPAAA, busca registro en tabla MCFV030E
- Si existe, lo elimina y graba log
- **sbrActivaSerie** = Activa la serie en activo fijo (la desvincula del comercio)

**Concepto Clave:** Al eliminar un POS, se debe desvincularlo del activo fijo para que pueda reasignarse.

---

```rpg
c                   Eval      f_MRCOCO = COD
c                   Eval      f_MRTIEN = MCTIEN
c                   Eval      f_MRTERM = MCTERM
c     kmcfv30f      Chain     mcfv030f
c                   If        %Found(mcfv030f)
c                   Eval      pClave1=%editc(f_MRCOCO:'X')
c                   Eval      pClave2=%editc(f_MRTIEN:'X')
c                   Eval      pClave3=%editc(f_MRTERM:'X')
c                   Delete    rmcfv030f
c                   Eval      pTipMov='D'
c                   Eval      pTabla1='MCFV030F'
c                   exsr      sbrGralog
c                   Exsr      sbrActivaSerie
c                   EndIf
```text

**Explicación:**
- Similar al bloque anterior pero para equipos no transaccionales (tabla MCFV030F)
- Elimina registro y graba log
- Activa serie en activo fijo

---

```rpg
c                   Exsr      sbrUpdest
c                   Move      'S'           ADDDEL
c                   End
c                   FEOD      MCFV030
c                   ENDSR
```text

**Explicación:**
- **sbrUpdest** = Actualiza estado del comercio (Venta/Alquiler)
- **ADDDEL='S'** = Mantiene posición (aunque se eliminó, para mostrar siguiente)
- **FEOD** = Libera bloqueos

---

### BLOQUE 13: sbrUpdest - Actualizar Estado Comercio

```rpg
c     sbrUpdest     BegSr
c                   Eval      pComercio = %Editc(COD:'X')
c                   Call      'MCPI009Z'
c                   parm                    pComercio         9
c                   parm      ' '           pTipOpe           1
```text

**Explicación:**
- Llama a programa MCPI009Z que determina el estado del comercio
- **pTipOpe** retorna: 'V'=Venta, 'Q'=Alquiler

---

```rpg
c     MCCOCO        Chain     MCFM027
c                   If        %Found(MCFM027)
c                   If        co_MEFIL2 <> pTipOpe
c                   Eval      co_MEFIL2 = pTipOpe
c                   Update    RMCFM027
c                   EndIf
c                   EndIf
c                   EndSr
```text

**Explicación:**
- Busca el comercio en tabla MCFM027
- Si el estado cambió (co_MEFIL2 diferente de pTipOpe)
- Actualiza el estado y graba

**Concepto Clave:** Al eliminar un terminal, puede cambiar el estado del comercio (ej: de "Venta" a "Alquiler" si ya no tiene equipos en venta).

---

### BLOQUE 14: sbrActivaSerie - Activar Serie Desvinculada

```rpg
c     sbrActivaSerieBegSr
c     d_MDSERM      Chain     AKLM001A
c                   If        %found(AKLM001A)
c                   If        af_CSIAC = 'Q'
c                   Exsr      SbrFecReg
c                   Eval      af_TIPMOV = ''
c                   Exsr      GrabaLogIni
c                   Eval      af_CSIAC= 'A'
c                   Update    RAFITEM
c                   Eval      af_TIPMOV = 'U'
c                   Exsr      GrabaLogFin
c                   endif
c                   endif
c                   EndSr
```text

**Explicación:**
- Busca la serie en activo fijo (AKLM001A)
- Si está en estado 'Q' (Asignado/Quitado)
- Graba log ANTES (GrabaLogIni)
- Cambia estado a 'A' (Activo/Disponible)
- Actualiza registro
- Graba log DESPUÉS (GrabaLogFin)

**Concepto Clave:** Esto permite que el equipo pueda reasignarse a otro comercio.

---

### BLOQUE 15: RUTCHK - Validación de Datos

```rpg
C     RUTCHK        BEGSR
C                   MOVE      '0'           *IN90
C     PLZPLZ        IFNE      1
C                   Z-ADD     105           MORG
C                   Z-ADD     1             MREC
C                   Z-ADD     d1cest        MCTA
C     d1cest        CHAIN(n)  mcfm019i                           86
```text

**Explicación:**
- **RUTCHK** = Rutina de chequeo/validación
- ***IN90='0'** = Sin errores (inicialmente)
- Si no es Jockey Plaza (PLZPLZ<>1)
- Construye clave para buscar comercio:
  - **MORG=105** = Organización
  - **MREC=1** = Registro
  - **MCTA** = Código de comercio
- **CHAIN(n)** = Busca comercio sin bloquear
- ***IN86** se activa si no existe

---

```rpg
C                   IF        *IN86
C                   SETON                                        9060
C                   MOVEA     '00000000'    *IN(61)
C                   MOVEA     '000000000'   *IN(69)
C                   MOVEL     MSG(20)       WMSG
C                   GOTO      FINCHK
```text

**Explicación:**
- Si comercio no existe (*IN86='1')
- Activa *IN90 (error general) y *IN60 (error en campo específico)
- Apaga indicadores 61-68 y 69-77 (limpia otros errores)
- Carga mensaje MSG(20) = "Código de Comercio no Existe..."
- **GOTO FINCHK** = Salta al final de la subrutina (sale con error)

**Atención:** GOTO debe usarse con cuidado; aquí es apropiado para salir inmediatamente al detectar error crítico.

---

```rpg
C                   ELSE
C                   Eval      rucComer = MERUCE
c  N92              exsr      @autogen
C                   z-add     0             Moneda
C                   select
C                   when      memone='604'
C                   Z-add     1             Moneda
C                   when      memone='840'
C                   Z-add     2             Moneda
C                   endsl
C                   ENDIF
```text

**Explicación:**
- Si comercio existe:
- Guarda RUC del comercio (MERUCE)
- Si no es duplicación (*IN92='0'), ejecuta @autogen (autogenera terminal)
- Determina moneda según código:
  - **604** = Soles (Moneda=1)
  - **840** = Dólares (Moneda=2)

---

```rpg
C                   IF        ACC = 'A' AND *IN90 = '0'
C                   IF        PLZPLZ = 0  AND d1cest = *ZEROS
C                   SETON                                        9060
C                   MOVEA     '00000000'    *IN(61)
C                   MOVEA     '000000000'   *IN(69)
C                   MOVEL     MSG(9)        WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Si es adición (ACC='A') y no hay errores previos
- Si no es Jockey Plaza (PLZPLZ=0) y código comercio es cero
- Activa error con mensaje MSG(9) = "Ingrese el CODIGO del COMERCIO"

---

```rpg
C                   Z-ADD     d1cest        MCCOCO
C                   Z-ADD     TIENDA        MCTIEN
C                   Z-ADD     TERMIN        MCTERM
C     KEY1          CHAIN(N)  MCFV030                            85
C     *IN85         IFEQ      '0'
C                   SETON                                        9060
C                   MOVEA     '00000000'    *IN(61)
C                   MOVEA     '0000'        *IN(69)
C                   MOVEL     MSG(6)        WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida que el registro no exista (para evitar duplicados)
- **CHAIN(N)** busca la combinación comercio+tienda+terminal
- Si ***IN85='0'** (encontró el registro), es un error
- Mensaje MSG(6) = "Codigo, Tienda y Terminal ya EXISTEN..."

**Concepto Clave:** Esta validación solo aplica en modo adición (ACC='A').

---

```rpg
C     TERMIN        IFEQ      *ZEROS
C                   SETON                                        9062
C                   SETOFF                                       6061
C                   MOVEA     '00000000'    *IN(63)
C                   MOVEA     '00'          *IN(71)
C                   MOVEL     MSG(10)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida que código de terminal no sea cero
- Activa *IN90 (error) y *IN62 (error en campo TERMIN)
- Apaga otros indicadores de error
- Mensaje MSG(10) = "Ingrese el CODIGO del TERMINAL"

---

```rpg
C                   IF        Estado <> 1 and Estado <> 2
C                   SETON                                        9063
C                   SETOFF                                       72
C                   MOVEA     '000'         *IN(60)
C                   MOVEA     '00000000'    *IN(64)
C                   MOVEL     MSG(8)        WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida que estado sea 1 (Activo) o 2 (Inactivo)
- Mensaje MSG(8) = "El Estado del P.O.S. debe ser 1=Activo 2=Inactivo"

---

```rpg
C                   IF        D1TVER <> 'I' and D1TVER <> 'V' and
C                             D1TVER <> 'C'
C                   SETON                                        9075
C                   MOVEA     '0000000000'  *IN(60)
C                   MOVEL     MSG(52)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida tipo de versión:
  - **'I'** = Ingenicom
  - **'V'** = Verifone
  - **'C'** = Cajas (Ripley)
- Mensaje MSG(52) = "Opciones son: I, V, C..."

---

```rpg
C                   IF        D1NVER <> 100 AND D1NVER <> 200 AND
C                             D1NVER <> 000 AND D1NVER <> 400
C                   SETON                                        9076
C                   MOVEA     '0000000000'  *IN(60)
C                   MOVEL     MSG(53)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida número de versión: 000, 100, 200, 400
- Mensaje MSG(53) = "Numero version NO Valido debe ser 000, 100, 200, 400"

---

```rpg
C     NOMPOS        IFEQ      *BLANKS
C                   SETON                                        9069
C                   MOVEA     '00000000'    *IN(60)
C                   MOVE      '0'           *IN68
C                   MOVEA     '000'         *IN(70)
C                   MOVEL     MSG(16)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida que ubicación física del POS no esté vacía
- Mensaje MSG(16) = "Ingrese la Ubicacion del P.O.S."

---

```rpg
C     LOCALI        IFEQ      *BLANKS
C                   SETON                                        9070
C                   MOVEA     '00000000'    *IN(60)
C                   MOVEA     '00'          *IN(68)
C                   MOVEA     '00'          *IN(71)
C                   MOVEL     MSG(17)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida que localidad no esté vacía
- Mensaje MSG(17) = "Ingrese la Localidad"

---

```rpg
C                   MOVEL     'MC00'        PANTAL
C                   MOVE      TERMIN        PANTAL
```text

**Explicación:**
- Construye código de pantalla automáticamente
- Formato: "MC00" + número de terminal
- Ejemplo: Terminal 5 → PANTAL = "MC005"

---

```rpg
C     USUARI        IFEQ      *BLANKS
C                   SETON                                        9072
C                   MOVEA     '00000000'    *IN(60)
C                   MOVEA     '0000'        *IN(68)
C                   MOVEL     MSG(19)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
C                   MOVEL     USUARI        USUA4             4 0
C     USUA4         CHAIN     MCFV031                            86
C                   IF        *IN86
C                   SETON                                        9072
C                   MOVEA     '00000000'    *IN(60)
C                   MOVEA     '0000'        *IN(68)
C                   MOVEL     MSG(24)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida que código de usuario/grupo no esté vacío
- Valida que el código exista en tabla MCFV031 (grupos de usuarios)
- Mensaje MSG(24) = "Codigo de Grupo no existe en archivo Maestro de Grupos"

---

```rpg
c                   eval      sPgTipo = %subst(meemod:2:2)
c                   eval      sPgCodi = '1'
C     key075        chain     MCFV075
C                   if        %found() or (meemod='S90')
C                   ELSE
C                   IF        PLZPLZ = 1
C                   SETON                                        9074
C                   ELSE
C                   SETON                                        9060
C                   ENDIF
C                   MOVEA     '00000000'    *IN(60)
C                   MOVEA     '000000'      *IN(68)
C                   MOVEL     MSG(31)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida que el comercio soporte POS según su tipo
- **meemod** = Modelo de comercio (posiciones 2-3)
- Busca en tabla MCFV075 si está autorizado
- Excepción: 'S90' siempre está autorizado
- Mensaje MSG(31) = "Comercio no autorizado a uso de P.O.S."

---

```rpg
c                   if        mecest > 900000000
C                   IF        PLZPLZ = 1
C                   SETON                                        9074
C                   ELSE
C                   SETON                                        9060
C                   ENDIF
C                   MOVEA     '00000000'    *IN(60)
C                   MOVEA     '000000'      *IN(68)
C                   MOVEL     MSG(33)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida que comercio no sea una cadena
- Comercios > 900000000 son cadenas (no pueden tener POS individuales)
- Mensaje MSG(33) = "Comercio es Cadena (No autorizado a Movimientos)"

---

```rpg
C                   IF        D1CESD <> *ZEROS
C                   IF        MONEDA <> 01
C                   SETON                                        9077
C                   MOVEA     '000000000'   *IN(60)
C                   MOVEL     MSG(54)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Si tiene comercio equivalente en dólares (D1CESD)
- Valida que el comercio original sea en soles (MONEDA=01)
- Mensaje MSG(54) = "Moneda del Cod Comercio Original debe ser Soles"

**Concepto Clave:** Los comercios con doble moneda deben tener el principal en soles y el equivalente en dólares.

---

```rpg
C                   Z-ADD     105           MORG
C                   Z-ADD     1             MREC
C                   Z-ADD     D1CESD        MCTA
C     d1cesd        CHAIN(n)  mcfm019i                           77
C                   IF        NOT *IN77 AND memone <>'840'
C                   SETON                                        9077
C                   MOVEA     '0000000000'  *IN(60)
C                   MOVEL     MSG(55)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Busca el comercio equivalente
- Valida que su moneda sea dólares (840)
- Mensaje MSG(55) = "Codigo Comercio Equivalente debe ser Dolares"

---

```rpg
C                   IF        NOT *IN77 AND memone = '840'
C                   MOVEL     medire        D1DESD
C                   ELSE
C                   MOVE      *BLANKS       D1DESD
C                   ENDIF
C                   IF        *IN77
C                   SETON                                        9077
C                   MOVEA     '0000000000'  *IN(60)
C                   MOVEL     MSG(56)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Si comercio equivalente existe y es dólares, carga su descripción
- Si no existe (*IN77='1'), es error
- Mensaje MSG(56) = "Codig Comercio Equiv Dolares no es una Cta de Establecimiento"

---

```rpg
C                   If        *In77 = *Off
C                   Eval      rucEquiv = MERUCE
c                   If        rucComer <> rucEquiv
C                   SETON                                        9077
C                   MOVEA     '0000000000'  *IN(60)
C                   MOVEL     MSG(68)       WMSG
C                   GOTO      FINCHK
c                   Endif
```text

**Explicación:**
- Valida que comercio original y equivalente tengan el mismo RUC
- Mensaje MSG(68) = "Cod.Comercio Equiv.Dolares, no tiene el mismo RUC del comercio"

**Concepto Clave:** Esto asegura que ambos comercios pertenezcan al mismo establecimiento.

---

```rpg
C     D1CESD        Chain     MCLV030D1
C                   If        %Found()
C                   If        MCCOCO <> t_MCCOCO
C                   SETON                                        9077
C                   MOVEA     '0000000000'  *IN(60)
C                   MOVEL     MSG(67)       WMSG
C                   GOTO      FINCHK
C                   Endif
C                   Endif
```text

**Explicación:**
- Valida que comercio equivalente no esté asociado a otro comercio
- Mensaje MSG(67) = "Cod.Comercio Equiv.Dolares, ya esta asociado a otro comercio"

---

```rpg
c                   if        moneda <> 01 and moneda <> 02
C                   SETON                                        9064
C                   MOVEA     '0000'        *IN(60)
C                   MOVEA     '00000000'    *IN(65)
C                   MOVEL     MSG(11)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**Explicación:**
- Valida que moneda sea 01 (Soles) o 02 (Dólares)
- Mensaje MSG(11) = "Ingrese el CODIGO de MONEDA (01=Soles y 02=Dolares)"

---

```rpg
C     FINCHK        ENDSR
```text

**Explicación:**
- **FINCHK** = Etiqueta de salida de la subrutina
- Todas las validaciones que encuentran error hacen GOTO FINCHK

---

### BLOQUE 16: RUTMWA - Mover Datos Pantalla a Archivo

```rpg
C     RUTMWA        BEGSR
C                   Z-ADD     d1cest        MCCOCO
C                   Z-ADD     TIENDA        MCTIEN
C                   Z-ADD     TERMIN        MCTERM
C                   Z-ADD     ESTADO        MCESTA
C                   Z-ADD     MONEDA        MCMOCO
C                   Z-ADD     CUENTA        MCCUCO
```text

**Explicación:**
- **RUTMWA** = Rutina Move Window to Archive (pantalla a archivo)
- Copia datos de variables de pantalla a campos del archivo
- **Z-ADD** = Asigna valor (Zero and Add)

---

```rpg
C                   Z-ADD     FECHAI        FECPAN
C                   EXSR      RUTPA
C                   Z-ADD     FECARC        MCFEIN
```text

**Explicación:**
- Convierte fecha de formato pantalla (DDMMAAAA) a formato archivo (AAAAMMDD)
- **RUTPA** = Rutina de conversión Pantalla a Archivo

---

```rpg
C                   MOVEL     NOMPOS        MCNOPS
C                   MOVEL     LOCALI        MCLOCA
C                   MOVEL     PANTAL        MCWRKS
C                   MOVEL     USUARI        MCUSUA
CAFG C                   MOVE      PLZPLZ        MCPLAZ
CAFG C                   MOVEL     *ZEROS        MCCOME
CAFG C                   MOVE      CODMER        MCCOME
```text

**Explicación:**
- **MOVEL** = Move Left (mueve alineado a la izquierda)
- **MOVE** = Move Right (mueve alineado a la derecha)
- Copia datos de texto y códigos

---

```rpg
C                   IF        D1TVER <> MCTVER OR
C                             D1NVER <> MCNVER
C                   MOVEL     USER          MCUVER
c                   MOVE      *DATE         MCFVER
C                   TIME                    MCHVER
C                   ENDIF
```text

**Explicación:**
- Si cambió la versión del software
- Graba quién, cuándo y a qué hora se cambió
- **MCUVER** = Usuario que cambió versión
- **MCFVER** = Fecha de cambio de versión
- **MCHVER** = Hora de cambio de versión

**Concepto Clave:** Auditoría específica para cambios de versión de software.

---

```rpg
C                   MOVE      D1TVER        MCTVER
C                   Z-ADD     D1NVER        MCNVER
C                   Z-ADD     D1CESD        MCCESD
C                   Z-ADD     D2PSER        MCPSER
C                   MOVEL     D2PMOD        MCPMOD
C                   MOVEL     D2PMRG        MCPMRG
```text

**Explicación:**
- Copia datos de versión y equipos
- **D2PSER** = Serie del POS
- **D2PMOD** = Modelo del POS
- **D2PMRG** = Marca del POS

---

```rpg
C                   Z-ADD     D2ISER        MCISER
C                   MOVEL     D2IMOD        MCIMOD
C                   MOVEL     D2IMRG        MCIMRG
C                   Z-ADD     D2KSER        MCKSER
C                   MOVEL     D2KMOD        MCKMOD
C                   MOVEL     D2KMRG        MCKMRG
C                   MOVEL     D2TCOM        MCTCOM
```text

**Explicación:**
- Copia datos de impresora (I), PIN PAD (K) y tipo de comunicación

---

```rpg
C                   Z-ADD     D2MSER        MCSERD
C                   MOVEL     D2MMRG        MCMMRG
C                   MOVEL     D2EID         MCEIDD
C                   MOVEL     D2NIP         MCNIPD
C                   MOVEL     D2TANT        MCTANT
C                   Z-ADD     D2CDIG        MCNCDD
C                   MOVEL     D2SPED        MCSPED
```text

**Explicación:**
- Copia datos de modem y configuración de red
- **EID** = Enterprise ID
- **NIP** = Network Identification Protocol
- **TANT** = Tipo de antena
- **CDIG** = Circuito digital
- **SPED** = Velocidad de comunicación

---

```rpg
c                   movel     '0'           nSwP              1
c     mccoco        Chain(n)  mcfm019i
c                   If        %found
c                   Movel     memcc         kCodi
c                   EndIF
c                   Movel     'GIRO  '      kTipo
c     kMcfv075      chain     mcfv075                            88
c                   If        %found
c                   eval      nSwP = '1'
c                   EndIF
```text

**Explicación:**
- **Activación de Propina**
- Busca el giro del comercio (memcc)
- Verifica en tabla MCFV075 si ese giro tiene propina activada
- **nSwP='1'** = Propina activada

---

```rpg
c                   If        nSwP = '1'
c                   z-add     0             nCade             9 0
c     mccoco        Chain     mclm003
c                   If        %found
c                   z-add     recade        nCade
c                   EndIF
```text

**Explicación:**
- Si propina está activada por giro
- Busca si comercio pertenece a una cadena (MCLM003)
- Guarda código de cadena en nCade

---

```rpg
c                   Movel     'EGIRO '      kTipo
c     kTipo         Setll     mcfv075
c     kTipo         Reade     mcfv075                                88
c                   Dow       not *in88
c                   If        %subst(pgcodi: 1: 1) <> '*'
c                   eval      vTipo  = %subst(pgdesc:1:1)
c                   eval      nComercio = %int(%subst(pgdesc:2:9))
```text

**Explicación:**
- **Excepciones de Propina**
- Busca tipo 'EGIRO' (Excepción de Giro)
- Lee descripción: primer carácter = tipo ('C'=Comercio, 'K'=Cadena)
- Posiciones 2-10 = código de comercio/cadena

---

```rpg
c                   Select
c                   When      vTipo = 'C'
c                   If        nComercio = mccoco
c                   eval      nSwP = '0'
c                   leave
c                   EndIf
c                   When      vTipo = 'K'
c                   If        (nComercio = nCade) and nCade > 0
c                   eval      nSwP = '0'
c                   leave
c                   EndIf
c                   EndSl
```text

**Explicación:**
- Si es excepción por comercio ('C') y coincide, desactiva propina
- Si es excepción por cadena ('K') y coincide, desactiva propina
- **leave** = Sale del bucle (encontró excepción)

**Concepto Clave:** Permite activar propina por giro pero desactivarla para comercios/cadenas específicas.

---

```rpg
c                   eval      ktipo = 'FGIRO'
c                   eval      kcodi = %char(mepfid)
c     kMcfv075      chain     mcfv075
c                   if        %found(mcfv075)
c                   eval      nSwp = %subst(pgdesc:1:1)
c                   endif
C                   Movel     nSwp          MCIPRO
```text

**Explicación:**
- **Propina offline por facilitador**
- Busca configuración por facilitador (FGIRO)
- Sobrescribe configuración anterior si existe
- **MCIPRO** = Indicador de propina (0=No, 1=Sí)

---

### BLOQUE 17: srGrabTMpos - Grabar Datos MPOS

```rpg
c     srGrabTMpos   begsr
c                   if        *in82 or *in83
c                   eval      fecAct = %dec(%date():*ISO)
c                   eval      horAct = %dec(%time():*HMS)
c                   eval      d_MDCOCO = D2CEST
c                   eval      d_MDTIEN = MCTIEN
c                   eval      d_MDTERM = MCTERM
c                   Exsr      SbrFecReg
c     kmcfv30e      chain     mcfv030e
```text

**Explicación:**
- Solo se ejecuta si es MPOS (*IN82) o PPPAAA (*IN83)
- Obtiene fecha/hora actual
- Construye clave para buscar en MCFV030E
- **CHAIN** verifica si ya existe registro

---

```rpg
c                   if        %found(mcfv030e)
c                   eval      d_TIPMOV='U'
c                   exsr      GrbLogA30E
c                   eval      d_MDSERM = D2MPSER
c                   Eval      nLong = %len(%trim(D2MPSER))
c                   If        nLong < 8
c                   eval      d_MDSERMX= D2MPSER
c                   Else
c                   eval      d_MDSERMX=%subst(%TRIM(D2MPSER):
c                                       nLong-7:8)
c                   EndIf
```text

**Explicación:**
- Si existe, es actualización (TIPMOV='U')
- Graba log ANTES (GrbLogA30E)
- Procesa número de serie:
  - Si tiene menos de 8 caracteres, lo guarda completo
  - Si tiene 8 o más, toma los últimos 8 caracteres
- **d_MDSERMX** = Serie procesada (máximo 8 caracteres)

**Concepto Clave:** Los MPOS pueden tener series alfanuméricas largas; se almacenan los últimos 8 caracteres para compatibilidad.

---

```rpg
c                   If        nFlgSerAlf = 0
c                   Eval      d_MDSERMX=*Blanks
c                   EndIf
c                   eval      d_MDTERR = D2MPTERR
c                   eval      d_MDFEUL = fecAct
c                   eval      d_MDHOUL = horAct
c                   update    rmcfv030e
```text

**Explicación:**
- Si no es serie alfanumérica (nFlgSerAlf=0), limpia d_MDSERMX
- Copia terminal real (D2MPTERR)
- Graba fecha/hora de última actualización
- **UPDATE** actualiza el registro

---

```rpg
c                   else
c                   eval      d_TIPMOV='I'
c                   eval      d_MDSERM = D2MPSER
c                   eval      d_MDTERR = D2MPTERR
c                   eval      d_MDFERE = fecAct
c                   eval      d_MDHORE = horAct
c                   Eval      nLong = %len(%trim(D2MPSER))
c                   If        nLong < 8
c                   eval      d_MDSERMX= D2MPSER
c                   Else
c                   eval      d_MDSERMX=%subst(%TRIM(D2MPSER):
c                                       nLong-7:8)
c                   EndIf
c                   If        nFlgSerAlf = 0
c                   Eval      d_MDSERMX=*Blanks
c                   EndIf
c                   write     rmcfv030e
c                   endif
```text

**Explicación:**
- Si no existe, es inserción (TIPMOV='I')
- Graba fecha/hora de registro (MDFERE/MDHORE)
- Procesa serie igual que en actualización
- **WRITE** crea nuevo registro

---

```rpg
c                   exsr      GrbLogD30E
c                   Eval      pClave1=%editc(d_MDCOCO:'X')
c                   Eval      pClave2=%editc(d_MDTIEN:'X')
c                   Eval      pClave3=%editc(d_MDTERM:'X')
c                   Eval      pClave4='MCFV030E'
c                   Eval      pTipMov=d_TIPMOV
c                   Eval      pTabla1='MCFV030E'
c                   exsr      sbrGralog
```text

**Explicación:**
- Graba log DESPUÉS (GrbLogD30E)
- Prepara parámetros para log centralizado
- **%editc(campo:'X')** = Convierte número a texto sin formato
- Llama a sbrGralog para grabar en log centralizado

---

```rpg
c                   If        nActTip = 1
c     D2CEST        Chain     MCFM027
c                   If        %Found(MCFM027)
c                   Eval      co_MECOND = v8codi
c                   Update    RMCFM027
c                   EndIf
c                   EndIf
c                   endsr
```text

**Explicación:**
- Si se debe actualizar tipo de comercio (nActTip=1)
- Busca comercio en MCFM027
- Actualiza tipo de comercio (co_MECOND)

**Concepto Clave:** Para comercios PPPAAA, se actualiza el tipo de comercio según configuración.

---

### BLOQUE 18: srGrabNTran - Grabar Equipos No Transaccionales

```rpg
c     srGrabNTran   begsr
c                   eval      fecAct = %dec(%date():*ISO)
c                   eval      horAct = %dec(%time():*HMS)
c                   eval      f_MRCOCO = D2CEST
c                   eval      f_MRTIEN = MCTIEN
c                   eval      f_MRTERM = MCTERM
c                   Exsr      SbrFecReg
c     kmcfv30f      chain     mcfv030f
```text

**Explicación:**
- Similar a srGrabTMpos pero para equipos no transaccionales
- Busca en tabla MCFV030F

---

```rpg
c                   if        %found(mcfv030f)
c                   eval      f_TIPMOV='U'
c                   exsr      GrbLogA30F
c                   eval      f_MCRSER = D2RSER
c                   eval      f_MCRMOD = D2RMOD
c                   eval      f_MCRMRG = D2RMRG
c                   eval      f_MRFEUL = fecAct
c                   eval      f_MRHOUL = horAct
c                   update    rmcfv030f
```text

**Explicación:**
- Si existe, actualiza (TIPMOV='U')
- Graba log ANTES
- Copia datos del equipo (serie, modelo, marca)
- Actualiza fecha/hora de última modificación

---

```rpg
c                   else
c                   eval      f_TIPMOV='I'
c                   exsr      GrbLogD30F
c                   eval      f_MCRSER = D2RSER
c                   eval      f_MCRMOD = D2RMOD
c                   eval      f_MCRMRG = D2RMRG
c                   eval      f_MRFERE = fecAct
c                   eval      f_MRHORE = horAct
c                   write     rmcfv030f
c                   endif
```text

**Explicación:**
- Si no existe, inserta (TIPMOV='I')
- Graba log DESPUÉS
- Crea nuevo registro

---

```rpg
c                   Eval      pClave1=%editc(f_MRCOCO:'X')
c                   Eval      pClave2=%editc(f_MRTIEN:'X')
c                   Eval      pClave3=%editc(f_MRTERM:'X')
c                   Eval      pClave4='MCFV030F'
c                   Eval      pTipMov=f_TIPMOV
c                   Eval      pTabla1='MCFV030F'
c                   exsr      sbrGralog
c                   endsr
```text

**Explicación:**
- Graba log centralizado con tipo de movimiento correspondiente

---

### BLOQUE 19: RUTMAW - Mover Datos Archivo a Pantalla

```rpg
C     RUTMAW        BEGSR
C     *IN92         IFEQ      '1'
C     SLN1          CHAIN     SFL01                              99
C  N99              Z-ADD     COD           MCCOCO
C  N99              Z-ADD     TIE           MCTIEN
C  N99              Z-ADD     TER           MCTERM
C     KEY1          CHAIN     RMCFV30                            98
C                   END
```text

**Explicación:**
- **RUTMAW** = Rutina Move Archive to Window (archivo a pantalla)
- Si es duplicación (*IN92='1'), lee datos del subfile
- Busca el registro en el archivo principal

---

```rpg
C                   Z-ADD     MCCOCO        d1cest
C                   Z-ADD     MCTIEN        TIENDA
C                   Z-ADD     MCTERM        TERMIN
C                   Z-ADD     MCESTA        ESTADO
C                   Z-ADD     MCMOCO        MONEDA
C                   Z-ADD     MCCUCO        CUENTA
```text

**Explicación:**
- Copia datos del archivo a variables de pantalla
- Proceso inverso a RUTMWA

---

```rpg
C                   Z-ADD     MCFEIN        FECARC
C                   EXSR      RUTAP
C                   Z-ADD     FECPAN        FECHAI
```text

**Explicación:**
- Convierte fecha de formato archivo (AAAAMMDD) a formato pantalla (DDMMAAAA)
- **RUTAP** = Rutina de conversión Archivo a Pantalla

---

```rpg
C                   MOVEL     MCNOPS        NOMPOS
C                   MOVEL     MCLOCA        LOCALI
C                   MOVEL     MCWRKS        PANTAL
C                   MOVEL     MCUSUA        USUARI
C                   MOVE      USUARI        KEYGRU            4 0
C     KEYGRU        CHAIN     MCFV031                            86
C  N86              MOVEL     MCDESC        DESGRU
C   86              CLEAR                   DESGRU
```text

**Explicación:**
- Copia datos de texto
- Busca descripción del grupo de usuario en MCFV031
- Si no existe (*IN86='1'), limpia la descripción

---

```rpg
C                   TIME                    HF
C                   Z-ADD     F             FECPAN
C                   EXSR      RUTPA
C                   Z-ADD     105           MORG
C                   Z-ADD     1             MREC
C                   Z-ADD     d1cest        MCTA
C     d1cest        CHAIN(n)  mcfm019i                           86
C  N86              MOVEL     medire        DESCOM
C   86              CLEAR                   DESCOM
```text

**Explicación:**
- Obtiene fecha actual
- Busca descripción del comercio en MCFM019I
- Si no existe, limpia la descripción

---

```rpg
C                   CLEAR                   DESEST
C                   CLEAR                   DESMON
c                   select
C                   when      ESTADO = 1
C                   MOVEL     'ACTIVO'      DESEST
C                   when      ESTADO = 2
C                   MOVEL     'INACTIVO'    DESEST
C                   ENDSL
```text

**Explicación:**
- Convierte código de estado a descripción
- 1 → "ACTIVO"
- 2 → "INACTIVO"

---

```rpg
C                   MOVE      MCTVER        D1TVER
C                   Z-ADD     MCNVER        D1NVER
C                   MOVEL     MCUVER        D1UVER
C                   Z-ADD     MCFVER        D1FVER
C                   Z-ADD     MCHVER        D1HVER
C                   Z-ADD     MCCESD        D1CESD
```text

**Explicación:**
- Copia datos de versión y auditoría de versión
- Copia código de comercio equivalente en dólares

---

```rpg
C                   Z-ADD     105           MORG
C                   Z-ADD     1             MREC
C                   Z-ADD     MCCESD        MCTA
C     mccesd        CHAIN(n)  mcfm019i                           86
C  N86              MOVEL     medire        D1DESD
C   86              MOVE      *BLANKS       D1DESD
```text

**Explicación:**
- Busca descripción del comercio equivalente
- Si no existe, limpia la descripción

---

```rpg
c                   select
C                   when      MONEDA = 01
C                   MOVEL     'SOLES'       DESMON
C                   when      MONEDA = 02
C                   MOVEL     'DOLARES'     DESMON
C                   ENDSL
C                   MOVE      MCPLAZ        PLZPLZ
C                   MOVE      MCCOME        CODMER
C                   ENDSR
```text

**Explicación:**
- Convierte código de moneda a descripción
- 01 → "SOLES"
- 02 → "DOLARES"
- Copia datos de Jockey Plaza (PLZPLZ, CODMER)

---

### BLOQUE 20: RUTAVA - Avance de Página (Cargar Subfile)

```rpg
C     RUTAVA        BEGSR
C                   Z-ADD     0             SFLSIZ            4 0
C                   MOVE      '1'           *IN54
C                   WRITE     SFLCTL01
C                   MOVE      '0'           *IN(54)
```text

**Explicación:**
- **RUTAVA** = Rutina de Avance
- Inicializa tamaño del subfile en 0
- ***IN54='1'** = Activa modo inicialización del subfile
- **WRITE SFLCTL01** = Limpia el subfile
- ***IN54='0'** = Desactiva modo inicialización

**Concepto Clave:** Para limpiar un subfile, se activa *IN54, se escribe el control, y se desactiva *IN54.

---

```rpg
C     KEY1          SETLL     MCFV030
C                   READ(N)   MCFV030                                80
C     *IN80         DOWEQ     '0'
C     SFLSIZ        ANDLT     10
```text

**Explicación:**
- **SETLL KEY1** = Posiciona en el primer registro >= clave (MCCOCO, MCTIEN, MCTERM)
- **READ(N)** = Lee siguiente registro sin bloquear
- ***IN80** se activa al llegar al final del archivo
- Bucle carga máximo 10 registros (una página)

---

```rpg
C                   ADD       1             SFLSIZ
C                   Z-ADD     SFLSIZ        SLN1
C                   MOVE      ' '           OPCION
C                   Z-ADD     MCCOCO        COD
C                   Z-ADD     MCTIEN        TIE
C                   Z-ADD     MCTERM        TER
C                   Z-ADD     MCESTA        EST
C                   Z-ADD     MCMOCO        MON
C                   MOVEL     MCUSUA        USE
C                   MOVEL     MCWRKS        PAN
```text

**Explicación:**
- Incrementa contador de registros (SFLSIZ)
- Asigna número de línea (SLN1)
- Limpia opción (usuario no ha seleccionado nada)
- Copia datos del archivo a campos del subfile

---

```rpg
C                   Z-ADD     MCFEIN        FECARC
C                   EXSR      RUTAP
C                   Z-ADD     MCFEIN        WZFECAMD8
C                   Z-ADD     WZFEC8A       WZFEC6A
C                   Z-ADD     WZFEC8M       WZFEC6M
C                   Z-ADD     WZFEC8D       WZFEC6D
C                   Z-ADD     WZFECDMA6     FEC
```text

**Explicación:**
- Convierte fecha de archivo (AAAAMMDD) a formato pantalla (DDMMAA)
- Usa estructuras de datos superpuestas para extraer partes de la fecha
- **FEC** = Fecha en formato corto para mostrar en subfile

---

```rpg
C                   MOVEL     MCNOPS        NOM
C                   Z-ADD     MCNVER        S1NVER
C                   MOVEL     MCTCOM        S1TCOM
C                   WRITE     SFL01
C                   READ(N)   MCFV030                                80
C                   ENDDO
C                   ENDSR
```text

**Explicación:**
- Copia nombre del POS, versión y tipo de comunicación
- **WRITE SFL01** = Escribe registro en el subfile
- Lee siguiente registro del archivo
- Repite hasta llenar 10 registros o llegar al final

---

### BLOQUE 21: RUTRET - Retroceso de Página

```rpg
C     RUTRET        BEGSR
C                   MOVE      '1'           *IN54
C                   WRITE     SFLCTL01
C                   MOVE      '0'           *IN54
C                   Z-ADD     0             SFLSIZ
```text

**Explicación:**
- **RUTRET** = Rutina de Retroceso
- Limpia el subfile (igual que RUTAVA)

---

```rpg
C     KEY1          SETGT     MCFV030
C                   READP(N)  MCFV030                                80
C     *IN80         DOWEQ     '0'
C     SFLSIZ        ANDLT     10
C     10            SUB       SFLSIZ        SLN1
```text

**Explicación:**
- **SETGT KEY1** = Posiciona DESPUÉS del registro con esa clave
- **READP(N)** = Read Previous (lee registro anterior sin bloquear)
- Bucle carga máximo 10 registros hacia atrás
- **10 SUB SFLSIZ** = Calcula número de línea (10, 9, 8, ..., 1)

**Concepto Clave:** Para retroceder, se lee hacia atrás y se asignan números de línea en orden inverso.

---

```rpg
C                   Z-ADD     MCCOCO        COD
C                   Z-ADD     MCTIEN        TIE
C                   Z-ADD     MCTERM        TER
C                   Z-ADD     MCESTA        EST
C                   Z-ADD     MCMOCO        MON
C                   MOVEL     MCUSUA        USE
C                   MOVEL     MCWRKS        PAN
C                   Z-ADD     MCFEIN        FECARC
C                   EXSR      RUTAP
C                   Z-ADD     FECPAN        FEC
C                   Z-ADD     MCFEIN        WZFECAMD8
C                   Z-ADD     WZFEC8A       WZFEC6A
C                   Z-ADD     WZFEC8M       WZFEC6M
C                   Z-ADD     WZFEC8D       WZFEC6D
C                   Z-ADD     WZFECDMA6     FEC
C                   MOVEL     MCNOPS        NOM
C                   Z-ADD     MCNVER        S1NVER
C                   MOVEL     MCTCOM        S1TCOM
C                   WRITE     SFL01
C                   READP(N)  MCFV030                                80
C                   ADD       1             SFLSIZ
C                   ENDDO
```text

**Explicación:**
- Copia datos del archivo al subfile (igual que RUTAVA)
- Lee registro anterior
- Incrementa contador

---

```rpg
C                   SETOFF                                       02
C     SFLSIZ        IFNE      10
C                   SETON                                        02
C                   Z-ADD     COD           MCCOCO
C                   Z-ADD     TIE           MCTIEN
C                   Z-ADD     TER           MCTERM
C                   EXSR      RUTAVA
C                   ENDIF
C                   ENDSR
```text

**Explicación:**
- Si no se llenaron 10 registros (SFLSIZ<>10), significa que llegó al inicio
- Activa *IN02 (indicador de "inicio de archivo")
- Recarga desde esa posición hacia adelante (RUTAVA)

**Concepto Clave:** Si al retroceder no se llenan 10 registros, se recarga hacia adelante para llenar la página.

---

### BLOQUE 22: SRIMG02 - Pantalla de Datos Adicionales

```rpg
C     SRIMG02       BEGSR
C                   MOVE      '0'           W_EXIT            1
C                   EXSR      CARIMG02
c                   eval      codCom = D2CEST
c                   eval      V8COND = *Blanks
c                   eval      v8codi = *Blanks
c                   exsr      srVal_MPos
```text

**Explicación:**
- **W_EXIT='0'** = No salir (continuar en pantalla)
- **CARIMG02** = Carga datos a pantalla IMG02
- **srVal_MPos** = Valida si es comercio MPOS/PPPAAA (activa *IN82/*IN83)

---

```rpg
C                   DOW       NOT *IN12 AND               W_EXIT = '0'
C                   WRITE     HEADER
C                   WRITE     MSG00
C                   EXFMT     IMG02
C                   EXSR      CLRMSG
c   12              ITER
C   09              EXSR      SRTERMINALES
C   04              EXSR      RAYUDA
C                   EXSR      CHKIMG02
C   90              ITER
C                   IF        *IN02 AND NOT *IN90
C                   MOVE      '1'           W_EXIT
C                   ENDIF
C                   ENDDO
```text

**Explicación:**
- Bucle que muestra pantalla IMG02 hasta que:
  - Usuario presione F12 (*IN12='1')
  - O se grabe exitosamente (W_EXIT='1')
- **ITER** = Iterate (vuelve al inicio del bucle)
- Si presiona F9, llama a SRTERMINALES
- Si presiona F4, llama a RAYUDA (ayuda contextual)
- **CHKIMG02** valida datos ingresados
- Si presiona Enter (*IN02) y no hay errores (*IN90='0'), sale del bucle

---

```rpg
C   12              SETON                                        90
C   12              SETOFF                                       12
C                   ENDSR
```text

**Explicación:**
- Si salió por F12, activa *IN90 (error) para cancelar la operación
- Apaga *IN12 para que no interfiera con otras pantallas

---

### BLOQUE 23: CARIMG02 - Cargar Datos a IMG02

```rpg
C     CARIMG02      BEGSR
C                   CLEAR                   IMG02
C                   MOVEL     TITULO        D2TITU
C                   Z-ADD     d1cest        D2CEST
C                   MOVEL     DESCOM        D2NCOM
```text

**Explicación:**
- **CLEAR IMG02** = Limpia todos los campos de la pantalla
- Copia título, código y nombre del comercio

---

```rpg
c                   eval      d_MDCOCO = d2cest
c                   eval      d_MDTIEN = 0
c                   eval      d_MDTERM = termin
c                   eval      iExists = *off
c     kmcfv30e      chain     mcfv030e
c                   if        %found(mcfv030e)
C                   eval      D2MPSER = d_MDSERM
C                   eval      D2MPTERR = d_MDTERR
c                   eval      iExists = *on
c                   endif
```text

**Explicación:**
- Busca datos de MPOS en tabla MCFV030E
- Si existe, carga serie y terminal real
- **iExists=*on** indica que ya hay datos de MPOS

---

```rpg
c                   eval      f_MRCOCO = d2cest
c                   eval      f_MRTIEN = 0
c                   eval      f_MRTERM = termin
c     kmcfv30f      chain     mcfv030f
c                   if        %found(mcfv030f)
C                   eval      D2RSER = f_MCRSER
C                   eval      D2RMOD = f_MCRMOD
C                   eval      D2RMRG = f_MCRMRG
c                   endif
```text

**Explicación:**
- Busca datos de equipos no transaccionales en tabla MCFV030F
- Si existe, carga serie, modelo y marca

---

```rpg
c                   MOVEL     MCPSER        D2PSER
C                   IF        OPCION = 7
C                   Z-ADD     0             D2PSER
C                   ENDIF
C                   MOVEL     MCPMOD        D2PMOD
C                   MOVEL     MCPMRG        D2PMRG
```text

**Explicación:**
- Carga datos del POS principal
- Si es duplicación (OPCION=7), limpia el número de serie (debe ser único)

---

```rpg
C                   MOVEL     MCISER        D2ISER
C                   MOVEL     MCIMOD        D2IMOD
C                   MOVEL     MCIMRG        D2IMRG
C                   MOVEL     MCKSER        D2KSER
C                   MOVEL     MCKMOD        D2KMOD
C                   MOVEL     MCKMRG        D2KMRG
C                   MOVEL     MCTCOM        D2TCOM
```text

**Explicación:**
- Carga datos de impresora (I), PIN PAD (K) y tipo de comunicación

---

```rpg
C                   MOVEL     MCSERD        D2MSER
C                   MOVEL     MCMMRG        D2MMRG
C                   MOVEL     MCNIPD        D2NIP
C                   MOVEL     MCEIDD        D2EID
C                   MOVEL     MCTANT        D2TANT
C                   MOVEL     MCNCDD        D2CDIG
C                   MOVEL     MCSPED        D2SPED
```text

**Explicación:**
- Carga datos de modem y configuración de red

---

```rpg
C                   MOVEL     MCUCRE        D2UADI
C                   Z-ADD     MCFCRE        D2FADI
C                   Z-ADD     MCHCRE        D2HADI
C                   MOVEL     MCUMOD        D2UMOD
C                   Z-ADD     MCFMOD        D2FMOD
C                   Z-ADD     MCHMOD        D2HMOD
C                   ENDSR
```text

**Explicación:**
- Carga datos de auditoría (quién y cuándo creó/modificó)

---

### BLOQUE 24: CHKIMG02 - Validar Datos IMG02

```rpg
C     CHKIMG02      BEGSR
C                   MOVEA     '00000000000' *IN(61)
C                   MOVEA     '00000000000' *IN(71)
C                   MOVEA     '0'           *IN(90)
```text

**Explicación:**
- Limpia indicadores de error (61-71 y 90)

---

```rpg
c                   eval      sPgTipo = 'COPSER'
c                   eval      sPgCodi = 'ACTIVO'
C     key075        chain     MCFV075
C                   if        %found() and %trim(PGDESC)='1'
```text

**Explicación:**
- Busca parámetro 'COPSER'/'ACTIVO' en tabla MCFV075
- Si existe y está en '1', la funcionalidad de copia de serie está activa

---

```rpg
C                   Eval      kTipo = 'CONTRA'
c     kTipo         Setll     mcfv075
c     kTipo         Reade     mcfv075
c                   Dow       not %eof()
c                   If        %trim(PGDESC) = %trim(MENCON)
C                   If        D2MPSER <> *Blanks
c                   Eval      nLong = %len(%trim(D2MPSER))
c                   If        nLong < 8
c                   eval      sSerieNew= D2MPSER
c                   Else
c                   eval      sSerieNew=%subst(%TRIM(D2MPSER):
C                                       nLong-7:8)
c                   EndIf
c     letras:ceros  xlate     sSerieNew     sSerieNew
c                   Eval      D2PSER =%dec(sSerieNew:8:0)
c                   EndIf
c                   EndIf
c     kTipo         Reade     mcfv075
c                   ENDDO
c                   EndIf
```text

**Explicación:**
- **Copia automática de serie MPOS a POS**
- Busca contratos (CONTRA) en tabla MCFV075
- Si el contrato del comercio (MENCON) coincide con alguno de la tabla
- Y si hay serie MPOS (D2MPSER)
- Toma los últimos 8 caracteres de la serie MPOS
- **XLATE** convierte letras a ceros (A→0, B→0, etc.)
- Asigna el resultado a serie del POS (D2PSER)

**Concepto Clave:** Para ciertos contratos, la serie del POS se genera automáticamente desde la serie del MPOS.

---

```rpg
C                   IF        D2PSER <> 0 OR D2PMOD <> *BLANKS OR
C                             D2PMRG <> *BLANKS
C                   IF        D2PSER = *ZEROS
C                   SETON                                        6290
C                   MOVEL     MSG(35)       WMSG
C                   ELSE
```text

**Explicación:**
- Si se ingresó algún dato del POS (serie, modelo o marca)
- Valida que la serie no sea cero
- Mensaje MSG(35) = "Numero de Serie para el POS no valido"

---

```rpg
C                   MOVE      D1CEST        PCES              9
C                   MOVE      D2PSER        PSER             12
C                   MOVE      TERMIN        PTER              4
C                   MOVE      *BLANK        POES              9
C                   MOVE      '00'          PMSG              2
C                   MOVE      ' '           PERR              1
C     *IN06         IFEQ      *ON
C     OPCION        OREQ      7
C                   MOVE      'A'           PPRO              1
C                   ENDIF
C     OPCION        IFEQ      2
C                   MOVE      'M'           PPRO              1
C                   ENDIF
```text

**Explicación:**
- Prepara parámetros para llamar a programa MCPI014 (validación de serie)
- **PCES** = Código de comercio
- **PSER** = Número de serie
- **PTER** = Terminal
- **PPRO** = Proceso: 'A'=Adicionar, 'M'=Modificar

---

```rpg
C                   CALL      'MCPI014'
C                   PARM                    PCES
C                   PARM                    PSER
C                   PARM                    PTER
C                   PARM                    POES
C                   PARM                    PPRO
C                   PARM                    PMSG
C                   PARM                    PERR
C                   MOVE      PMSG          IN                2 0
C                   IF        PERR <> *BLANK
C                   SETON                                        6290
C                   MOVEL     MSG(IN)       WMSG
C                   MOVE      POES          WMSG
C                   ENDIF
```text

**Explicación:**
- Llama a programa MCPI014 para validar serie del POS
- **POES** = Retorna código de comercio donde está la serie (si está duplicada)
- **PMSG** = Retorna número de mensaje de error
- **PERR** = Retorna indicador de error
- Si hay error, muestra mensaje y código de comercio donde está duplicada

**Concepto Clave:** La validación de series duplicadas se centraliza en programa MCPI014.

---

```rpg
C                   IF        D2PMOD <> *BLANKS
C                   CLEAR                   DZ_KEY
C                   MOVEL     'POS'         DZ_TTAB
C                   MOVEL     D2PMOD        DZ_CREG
C     KEYTAB        CHAIN     MCFV032                            86
C  N86              MOVEL     EQDESC        D2PMODD
C   86              SETON                                        6390
C   86              MOVEL     MSG(36)       WMSG
C                   ENDIF
```text

**Explicación:**
- Si se ingresó modelo de POS
- Busca en tabla MCFV032 (tabla de equipos)
- **DZ_TTAB='POS'** = Tipo de equipo
- **DZ_CREG** = Código del modelo
- Si existe, carga descripción (D2PMODD)
- Si no existe (*IN86='1'), muestra error
- Mensaje MSG(36) = "Codigo de Modelo para POS no existe"

---

```rpg
C                   IF        D2ISER <> 0 OR D2IMOD <> *BLANKS OR
C                             D2IMRG <> *BLANKS
C                   IF        D2IMOD <> *BLANKS
C                   CLEAR                   DZ_KEY
C                   MOVEL     'PRT'         DZ_TTAB
C                   MOVEL     D2IMOD        DZ_CREG
C     KEYTAB        CHAIN     MCFV032                            86
C  N86              MOVEL     EQDESC        D2IMODD
C   86              SETON                                        9066
C                   ENDIF
C                   ENDIF
```text

**Explicación:**
- Similar al bloque anterior pero para impresora (PRINTER)
- **DZ_TTAB='PRT'** = Tipo impresora
- Valida modelo en tabla MCFV032

---

```rpg
C                   IF        D2KSER <> 0 OR D2KMOD <> *BLANKS OR
C                             D2KMRG <> *BLANKS
C                   IF        D2KMOD <> *BLANKS
C                   CLEAR                   DZ_KEY
C                   MOVEL     'PAD'         DZ_TTAB
C                   MOVEL     D2KMOD        DZ_CREG
C     KEYTAB        CHAIN     MCFV032                            86
C  N86              MOVEL     EQDESC        D2KMODD
C   86              SETON                                        9069
C                   ENDIF
C                   ENDIF
```text

**Explicación:**
- Similar pero para PIN PAD
- **DZ_TTAB='PAD'** = Tipo PIN PAD

---

```rpg
c                   Eval      nActTip = 0
c     D2CEST        CHAIN(n)  mcfm019
c                   If        %Found(mcfm019)
c                   Movel     *Blanks       sPgTipo
c                   Movel     *Blanks       sPgCodi
c                   Movel     'FID'         sPgTipo
c                   Move      com_MEPFID    sPgCodi
c     key075        Chain     MCFV075
c                   If        %Found(mcfv075) and pgdesc = '1'
c                   If        V8CODI = *Blanks
c                   eval      *in90 = *on
c                   eval      WMSG = MSG(66)
c                   leavesr
c                   EndIf
c                   Eval      nActTip = 1
c                   EndIf
c                   EndIf
```text

**Explicación:**
- **Validación para comercios PPPAAA (facilitadores)**
- Busca comercio en MCFM019
- Busca facilitador (FID) en tabla MCFV075
- Si está configurado (pgdesc='1') y no se ingresó tipo de comercio (V8CODI)
- Muestra error MSG(66) = "Ingrese tipo de comercio"
- **nActTip=1** indica que se debe actualizar tipo de comercio

---

```rpg
c     D2CEST        Chain     MCFM027
c                   If        %Found(MCFM027)
c                   If        co_MEFIL6<>'ARISAL' and D2RSER<>''
c                   eval      *in90 = *on
c                   eval      WMSG = MSG(69)
c                   leavesr
c                   endif
c                   endif
```text

**Explicación:**
- Valida que solo comercios Arisale puedan tener equipos no transaccionales
- **co_MEFIL6='ARISAL'** = Comercio es Arisale
- Si no es Arisale y se ingresó serie de equipo no transaccional (D2RSER)
- Muestra error MSG(69) = "Comercio debe estar asociado a Arisale"

---

```rpg
c     D2RSER        Chain     MCLV030FA
c                   If        %Found(MCLV030FA) and D2RSER<>''
c                   eval      *in90 = *on
c                   eval      WMSG = MSG(70)
c                   leavesr
c                   Endif
```text

**Explicación:**
- Valida que serie de equipo no transaccional no esté duplicada
- Busca en vista MCLV030FA
- Mensaje MSG(70) = "N° de serie de equipo no transaccional asociado a otro comercio"

---

```rpg
c                   if        (*in82 or *in83) and
c                             TERMIN <> TERM_VIRTUAL
c                   if        D2MPSER = *blanks or
c                             %trim(D2MPSER) = *zeros
c                   eval      *in90 = *on
c                   eval      WMSG = MSG(60)
c                   leavesr
c                   endif
```text

**Explicación:**
- **Validaciones para MPOS/PPPAAA**
- Si es MPOS o PPPAAA (*IN82 o *IN83)
- Y no es terminal virtual (TERM_VIRTUAL=9999)
- Valida que se haya ingresado número de serie MPOS
- Mensaje MSG(60) = "Ingrese número de serie del MPOS"

---

```rpg
c                   Call      'MCPI009D'
c                   parm                    D2MPSER
c                   parm                    pFlgEnc           1
c                   If        pFlgEnc = '0'
c                   eval      *in90 = *on
c                   eval      WMSG = MSG(61)
c                   EndIf
```text

**Explicación:**
- Llama a programa MCPI009D para validar que serie exista en activo fijo
- **pFlgEnc='0'** = No encontró la serie
- Mensaje MSG(61) = "Número de Serie no existe en el Activo Fijo"

---

```rpg
c     keyItem       chain     akfmarti
c                   if        %found(akfmarti)
c                   eval      kCodi = %char(ai_artico)
c                   else
c                   eval      kCodi = '0'
c                   endif
```text

**Explicación:**
- Busca el artículo en tabla de activo fijo (AKFMARTI)
- Obtiene código de artículo para validaciones posteriores

---

```rpg
c                   if        D2MPTERR = *zeros
c                   eval      *in90 = *on
c                   eval      WMSG = MSG(63)
c                   endif
```text

**Explicación:**
- Valida que se haya ingresado terminal real para MPOS
- Mensaje MSG(63) = "Ingrese número de terminal real - MPOS"

---

### BLOQUE 25: Homologar - Sincronizar Datos

```rpg
c     Homologar     Begsr
c                   Eval      nTiend = 0
c                   Eval      numTer = 1
c     clav30        Chain(n)  mcfv030
c                   If        %Found(mcfv030)
c                   Eval      comEquiv = MCCESD
```text

**Explicación:**
- **Homologación** = Sincronización de datos entre tablas
- Busca terminal 1 del comercio (tienda=0, terminal=1)
- Si existe, obtiene código de comercio equivalente en dólares

---

```rpg
c     mccoco        Setll     mcfv030
c     mccoco        Reade     mcfv030
c                   Dow       not %Eof(mcfv030)
c                   Eval      MCCESD = comEquiv
c                   Update    RMCFV30
c     mccoco        Reade     mcfv030
c                   Enddo
```text

**Explicación:**
- Recorre TODOS los terminales del comercio
- Actualiza comercio equivalente en todos (MCCESD)
- Esto asegura que todos los terminales tengan el mismo comercio equivalente

**Concepto Clave:** El comercio equivalente se define en el terminal 1 y se propaga a todos los demás.

---

```rpg
c     mccoco        Chain     mcfm019
c                   If        %Found()
c                   Eval      MECEMM = comEquiv
c                   Update    mcfm019f
c                   Endif
c     mccoco        Chain     mcfm019i
c                   If        %Found()
c                   Eval      MECEMM = comEquiv
c                   Update    rmcfm019
c                   Endif
```text

**Explicación:**
- Actualiza comercio equivalente en maestro de comercios (MCFM019)
- Se actualiza en dos archivos (físico y lógico)

---

```rpg
c     mccoco        Setll     mcft0120
c     mccoco        Reade     mcft0120
c                   Dow       not %Eof()
c                   Eval      aecemm = comEquiv
c                   Update    rmcft0120
c     mccoco        Reade     mcft0120
c                   Enddo
c     mccoco        Setll     mcft0120e
c     mccoco        Reade     mcft0120e
c                   Dow       not %Eof()
c                   Eval      aecemm = comEquiv
c                   Update    rmcft0120e
c     mccoco        Reade     mcft0120e
c                   Enddo
```text

**Explicación:**
- Actualiza comercio equivalente en tablas auxiliares (MCFT0120)
- Recorre todos los registros del comercio y actualiza

---

### BLOQUE 26: srVal_MPos - Validar Comercio MPOS

```rpg
c     srVal_MPos    begsr
c                   eval      *in82 = *off
c                   eval      *in83 = *off
c                   eval      codComx = %char(codCom)
```text

**Explicación:**
- Inicializa indicadores de MPOS (*IN82) y PPPAAA (*IN83)
- Convierte código de comercio a texto para búsquedas

---

```rpg
c                   if        mepfid = PPPAAA
c                   eval      *in83 = *on
c                   else
c                   eval      nPos = %scan(COM_MPOS:%trim(codComx))
c                   if        nPos = 1
c                   eval      *in82 = *on
c                   endif
c                   endif
```text

**Explicación:**
- Si facilitador es PPPAAA (253357), activa *IN83
- Si no, busca si código empieza con "81" (COM_MPOS)
- **%scan** busca subcadena; si retorna 1, está al inicio
- Si empieza con "81", activa *IN82 (es MPOS)

---

```rpg
c                   If        (mepfid = 0 or mepfid = 253357)
c                   Eval      nFlgSerAlf = 0
c                   Eval      kTipo = 'CONTRA'
c     kTipo         Setll     mcfv075
c     kTipo         Reade     mcfv075
c                   Dow       not %eof()
c                   If        %trim(PGDESC) = %trim(MENCON)
c                   Eval      *in83 = *on
c                   Eval      *in82 = *on
c                   Eval      nFlgSerAlf = 1
c                   EndIf
c     kTipo         Reade     mcfv075
c                   ENDDO
c                   EndIf
```text

**Explicación:**
- **Validación adicional por contrato**
- Si facilitador es 0 o PPPAAA
- Busca contratos (CONTRA) en tabla MCFV075
- Si el contrato del comercio coincide
- Activa ambos indicadores (*IN82 y *IN83)
- **nFlgSerAlf=1** indica que la serie puede ser alfanumérica

**Concepto Clave:** Algunos comercios se identifican como MPOS por su contrato, no solo por el prefijo "81".

---

```rpg
c     D2CEST        Chain     MCFM027
c                   If        %Found(MCFM027)
c                   Eval      v8codi = co_MECOND
c                   eval      sPgTipo = 'IACOND'
c                   eval      sPgCodi = v8codi
C     key075        chain     MCFV075
C                   if        %found()
c                   Eval      v8cond = pgdesc
c                   EndIf
c                   EndIf
c                   endsr
```text

**Explicación:**
- Obtiene tipo de comercio (co_MECOND) de tabla MCFM027
- Busca descripción del tipo en tabla MCFV075
- Carga descripción en v8cond

---

### BLOQUE 27: *INZSR - Inicialización

```rpg
C     *INZSR        BEGSR
C     *ENTRY        PLIST
C                   PARM                    PUSE             10
```text

**Explicación:**
- ***INZSR** = Subrutina de inicialización (se ejecuta automáticamente al inicio)
- ***ENTRY PLIST** = Define parámetros de entrada
- **PUSE** = Parámetro con usuario que ejecuta el programa

---

```rpg
C     KEYTAB        KLIST
C                   KFLD                    DZ_TTAB
C                   KFLD                    DZ_CREG
C     KEY1          KLIST
C                   KFLD                    MCCOCO
C                   KFLD                    MCTIEN
C                   KFLD                    MCTERM
```text

**Explicación:**
- **KLIST** = Key List (lista de campos que forman una clave)
- **KEYTAB** = Clave para tabla MCFV032 (tipo + código)
- **KEY1** = Clave para MCFV030 (comercio + tienda + terminal)

---

```rpg
c     kmcfv30e      klist
c                   kfld                    d_MDCOCO
c                   kfld                    d_MDTIEN
c                   kfld                    d_MDTERM
c     kmcfv30f      klist
c                   kfld                    f_MRCOCO
c                   kfld                    f_MRTIEN
c                   kfld                    f_MRTERM
```text

**Explicación:**
- **kmcfv30e** = Clave para tabla MCFV030E (datos MPOS)
- **kmcfv30f** = Clave para tabla MCFV030F (equipos no transaccionales)

---

```rpg
C     kMcfv075      KLIST
C                   KFLD                    kTipo             6
C                   KFLD                    kCodi             6
C     key075        KLIST
C                   KFLD                    sPgTipo
C                   KFLD                    sPgCodi
```text

**Explicación:**
- **kMcfv075** y **key075** = Claves para tabla MCFV075 (parámetros)
- Tipo + Código

---

```rpg
C     keyItem       KLIST
C                   KFLD                    af_CCLF1
C                   KFLD                    af_CCLF2
C                   KFLD                    af_CCLF3
C                   KFLD                    af_CCLF4
C     clav30        KLIST
C                   KFLD                    MCCOCO
C                   KFLD                    nTiend            4 0
C                   KFLD                    numTer            4 0
```text

**Explicación:**
- **keyItem** = Clave para activo fijo (4 campos)
- **clav30** = Clave para buscar terminal específico (comercio + tienda + terminal)

---

```rpg
C                   MOVEL     PUSE          WUSERW
C                   TIME                    HF
C                   Z-ADD     F             YDATE
C                   MOVE      '1'           *IN56
C                   WRITE     SFLCTL01
C                   MOVE      '0'           *IN56
C                   Z-ADD     10            NEXT              2 0
```text

**Explicación:**
- Copia usuario a variable de trabajo
- Obtiene fecha/hora actual
- Inicializa subfile (escribe control con *IN56='1')
- **NEXT=10** = Empieza en SUB10 (carga inicial)

---

```rpg
C     P9            PLIST
C                   PARM                    P9TTAB            3
C                   PARM                    P9CREG            8
C                   PARM                    P9DESC           30
c                   bitoff    '01234567'    Hex00             1
c                   movel     Hex00         Binary
C                   ENDSR
```text

**Explicación:**
- **P9** = Lista de parámetros para programa de ayuda MCPI068
- **bitoff** = Apaga todos los bits (crea byte con valor 0)
- Se usa para convertir posición de cursor de binario a decimal

---

## Diagramas Visuales (Mermaid)

### Diagrama 1: Flujo General del Programa

```mermaid
graph TD
    A[INICIO] --> B[*INZSR: Inicialización]
    B --> C{NEXT = ?}
    C -->|10| D[SUB10: Carga Inicial]
    D --> E[RUTAVA: Cargar Subfile]
    E --> F{Hay Registros?}
    F -->|Sí| G[NEXT = 20]
    F -->|No| H[NEXT = 50]
    
    C -->|20| I[SUB20: Mostrar Subfile]
    I --> J{Tecla Presionada?}
    J -->|F3| Z[FIN]
    J -->|F5| D
    J -->|F6| K[Adicionar]
    J -->|F9| L[Terminales IBK]
    J -->|F13| M[Repetir Opción]
    J -->|Roll Up| N[RUTAVA: Siguiente Página]
    J -->|Roll Down| O[RUTRET: Página Anterior]
    J -->|Enter| P[NEXT = 30]
    
    C -->|30| Q[SUB30: Validar Opciones]
    Q --> R{Opciones Válidas?}
    R -->|Sí| S[NEXT = 40]
    R -->|No| I
    
    C -->|40| T[SUB40: Procesar Opciones]
    T --> U{Opción?}
    U -->|2| V[RUTACT: Modificar]
    U -->|4| W[RUTELI: Eliminar]
    U -->|7| X[RUTADD: Duplicar]
    V --> Y[NEXT = 10]
    W --> Y
    X --> Y
    
    C -->|50| AA[SUB50: Archivo Vacío]
    AA --> AB{Tecla?}
    AB -->|F6| K
    AB -->|F12| D
    
    K --> AC[RUTADD: Adición]
    AC --> AD[IMG01: Datos Básicos]
    AD --> AE[RUTCHK: Validar]
    AE --> AF{Válido?}
    AF -->|Sí| AG[SRIMG02: Datos Adicionales]
    AF -->|No| AD
    AG --> AH[IMG02: Equipos]
    AH --> AI[CHKIMG02: Validar]
    AI --> AJ{Válido?}
    AJ -->|Sí| AK[Grabar Registro]
    AJ -->|No| AH
    AK --> AL[srGrabTMpos: MPOS]
    AL --> AM[srGrabNTran: No Transaccionales]
    AM --> AN[Homologar: Sincronizar]
    AN --> Y
    
    Y --> C
    Z[FIN]
    
    style A fill:#90EE90
    style Z fill:#FFB6C1
    style AK fill:#FFD700
    style AE fill:#87CEEB
    style AI fill:#87CEEB
```text

---

### Diagrama 2: Flujo de Validación (RUTCHK)

```mermaid
graph TD
    A[RUTCHK: Inicio] --> B{Comercio Existe?}
    B -->|No| C[Error: Comercio no existe]
    B -->|Sí| D{Es Adición?}
    D -->|Sí| E{Registro Duplicado?}
    E -->|Sí| F[Error: Ya existe]
    E -->|No| G[Continuar]
    D -->|No| G
    
    G --> H{Terminal = 0?}
    H -->|Sí| I[Error: Ingrese terminal]
    H -->|No| J{Estado Válido?}
    J -->|No| K[Error: Estado 1 o 2]
    J -->|Sí| L{Versión Válida?}
    L -->|No| M[Error: Versión I/V/C]
    L -->|Sí| N{Número Versión?}
    N -->|No| O[Error: 000/100/200/400]
    N -->|Sí| P{Ubicación Vacía?}
    P -->|Sí| Q[Error: Ingrese ubicación]
    P -->|No| R{Localidad Vacía?}
    R -->|Sí| S[Error: Ingrese localidad]
    R -->|No| T{Usuario Vacío?}
    T -->|Sí| U[Error: Ingrese usuario]
    T -->|No| V{Grupo Existe?}
    V -->|No| W[Error: Grupo no existe]
    V -->|Sí| X{Comercio Soporta POS?}
    X -->|No| Y[Error: No autorizado]
    X -->|Sí| Z{Es Cadena?}
    Z -->|Sí| AA[Error: Cadena no autorizada]
    Z -->|No| AB{Tiene Comercio Equiv?}
    AB -->|Sí| AC{Moneda Original = Soles?}
    AC -->|No| AD[Error: Debe ser soles]
    AC -->|Sí| AE{Comercio Equiv Existe?}
    AE -->|No| AF[Error: No existe]
    AE -->|Sí| AG{Moneda Equiv = Dólares?}
    AG -->|No| AH[Error: Debe ser dólares]
    AG -->|Sí| AI{Mismo RUC?}
    AI -->|No| AJ[Error: RUC diferente]
    AI -->|Sí| AK{Ya Asociado?}
    AK -->|Sí| AL[Error: Ya asociado]
    AK -->|No| AM[Validación OK]
    AB -->|No| AM
    
    AM --> AN[FINCHK: Fin]
    C --> AN
    F --> AN
    I --> AN
    K --> AN
    M --> AN
    O --> AN
    Q --> AN
    S --> AN
    U --> AN
    W --> AN
    Y --> AN
    AA --> AN
    AD --> AN
    AF --> AN
    AH --> AN
    AJ --> AN
    AL --> AN
    
    style A fill:#90EE90
    style AN fill:#90EE90
    style AM fill:#FFD700
    style C fill:#FFB6C1
    style F fill:#FFB6C1
    style I fill:#FFB6C1
    style K fill:#FFB6C1
    style M fill:#FFB6C1
    style O fill:#FFB6C1
    style Q fill:#FFB6C1
    style S fill:#FFB6C1
    style U fill:#FFB6C1
    style W fill:#FFB6C1
    style Y fill:#FFB6C1
    style AA fill:#FFB6C1
    style AD fill:#FFB6C1
    style AF fill:#FFB6C1
    style AH fill:#FFB6C1
    style AJ fill:#FFB6C1
    style AL fill:#FFB6C1
```text

---

### Diagrama 3: Flujo de Adición/Modificación

```mermaid
sequenceDiagram
    participant U as Usuario
    participant P as Programa
    participant IMG01 as Pantalla IMG01
    participant RUTCHK as Validación
    participant IMG02 as Pantalla IMG02
    participant CHKIMG02 as Validación IMG02
    participant MCFV030 as Archivo Principal
    participant MCFV030E as Archivo MPOS
    participant MCFV030F as Archivo No Trans
    participant LOG as Tablas Log
    
    U->>P: F6 (Adicionar) o Opción 2 (Modificar)
    P->>P: CLEAR (Limpiar campos)
    P->>IMG01: EXFMT (Mostrar pantalla)
    IMG01->>U: Solicita datos básicos
    U->>IMG01: Ingresa datos
    IMG01->>P: Enter
    P->>RUTCHK: Validar datos
    
    alt Datos Inválidos
        RUTCHK->>P: *IN90 = '1' (Error)
        P->>IMG01: Mostrar error
        IMG01->>U: Corregir datos
    else Datos Válidos
        RUTCHK->>P: *IN90 = '0' (OK)
        P->>IMG02: EXFMT (Mostrar pantalla)
        IMG02->>U: Solicita datos equipos
        U->>IMG02: Ingresa datos
        IMG02->>P: Enter
        P->>CHKIMG02: Validar equipos
        
        alt Equipos Inválidos
            CHKIMG02->>P: *IN90 = '1' (Error)
            P->>IMG02: Mostrar error
            IMG02->>U: Corregir datos
        else Equipos Válidos
            CHKIMG02->>P: *IN90 = '0' (OK)
            
            alt Es Modificación
                P->>LOG: GrbLogA30 (Log ANTES)
                P->>MCFV030: UPDATE (Actualizar)
                P->>LOG: GrbLogD30 (Log DESPUÉS)
            else Es Adición
                P->>MCFV030: WRITE (Crear)
                P->>LOG: GrbLogD30 (Log DESPUÉS)
            end
            
            alt Es MPOS/PPPAAA
                P->>MCFV030E: WRITE/UPDATE
                P->>LOG: GrbLogD30E
            end
            
            alt Tiene Equipo No Trans
                P->>MCFV030F: WRITE/UPDATE
                P->>LOG: GrbLogD30F
            end
            
            P->>P: Homologar (Sincronizar)
            P->>U: Mensaje éxito
        end
    end
```text

---

### Diagrama 4: Flujo de Eliminación

```mermaid
graph TD
    A[Usuario: Opción 4] --> B[RUTELI: Inicio]
    B --> C[Leer Registro MCFV030]
    C --> D{Existe?}
    D -->|No| E[Fin]
    D -->|Sí| F[DELETE MCFV030]
    F --> G[Grabar Log Eliminación]
    G --> H{Es MPOS/PPPAAA?}
    H -->|Sí| I[Buscar en MCFV030E]
    I --> J{Existe?}
    J -->|Sí| K[DELETE MCFV030E]
    K --> L[Grabar Log]
    L --> M[sbrActivaSerie: Liberar Serie]
    M --> N[Buscar en MCFV030F]
    H -->|No| N
    J -->|No| N
    N --> O{Existe?}
    O -->|Sí| P[DELETE MCFV030F]
    P --> Q[Grabar Log]
    Q --> R[sbrActivaSerie: Liberar Serie]
    R --> S[sbrUpdest: Actualizar Estado Comercio]
    O -->|No| S
    S --> T[Fin]
    
    style A fill:#90EE90
    style F fill:#FFB6C1
    style K fill:#FFB6C1
    style P fill:#FFB6C1
    style M fill:#FFD700
    style R fill:#FFD700
    style S fill:#87CEEB
    style T fill:#90EE90
```text

---

### Diagrama 5: Interacción con Archivos (Adición)

```mermaid
sequenceDiagram
    participant P as Programa
    participant M019 as MCFM019I<br/>(Comercios)
    participant M030 as MCFV030<br/>(POS Principal)
    participant M030E as MCFV030E<br/>(MPOS)
    participant M030F as MCFV030F<br/>(No Trans)
    participant M030LA as MCFV30LD<br/>(Log Después)
    participant M030ELA as MCFV30ELD<br/>(Log MPOS)
    participant M030FLA as MCFV30FLD<br/>(Log No Trans)
    participant M027 as MCFM027<br/>(Datos Comercio)
    participant M019U as MCFM019<br/>(Comercios Update)
    participant T0120 as MCFT0120<br/>(Tablas Aux)
    
    P->>M019: CHAIN (Validar comercio)
    M019-->>P: Datos comercio
    P->>M030: CHAIN (Verificar duplicado)
    M030-->>P: No existe (OK)
    P->>M030: WRITE (Crear registro)
    P->>M030LA: WRITE (Log después)
    
    alt Es MPOS/PPPAAA
        P->>M030E: CHAIN (Verificar existencia)
        M030E-->>P: No existe
        P->>M030E: WRITE (Crear registro MPOS)
        P->>M030ELA: WRITE (Log MPOS)
        P->>M027: CHAIN (Buscar comercio)
        M027-->>P: Datos comercio
        P->>M027: UPDATE (Actualizar tipo)
    end
    
    alt Tiene Equipo No Trans
        P->>M030F: CHAIN (Verificar existencia)
        M030F-->>P: No existe
        P->>M030F: WRITE (Crear registro)
        P->>M030FLA: WRITE (Log No Trans)
    end
    
    Note over P: Homologación
    P->>M030: SETLL/READE (Leer terminal 1)
    M030-->>P: Comercio equivalente
    P->>M030: SETLL/READE (Todos los terminales)
    loop Cada Terminal
        P->>M030: UPDATE (Actualizar comercio equiv)
    end
    P->>M019U: CHAIN/UPDATE (Actualizar maestro)
    P->>T0120: SETLL/READE (Tablas auxiliares)
    loop Cada Registro
        P->>T0120: UPDATE (Actualizar comercio equiv)
    end
```text

---

### Diagrama 6: Validación de MPOS

```mermaid
graph TD
    A[srVal_MPos: Inicio] --> B{Facilitador = PPPAAA?}
    B -->|Sí| C[*IN83 = *ON]
    B -->|No| D{Código empieza con 81?}
    D -->|Sí| E[*IN82 = *ON]
    D -->|No| F{Facilitador = 0 o PPPAAA?}
    F -->|Sí| G[Buscar CONTRA en MCFV075]
    G --> H{Contrato coincide?}
    H -->|Sí| I[*IN82 = *ON<br/>*IN83 = *ON<br/>nFlgSerAlf = 1]
    H -->|No| J[Continuar]
    F -->|No| J
    
    C --> K[Buscar Tipo Comercio]
    E --> K
    I --> K
    J --> K
    
    K --> L[CHAIN MCFM027]
    L --> M{Encontrado?}
    M -->|Sí| N[Obtener co_MECOND]
    N --> O[Buscar descripción en MCFV075]
    O --> P[Fin]
    M -->|No| P
    
    style A fill:#90EE90
    style C fill:#FFD700
    style E fill:#FFD700
    style I fill:#FFD700
    style P fill:#90EE90
```text

---

## Conceptos Clave para Principiantes

### 1. Patrón State Machine (Máquina de Estados)

**¿Qué es?**
El programa usa una variable (NEXT) para controlar qué subrutina ejecutar. Es como un "director de orquesta" que decide qué músico toca en cada momento.

**Ejemplo en el código:**
```rpg
C     NEXT          CASEQ     10            SUB10
C     NEXT          CASEQ     20            SUB20
C     NEXT          CASEQ     30            SUB30
```text

**Analogía moderna:**
Similar a un `switch/case` en JavaScript o un `match` en Rust, pero el valor de NEXT cambia dinámicamente para controlar el flujo.

**Ventaja:**
Permite un flujo no lineal donde cada subrutina decide cuál es la siguiente, facilitando navegación compleja (adelante/atrás, validar/procesar).

---

### 2. Subfiles (Listas Paginadas)

**¿Qué es?**
Un subfile es una lista de registros mostrados en pantalla, similar a una tabla HTML o un DataGrid. Permite mostrar múltiples registros y que el usuario seleccione opciones.

**Componentes:**
- **SFL01**: Registro de detalle (cada línea de la lista)
- **SFLCTL01**: Registro de control (maneja la lista completa)
- **SLN1**: Número de línea relativo (1, 2, 3, ...)
- **SFLSIZ**: Cantidad de registros en el subfile

**Operaciones clave:**
- **WRITE SFL01**: Agrega una línea al subfile
- **READC SFL01**: Lee solo líneas modificadas por el usuario
- **CHAIN SFL01**: Lee una línea específica

**Analogía moderna:**
Como un `<table>` en HTML con paginación, o un componente `DataTable` en frameworks modernos.

---

### 3. Indicadores (*INxx)

**¿Qué son?**
Variables booleanas predefinidas (*IN01 a *IN99) que controlan el comportamiento de pantallas y lógica. Son como "interruptores" que se encienden/apagan.

**Usos comunes:**
- **Teclas de función**: *IN03 (F3), *IN06 (F6), *IN12 (F12)
- **Errores**: *IN90 (error general), *IN60-*IN77 (errores específicos)
- **Control de pantalla**: *IN52, *IN53, *IN54 (mostrar/ocultar campos)
- **Fin de archivo**: *IN80, *IN99 (EOF, registro no encontrado)

**Ejemplo:**
```rpg
C     *IN03         DOWEQ     '0'    // Mientras F3 no esté presionado
C                   ...
C                   ENDDO
```text

**Analogía moderna:**
Como variables booleanas en cualquier lenguaje, pero con nombres predefinidos y significados especiales en RPG.

---

### 4. Estructuras de Datos Superpuestas (Overlay)

**¿Qué es?**
Permite ver los mismos bytes de memoria de diferentes formas. Es como tener múltiples "ventanas" para ver los mismos datos.

**Ejemplo:**
```rpg
D                 DS
D  FECARC                 1      8  0    // Fecha completa: 20231225
D  FECARA                 1      4  0    // Año: 2023
D  FECARM                 5      6  0    // Mes: 12
D  FECARD                 7      8  0    // Día: 25
```text

**Ventaja:**
Permite acceder a partes de un dato sin usar funciones de substring. Muy eficiente para fechas, claves compuestas, etc.

**Analogía moderna:**
Similar a `union` en C o `BitConverter` en C#, pero más declarativo.

---

### 5. Operaciones de Archivo Keyed

**CHAIN**: Acceso directo por clave
```rpg
C     KEY1          CHAIN     MCFV030                            99
// Busca registro con clave KEY1, *IN99='1' si no existe
```text

**SETLL**: Posicionar en primer registro >= clave
```rpg
C     KEY1          SETLL     MCFV030
// Posiciona en el primer registro mayor o igual a KEY1
```text

**READE**: Leer siguiente con misma clave parcial
```rpg
C     MCCOCO        READE     MCFV030                            80
// Lee siguiente registro del mismo comercio
```text

**READP**: Leer registro anterior
```rpg
C     KEY1          READP     MCFV030                            80
// Lee registro anterior (para retroceder)
```text

**Analogía moderna:**
- CHAIN = `SELECT * WHERE key = ?` (SQL)
- SETLL + READE = `SELECT * WHERE key >= ? ORDER BY key` (SQL con cursor)
- READP = Navegar hacia atrás en un cursor

---

### 6. Auditoría Antes/Después

**Patrón:**
1. Leer registro original
2. Grabar log ANTES (GrbLogA30)
3. Modificar registro
4. Actualizar archivo
5. Grabar log DESPUÉS (GrbLogD30)

**Ejemplo:**
```rpg
C     KEY1          CHAIN     RMCFV30        // Lee original
C                   EXSR      GrbLogA30      // Log ANTES
C                   EXSR      RUTMWA         // Modifica datos
C                   UPDATE    RMCFV30        // Actualiza
C                   EXSR      GrbLogD30      // Log DESPUÉS
```text

**Ventaja:**
Permite auditoría completa: qué cambió, quién lo cambió, cuándo, valores antes y después.

**Analogía moderna:**
Similar a "Change Data Capture" (CDC) en bases de datos modernas o "Event Sourcing" en arquitecturas de microservicios.

---

### 7. Homologación (Sincronización de Datos)

**¿Qué es?**
Proceso de propagar cambios de una tabla a otras tablas relacionadas para mantener consistencia.

**Ejemplo en el código:**
Cuando se define comercio equivalente en dólares para el terminal 1, se propaga a:
- Todos los demás terminales del comercio (MCFV030)
- Maestro de comercios (MCFM019)
- Tablas auxiliares (MCFT0120)

**Ventaja:**
Evita inconsistencias cuando los datos están duplicados en múltiples tablas (diseño común en sistemas legacy).

**Analogía moderna:**
Similar a "triggers" en bases de datos o "event handlers" que sincronizan datos entre microservicios.

---

### 8. Validación en Capas

**Capa 1: Validación de Formato (RUTCHK)**
- Campos obligatorios no vacíos
- Valores dentro de rangos permitidos
- Códigos existen en tablas maestras

**Capa 2: Validación de Negocio (CHKIMG02)**
- Reglas específicas de MPOS/PPPAAA
- Validación de series en activo fijo
- Compatibilidad de equipos con comercio

**Capa 3: Validación Externa (Programas llamados)**
- MCPI014: Validación de series duplicadas
- MCPI009D: Validación en activo fijo
- MCPI009Z: Determinación de estado comercio

**Ventaja:**
Separación de responsabilidades, código más mantenible, validaciones reutilizables.

**Analogía moderna:**
Similar a validación en frontend (formato) + backend (negocio) + servicios externos (integraciones).

---

### 9. Parámetros Configurables (Tabla MCFV075)

**¿Qué es?**
Tabla de parámetros que controla comportamiento del programa sin modificar código.

**Ejemplos:**
- **GIRO**: Giros que tienen propina activada
- **EGIRO**: Excepciones de propina por comercio/cadena
- **FGIRO**: Propina offline por facilitador
- **COPSER**: Activar copia automática de serie MPOS a POS
- **CONTRA**: Contratos que identifican MPOS

**Ventaja:**
Configuración flexible sin recompilar. Cambios de negocio se hacen en datos, no en código.

**Analogía moderna:**
Similar a "feature flags" o archivos de configuración (appsettings.json, .env).

---

### 10. Manejo de Errores con GOTO

**Uso en el código:**
```rpg
C     d1cest        CHAIN(n)  mcfm019i                           86
C                   IF        *IN86
C                   SETON                                        9060
C                   MOVEL     MSG(20)       WMSG
C                   GOTO      FINCHK
C                   ENDIF
```text

**¿Por qué GOTO aquí?**
En RPG IV formato fijo, GOTO es apropiado para:
- Salir de validaciones al primer error (early return)
- Evitar anidamiento excesivo de IFs
- Ir a punto común de limpieza (FINCHK)

**Buena práctica:**
Solo usar GOTO para salir hacia adelante (nunca hacia atrás), y siempre a una etiqueta de fin de subrutina.

**Analogía moderna:**
Similar a `return` en funciones modernas o `break` en bucles, pero más explícito.

---

## Buenas Prácticas Observadas

### ✅ Presentes en el Código

1. **Auditoría Completa**: Registra antes/después de cada cambio
2. **Validación en Capas**: Separa validaciones de formato, negocio y externas
3. **Subrutinas Cohesivas**: Cada subrutina tiene una responsabilidad clara
4. **Nombres Descriptivos**: Variables y subrutinas con nombres significativos
5. **Comentarios de Cambios**: Historial de modificaciones en encabezado
6. **Parámetros Configurables**: Usa tabla MCFV075 para configuración
7. **Manejo de Errores**: Valida y muestra mensajes claros al usuario
8. **Sincronización de Datos**: Homologación mantiene consistencia

### ⚠️ Áreas de Mejora

1. **Código Comentado**: Muchas líneas comentadas (C*) deberían eliminarse
2. **Subrutinas Largas**: RUTCHK y CHKIMG02 son muy extensas (>200 líneas)
3. **Lógica Compleja**: Validaciones anidadas dificultan lectura
4. **Dependencias Ocultas**: Variables globales compartidas entre subrutinas
5. **Formato Fijo**: Limitaciones del formato fijo (columnas, longitud línea)

### 💡 Sugerencias de Modernización

1. **Migrar a RPG IV Formato Libre**: Más legible, sin restricciones de columnas
2. **Refactorizar Validaciones**: Crear subrutinas específicas por tipo de validación
3. **Usar Procedimientos**: Reemplazar subrutinas por procedimientos con parámetros
4. **Centralizar Mensajes**: Usar archivo de mensajes (*MSGF) en lugar de array
5. **Logging Estructurado**: Usar JSON o XML para logs en lugar de campos fijos

---

## Relación con Conceptos Modernos

| Concepto RPG IV | Equivalente Moderno | Explicación |
|-----------------|---------------------|-------------|
| **Subfile** | DataGrid, Table Component | Lista paginada de registros |
| **Indicadores** | Boolean flags, State variables | Variables de control booleanas |
| **CHAIN** | SELECT by Primary Key | Acceso directo por clave |
| **SETLL/READE** | Cursor, Iterator | Navegación secuencial |
| **Data Structure** | Struct, Class | Agrupación de datos relacionados |
| **KLIST** | Composite Key | Clave compuesta para búsquedas |
| **EXSR** | Function call | Llamada a subrutina |
| **EXFMT** | Render + Wait for Input | Mostrar pantalla y esperar |
| **Log Antes/Después** | Change Data Capture, Event Sourcing | Auditoría de cambios |
| **Homologación** | Data Synchronization, Triggers | Propagación de cambios |
| **Tabla MCFV075** | Configuration Table, Feature Flags | Parámetros configurables |
| **CALL** | API call, Service invocation | Llamada a programa externo |

---

## Glosario de Acrónimos

| Acrónimo | Significado |
|----------|-------------|
| **POS** | Point of Sale (Punto de Venta) |
| **MPOS** | Mobile Point of Sale (Terminal Móvil) |
| **PPPAAA** | Código de facilitador especial (253357) |
| **RUC** | Registro Único de Contribuyentes |
| **DES** | Data Encryption Standard |
| **EID** | Enterprise ID |
| **NIP** | Network Identification Protocol |
| **GPRS** | General Packet Radio Service |
| **PIN PAD** | Personal Identification Number Pad |
| **EOF** | End of File |
| **SDS** | System Data Structure |
| **INFDS** | Information Data Structure |
| **CTDATA** | Compile Time Data |
| **WORKSTN** | Workstation (Pantalla) |

---

## Conclusión

Este programa es un **ejemplo robusto de mantenimiento de maestros en RPG IV**, con:

- ✅ **Funcionalidad completa**: CRUD + validaciones + auditoría
- ✅ **Manejo de casos especiales**: MPOS, PPPAAA, equipos no transaccionales
- ✅ **Integración con múltiples sistemas**: Activo fijo, comercios, logs
- ✅ **Configuración flexible**: Parámetros en tabla MCFV075
- ✅ **Auditoría exhaustiva**: Logs antes/después, usuario, fecha/hora

**Complejidad**: Alta (>2000 líneas, múltiples tablas, validaciones complejas)

**Mantenibilidad**: Media (código bien estructurado pero formato fijo limita legibilidad)

**Recomendación**: Ideal para aprender patrones de programación AS400/RPG IV en aplicaciones empresariales reales.