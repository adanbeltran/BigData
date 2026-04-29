# Taller 1. Hadoop práctico en Windows  
## Caso: análisis de eventos de una tienda en línea con HDFS y MapReduce

---

# 1. Objetivo y conceptos teóricos

## Objetivo del taller

Ejecutar una práctica básica de Hadoop en Windows para analizar eventos de una tienda en línea, cargando archivos en **HDFS** y procesándolos con **MapReduce WordCount**.

Al finalizar, el estudiante podrá:

- Diferenciar un archivo guardado en Windows de un archivo cargado en HDFS.
- Iniciar Hadoop mediante Docker.
- Crear carpetas dentro de HDFS.
- Cargar datos en HDFS.
- Ejecutar un proceso MapReduce.
- Interpretar resultados de eventos digitales.
- Comparar Hadoop con Excel, bases de datos relacionales y bases de datos NoSQL.

---

## Conceptos teóricos básicos

| Término | Nombre completo | Explicación |
|---|---|---|
| **Hadoop** | Apache Hadoop | Plataforma para almacenar y procesar grandes volúmenes de datos. |
| **HDFS** | Hadoop Distributed File System | Sistema de archivos distribuido de Hadoop. Permite guardar archivos grandes en bloques. |
| **MapReduce** | Map + Reduce | Modelo de procesamiento por lotes. Primero separa y clasifica datos; luego los agrupa y resume. |
| **YARN** | Yet Another Resource Negotiator | Componente de Hadoop que administra recursos y trabajos de procesamiento. |
| **Docker** | Plataforma de contenedores | Permite ejecutar Hadoop en un entorno aislado sin instalarlo manualmente en Windows. |
| **NameNode** | Nodo de nombre | Administra la estructura de carpetas y archivos dentro de HDFS. |
| **DataNode** | Nodo de datos | Almacena los bloques de datos en HDFS. |
| **WordCount** | Conteo de palabras | Programa de ejemplo que cuenta cuántas veces aparece cada palabra en un archivo. |
| **SQL** | Structured Query Language | Lenguaje usado para consultar bases de datos relacionales como SQL Server, Oracle, PostgreSQL o MySQL. |
| **NoSQL** | Not Only SQL | Familia de bases de datos no relacionales. MongoDB es un ejemplo basado en documentos. |

---

## ¿Por qué no usar solo Excel, SQL Server, Oracle, MongoDB o una base NoSQL?

La elección depende del tipo de dato, el volumen, la estructura y la necesidad de procesamiento.

Excel es útil para análisis pequeños o medianos. Sin embargo, una hoja de Excel tiene un límite de **1.048.576 filas** y **16.384 columnas**. Cuando los datos superan ese límite o requieren procesamiento repetitivo de archivos grandes, Excel deja de ser suficiente como herramienta principal.

Las bases de datos relacionales, como **SQL Server**, **Oracle**, **PostgreSQL** o **MySQL**, son muy adecuadas cuando los datos tienen estructura definida: tablas, columnas, relaciones, llaves primarias, reglas de integridad y consultas SQL frecuentes.

Las bases de datos NoSQL, como **MongoDB**, son útiles cuando los datos son flexibles o semiestructurados. MongoDB trabaja con **documentos**, que pueden representar objetos con estructuras variables. Esto resulta útil para perfiles de usuarios, catálogos de productos, eventos en formato JSON o registros con campos cambiantes.

Hadoop es más apropiado cuando se tienen **archivos crudos masivos**, por ejemplo logs, eventos históricos, datos de sensores o archivos semiestructurados acumulados, que se desean procesar por lotes sin cargarlos primero a una base de datos relacional.

---

## Comparación práctica

| Herramienta | Mejor uso | Limitación frente a datos masivos crudos |
|---|---|---|
| **Excel** | Análisis pequeño, revisión manual, tablas simples y reportes rápidos. | Tiene límite de filas y depende de la memoria del equipo. |
| **SQL Server / Oracle / PostgreSQL / MySQL** | Datos estructurados, transacciones, reportes operativos, consultas SQL, relaciones entre tablas. | Requieren modelado, carga estructurada, índices y administración de base de datos. |
| **MongoDB / NoSQL** | Datos flexibles, documentos JSON, catálogos, perfiles, eventos semiestructurados, aplicaciones web. | No reemplaza por sí solo el procesamiento distribuido de archivos históricos enormes. |
| **Hadoop + HDFS + MapReduce** | Archivos muy grandes, logs, históricos, procesamiento batch distribuido. | No está pensado para edición manual ni consultas transaccionales rápidas. |

---

## Ejemplos de cuándo usar cada tecnología

| Caso | Herramienta recomendada | Razón |
|---|---|---|
| Analizar 20.000 ventas en una tabla | Excel | El volumen es pequeño y puede revisarse manualmente. |
| Consultar facturas por cliente, fecha y estado de pago | SQL Server u Oracle | Los datos son estructurados y relacionales. |
| Guardar perfiles de usuarios con campos variables | MongoDB o base NoSQL documental | La estructura puede cambiar entre usuarios. |
| Analizar 500 millones de eventos históricos de navegación | Hadoop | El volumen es masivo y se procesa mejor por lotes. |
| Guardar eventos en formato JSON de una aplicación web | MongoDB o NoSQL | Los datos son semiestructurados y flexibles. |
| Procesar logs acumulados de servidores durante varios años | Hadoop | Los archivos son grandes, históricos y de lectura secuencial. |
| Hacer reportes financieros diarios con datos estructurados | Base de datos relacional | Hay reglas, relaciones y consultas repetitivas. |

---

## Números de referencia para entender el problema

| Escenario | Volumen aproximado | Herramienta probable |
|---|---:|---|
| 10.000 eventos | Menos de 5 MB | Excel o base de datos pequeña |
| 500.000 eventos | 50 MB aprox. | Excel avanzado, SQL o NoSQL |
| 2.000.000 eventos | 200 MB aprox. | Base de datos o procesamiento especializado |
| 50.000.000 eventos | 5 GB aprox. | Hadoop, Spark o base de datos bien diseñada |
| 500.000.000 eventos | 50 GB aprox. | Hadoop/Spark o arquitectura distribuida |
| 10.000.000.000 eventos | 1 TB aprox. | Arquitectura distribuida |

Estos tamaños son aproximados. Se asume un evento de alrededor de 100 bytes por línea. En datos reales, el tamaño puede ser mayor si cada evento incluye fecha, hora, identificador de usuario, dispositivo, ubicación, campaña, producto y metadatos.

---

## Archivos candidatos para trabajar con Hadoop

| Tipo de archivo | Ejemplo práctico | Cuándo Hadoop tiene sentido |
|---|---|---|
| Logs de navegación web | Clics, búsquedas, productos vistos | Cuando hay millones o miles de millones de eventos. |
| Logs de servidores | Accesos, errores, peticiones HTTP | Cuando se acumulan muchos GB o TB por día. |
| Eventos de aplicaciones móviles | Sesiones, clics, abandono de carrito | Cuando se desea analizar comportamiento histórico. |
| Transacciones históricas | Compras, pagos, facturas antiguas exportadas a archivos | Cuando son archivos masivos de consulta por lotes. |
| Datos de sensores IoT | Temperatura, ubicación, señales de máquinas | Cuando se generan datos continuamente. |
| Datos de campañas digitales | Impresiones, clics, conversiones | Cuando se analizan grandes volúmenes después de la campaña. |
| Archivos JSON o CSV masivos | Eventos exportados desde una plataforma digital | Cuando pesan varios GB o TB y se procesan de forma acumulada. |

---

## Recursos oficiales para ampliar

- Apache Hadoop HDFS Design: https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html  
- Apache Hadoop MapReduce Tutorial: https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html  
- Apache Hadoop HDFS User Guide: https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsUserGuide.html  
- Docker Desktop para Windows: https://docs.docker.com/desktop/setup/install/windows-install/  
- Docker Compose: https://docs.docker.com/compose/  
- Límites de Excel: https://support.microsoft.com/es-es/office/especificaciones-y-l%C3%ADmites-de-excel-1672b34d-7043-467e-8e27-269d656771c3  
- SQL Server Capacity Specifications: https://learn.microsoft.com/en-us/sql/sql-server/maximum-capacity-specifications-for-sql-server  
- Oracle Database Concepts: https://docs.oracle.com/en/database/oracle/oracle-database/21/cncpt/introduction-to-oracle-database.html  
- MongoDB Documents: https://www.mongodb.com/docs/manual/core/document/  
- MongoDB Databases and Collections: https://www.mongodb.com/docs/manual/core/databases-and-collections/  
- MongoDB Atlas: https://www.mongodb.com/docs/atlas/

---

# 2. Contexto del caso de estudio

Una tienda en línea registra eventos de navegación de sus usuarios. Cada línea representa una acción realizada por un cliente.

Ejemplo:

```text
Bogota web clic_producto celular
Bogota app agregar_carrito celular
Cali web compra tablet
Medellin app abandono_carrito computador
```

Cada línea tiene cuatro datos:

```text
ciudad canal evento producto
```

| Campo | Ejemplo | Significado |
|---|---|---|
| Ciudad | `Bogota` | Lugar desde donde se genera el evento. |
| Canal | `web` o `app` | Medio usado por el usuario. |
| Evento | `clic_producto`, `compra`, `abandono_carrito` | Acción realizada. |
| Producto | `celular`, `tablet`, `computador` | Producto relacionado con el evento. |

La empresa quiere responder:

1. ¿Desde qué ciudad se generan más eventos?
2. ¿Qué canal se usa más: `web` o `app`?
3. ¿Qué evento aparece más?
4. ¿Qué producto aparece con mayor frecuencia?
5. ¿Por qué este análisis sería simple con 15 líneas, pero difícil con 50 millones?

---

## Diferencia entre Windows, Docker y HDFS

Durante el taller se usará el mismo archivo en tres lugares diferentes:

| Ubicación | Ruta | Significado |
|---|---|---|
| **Windows** | `taller_hadoop_unidad2\data\eventos_tienda.txt` | Archivo guardado en el computador. |
| **Docker** | `/data/eventos_tienda.txt` | Archivo visible dentro del contenedor Hadoop. |
| **HDFS** | `/usuario/entrada/eventos_tienda.txt` | Archivo cargado dentro del sistema de archivos de Hadoop. |

La idea central es:

```text
Windows
Archivo local del estudiante
        ↓
Docker
Hadoop puede ver el archivo
        ↓
HDFS
El archivo queda almacenado en el sistema de archivos de Hadoop
        ↓
MapReduce
Hadoop procesa el archivo y genera una salida
```

HDFS no se abre desde el Explorador de archivos de Windows. Se consulta con comandos como:

```bash
hdfs dfs -ls
hdfs dfs -put
hdfs dfs -cat
```

---

# 3. Instrucciones paso a paso

## Paso 1. Instalar o abrir Docker Desktop

Abra **Docker Desktop** en Windows. Si no está instalado, descárguelo desde:

https://docs.docker.com/desktop/setup/install/windows-install/

En **PowerShell**, verifique:

```powershell
docker --version
docker compose version
```

Debe aparecer la versión instalada de Docker y Docker Compose.

Docker se usará para ejecutar Hadoop dentro de contenedores. Esto evita instalar Hadoop manualmente en Windows.

---

## Paso 2. Crear la carpeta del taller

En **PowerShell**, ejecute:

```powershell
mkdir taller_hadoop_unidad2
cd taller_hadoop_unidad2
mkdir data
```

Debe quedar así:

```text
taller_hadoop_unidad2
└── data
```

La carpeta `data` será la carpeta local de Windows donde se guardará el archivo inicial.

---

## Paso 3. Crear el archivo de eventos en Windows

Cree el archivo:

```text
taller_hadoop_unidad2\data\eventos_tienda.txt
```

Pegue este contenido:

```text
Bogota web clic_producto celular
Bogota app agregar_carrito celular
Medellin web clic_producto tablet
Cali app compra tablet
Bogota web clic_producto computador
Medellin app abandono_carrito computador
Cali web compra celular
Bogota app compra celular
Barranquilla web clic_producto tablet
Bogota app agregar_carrito celular
Medellin app clic_producto computador
Cali web abandono_carrito tablet
Bogota web compra celular
Medellin app agregar_carrito computador
Cali app clic_producto tablet
```

Verifique en PowerShell:

```powershell
dir data
```

Debe aparecer:

```text
eventos_tienda.txt
```

En este momento el archivo está únicamente en Windows. Todavía no está en HDFS.

---

## Paso 4. Crear el archivo `hadoop.env`

En la carpeta principal `taller_hadoop_unidad2`, cree:

```text
hadoop.env
```

Pegue:

```env
CORE-SITE.XML_fs.defaultFS=hdfs://namenode:9000

HDFS-SITE.XML_dfs.namenode.rpc-address=namenode:9000
HDFS-SITE.XML_dfs.namenode.name.dir=file:///hadoop/dfs/name
HDFS-SITE.XML_dfs.datanode.data.dir=file:///hadoop/dfs/data
HDFS-SITE.XML_dfs.replication=1

MAPRED-SITE.XML_mapreduce.framework.name=yarn

YARN-SITE.XML_yarn.resourcemanager.hostname=resourcemanager
YARN-SITE.XML_yarn.nodemanager.aux-services=mapreduce_shuffle
```

Este archivo configura el funcionamiento básico de HDFS y YARN. HDFS será el sistema de archivos distribuido; YARN administrará los trabajos de procesamiento.

---

## Paso 5. Crear el archivo `docker-compose.yml`

En la carpeta principal `taller_hadoop_unidad2`, cree:

```text
docker-compose.yml
```

Pegue:

```yaml
services:
  namenode:
    image: apache/hadoop:3.4.1
    hostname: namenode
    container_name: hadoop-namenode
    command: >
      bash -c "
      if [ ! -d /hadoop/dfs/name/current ]; then
        hdfs namenode -format -force -nonInteractive;
      fi;
      hdfs namenode
      "
    ports:
      - "9870:9870"
      - "9000:9000"
    env_file:
      - ./hadoop.env
    volumes:
      - namenode_data:/hadoop/dfs/name
      - ./data:/data

  datanode:
    image: apache/hadoop:3.4.1
    hostname: datanode
    container_name: hadoop-datanode
    command: ["hdfs", "datanode"]
    env_file:
      - ./hadoop.env
    volumes:
      - datanode_data:/hadoop/dfs/data
    depends_on:
      - namenode

  resourcemanager:
    image: apache/hadoop:3.4.1
    hostname: resourcemanager
    container_name: hadoop-resourcemanager
    command: ["yarn", "resourcemanager"]
    ports:
      - "8088:8088"
    env_file:
      - ./hadoop.env
    depends_on:
      - namenode
      - datanode

  nodemanager:
    image: apache/hadoop:3.4.1
    hostname: nodemanager
    container_name: hadoop-nodemanager
    command: ["yarn", "nodemanager"]
    env_file:
      - ./hadoop.env
    depends_on:
      - resourcemanager

volumes:
  namenode_data:
  datanode_data:
```

Verifique:

```powershell
dir
dir data
```

Debe tener:

```text
taller_hadoop_unidad2
├── docker-compose.yml
├── hadoop.env
└── data
    └── eventos_tienda.txt
```

La línea:

```yaml
- ./data:/data
```

significa que la carpeta `data` de Windows será visible dentro del contenedor Hadoop como `/data`.

---

## Paso 6. Iniciar Hadoop con Docker

En PowerShell, dentro de `taller_hadoop_unidad2`, ejecute:

```powershell
docker compose up -d
```

Luego verifique:

```powershell
docker ps
```

Debe ver contenedores similares a:

```text
hadoop-namenode
hadoop-datanode
hadoop-resourcemanager
hadoop-nodemanager
```

El comando `docker compose up` inicia los servicios definidos en el archivo Compose; con `-d`, los deja ejecutándose en segundo plano.

---

## Paso 7. Revisar Hadoop desde el navegador

Abra:

```text
http://localhost:9870
```

Esta interfaz corresponde a HDFS y permite revisar el estado del **NameNode**.

Luego abra:

```text
http://localhost:8088
```

Esta interfaz corresponde a **YARN**, donde se revisan los trabajos ejecutados.

---

## Paso 8. Entrar al contenedor Hadoop

En PowerShell, ejecute:

```powershell
docker exec -it hadoop-namenode bash
```

Compruebe que está dentro del contenedor:

```bash
hostname
```

Debe aparecer:

```text
namenode
```

Desde este punto, los comandos se ejecutan dentro del contenedor Hadoop, no directamente en Windows.

---

## Paso 9. Verificar el archivo dentro del contenedor

Ejecute dentro del contenedor:

```bash
ls /data
```

Debe aparecer:

```text
eventos_tienda.txt
```

El archivo sigue estando en Windows, pero Docker lo muestra dentro del contenedor como `/data/eventos_tienda.txt`.

```text
Windows:
taller_hadoop_unidad2\data\eventos_tienda.txt

Contenedor:
 /data/eventos_tienda.txt
```

Todavía no está en HDFS.

---

## Paso 10. Crear una carpeta en HDFS

Ejecute:

```bash
hdfs dfs -mkdir -p /usuario/entrada
```

Verifique:

```bash
hdfs dfs -ls /usuario
```

Debe aparecer:

```text
entrada
```

La ruta `/usuario/entrada` pertenece a HDFS. No es una carpeta de Windows ni una carpeta común del contenedor.

```text
/data
Carpeta del contenedor conectada con Windows.

/usuario/entrada
Carpeta del sistema de archivos distribuido HDFS.
```

---

## Paso 11. Cargar el archivo en HDFS

Ejecute:

```bash
hdfs dfs -put /data/eventos_tienda.txt /usuario/entrada/
```

Verifique:

```bash
hdfs dfs -ls /usuario/entrada
```

Debe aparecer:

```text
eventos_tienda.txt
```

Lea el archivo desde HDFS:

```bash
hdfs dfs -cat /usuario/entrada/eventos_tienda.txt
```

El comando `-put` copia un archivo hacia HDFS.

```text
Windows
taller_hadoop_unidad2\data\eventos_tienda.txt
        ↓
Contenedor
/data/eventos_tienda.txt
        ↓
HDFS
/usuario/entrada/eventos_tienda.txt
```

En un clúster real, HDFS puede dividir el archivo en bloques y almacenarlos en diferentes DataNodes.

---

## Paso 12. Ejecutar MapReduce WordCount

Ejecute:

```bash
hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar wordcount /usuario/entrada /usuario/salida_eventos
```

Verifique:

```bash
hdfs dfs -ls /usuario/salida_eventos
```

Debe aparecer:

```text
_SUCCESS
part-r-00000
```

MapReduce lee datos desde una carpeta de entrada en HDFS y escribe el resultado en otra carpeta de HDFS.

```text
Entrada HDFS:
/usuario/entrada

Salida HDFS:
/usuario/salida_eventos
```

---

## Paso 13. Consultar el resultado

Ejecute:

```bash
hdfs dfs -cat /usuario/salida_eventos/part-r-00000
```

Resultado esperado aproximado:

```text
Barranquilla        1
Bogota              6
Cali                4
Medellin            4
abandono_carrito    2
agregar_carrito     3
app                 8
celular             6
clic_producto       6
compra              4
computador          4
tablet              5
web                 7
```

La fase **Map** convierte cada palabra en un par del tipo `(palabra, 1)`. La fase **Reduce** agrupa las palabras iguales y suma sus apariciones.

```text
Map:
(Bogota, 1)
(Bogota, 1)
(Cali, 1)

Reduce:
Bogota = 2
Cali = 1
```

---

## Paso 14. Interpretar el caso

Complete:

| Elemento | Resultado | Interpretación |
|---|---:|---|
| Ciudad más frecuente |  | Ciudad con más actividad digital |
| Canal más frecuente |  | Canal más usado: `web` o `app` |
| Evento más frecuente |  | Acción más común de los usuarios |
| Producto más frecuente |  | Producto más presente en eventos |

Responda:

1. ¿Qué ciudad generó más eventos?
2. ¿Qué canal fue más usado?
3. ¿Qué evento aparece más?
4. ¿Qué producto aparece más?
5. ¿Por qué este análisis sería fácil con 15 líneas, pero difícil con 50 millones de líneas?
6. ¿Qué ventaja ofrece HDFS cuando los archivos son muy grandes?
7. ¿En qué casos usaría SQL Server u Oracle en lugar de Hadoop?
8. ¿En qué casos usaría MongoDB o una base NoSQL en lugar de Hadoop?
9. ¿En qué casos usaría Hadoop en lugar de SQL Server, Oracle o MongoDB?

Con 15 líneas, Excel o un conteo manual son suficientes. Con 50 millones de líneas, el archivo podría ocupar cerca de **5 GB** si cada línea pesa alrededor de **100 bytes**. En ese escenario, el análisis local empieza a ser lento y difícil de repetir. Hadoop permite guardar el archivo en HDFS y procesarlo por lotes. Las bases relacionales son más adecuadas cuando los datos ya tienen estructura definida, relaciones entre tablas, reglas de integridad y consultas SQL frecuentes. Las bases NoSQL, como MongoDB, son más adecuadas cuando se necesita almacenar documentos flexibles, por ejemplo eventos en JSON, perfiles de usuarios o catálogos con estructuras variables.

---

## Paso 15. Apagar Hadoop

Primero salga del contenedor:

```bash
exit
```

Luego, en PowerShell y dentro de `taller_hadoop_unidad2`, ejecute:

```powershell
docker compose down
```

Para borrar también los datos internos de HDFS y empezar desde cero:

```powershell
docker compose down -v
```

Use `docker compose down -v` solo si quiere reiniciar completamente el taller.

---

# 4. Reto propuesto

## Reto: analizar eventos de una campaña de descuentos

Repita el mismo procedimiento con un nuevo archivo.

---

## 1. Crear archivo nuevo en Windows

En:

```text
taller_hadoop_unidad2\data
```

cree:

```text
campania_descuentos.txt
```

Pegue:

```text
Bogota app clic_producto descuento
Bogota app compra descuento
Cali web clic_producto descuento
Medellin app abandono_carrito descuento
Bogota web agregar_carrito descuento
Cali app compra descuento
Medellin web clic_producto descuento
Bogota app compra descuento
Barranquilla web clic_producto descuento
Cali web abandono_carrito descuento
Medellin app agregar_carrito descuento
Bogota app clic_producto descuento
```

---

## 2. Entrar al contenedor

```powershell
docker exec -it hadoop-namenode bash
```

---

## 3. Verificar el archivo

```bash
ls /data
```

Debe aparecer:

```text
campania_descuentos.txt
```

---

## 4. Crear carpeta en HDFS

```bash
hdfs dfs -mkdir -p /usuario/campania
```

---

## 5. Subir archivo a HDFS

```bash
hdfs dfs -put /data/campania_descuentos.txt /usuario/campania/
```

---

## 6. Ejecutar WordCount

```bash
hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar wordcount /usuario/campania /usuario/salida_campania
```

---

## 7. Consultar resultado

```bash
hdfs dfs -cat /usuario/salida_campania/part-r-00000
```

---

## 8. Interpretar

| Elemento | Resultado | Interpretación |
|---|---:|---|
| Ciudad más frecuente |  | Ciudad con mayor actividad en la campaña |
| Canal más frecuente |  | Canal más usado durante la campaña |
| Evento más frecuente |  | Acción más repetida |
| Palabra `descuento` |  | Total de eventos asociados a la campaña |

Responda:

1. ¿En qué ciudad tuvo más actividad la campaña?
2. ¿Qué canal tuvo mayor participación?
3. ¿Hubo más compras, clics o abandonos de carrito?
4. ¿Qué decisión de marketing podría tomar la empresa?
5. ¿Qué ventaja tendría Hadoop si la campaña generara millones de registros?
6. ¿Qué diferencia hay entre guardar el archivo en Windows y cargarlo en HDFS?
7. ¿Este caso sería mejor para Hadoop, Excel, una base relacional o una base NoSQL? Justifique.

---

## Entregable

El estudiante debe entregar:

1. Captura de la carpeta `taller_hadoop_unidad2`.
2. Captura de la carpeta `data`.
3. Captura de `docker ps`.
4. Captura de `http://localhost:9870`.
5. Captura de `http://localhost:8088`.
6. Resultado de WordCount para `eventos_tienda.txt`.
7. Tabla de interpretación del caso principal.
8. Resultado del reto `campania_descuentos.txt`.
9. Tabla de interpretación del reto.
10. Párrafo final comparando Windows, HDFS, SQL Server/Oracle, MongoDB/NoSQL y Hadoop.
