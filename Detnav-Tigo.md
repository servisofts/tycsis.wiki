Detalle navegacion 

# Resumen Gerencial

Se requiere realizar el Upgrade de versión de Softtware de PCRF, con la finalidad de cumplir con los controles SOX y tener implementada la última versión vigente.

![image](https://user-images.githubusercontent.com/7370358/205217549-21f7b5a3-f28c-4f6c-a27e-745cdf703764.png)

![image](https://user-images.githubusercontent.com/7370358/205217565-167ad337-3250-4209-96a4-6e73b2ab94c3.png)



Con este upgrade de la versión del PCRF, se van a generar nuevos formatos de archivos Logs que contienen información de la navegación de los clientes.


# Restricciones y metas de arquitectura

![image](https://user-images.githubusercontent.com/7370358/205217772-926d2441-b908-4b30-8326-3ae817b37d4e.png)

# Requisitos Funcionales

Se tiene que realizar un cambio en proceso Oracle, el cambio consiste modificar el proceso actual (proceso que realiza la lectura de Logs del PRS y carga los datos en una base de datos Oracle) y que puede leer los nuevos campos que se van a generar en el nuevo formato del archivo LOG. Se tiene que realizar el desarrollo y modificación en los siguientes procesos: 
1. Importador (lenguaje de programación java) 
2. Acumulador (lenguaje de programación Python)

![image](https://user-images.githubusercontent.com/7370358/205217868-f48531c7-e8db-496f-b874-fff177d3eb85.png)

La estructura de los nuevos campos se describe en el anexo 2. Se tiene que mantener el tiempo de procesamiento de este flujo. No modificar la estructura de la base de datos. La estructura se muestra en el anexo 1. No modificar la arquitectura de la solución.

# Anexo 1
## Diagrama de Base de Datos Oracle
![image](https://user-images.githubusercontent.com/7370358/205218308-958d0e32-ed8a-441f-b0d5-1c3c03fb99c3.png)

# Anexo 2
## Diferencias de campos
![image](https://user-images.githubusercontent.com/7370358/205218370-7fb4c25a-a75c-4cfa-92d3-bdd266f8a729.png)

## Nuevos campos
![image](https://user-images.githubusercontent.com/7370358/205218399-4b337402-70ed-4d70-8a84-7c8d8b123267.png)

# RNF-001: Tecnologías
El lenguaje que se tiene son los que tiene la solución actualmente: 
- [Java](https://en.wikipedia.org/wiki/Java_(programming_language))
- [Spark](https://spark.apache.org/)
- [Scala](https://www.scala-lang.org/)
- [Python](https://www.python.org/)
- [Oracle](https://www.oracle.com/database/)
- [Cassandra](https://cassandra.apache.org/_/index.html)
- [Sistema operativo linux red hat Enterprise 6.9](https://www.redhat.com/en)

# Instalacion de entorno detnav spark

Requeriminetos
- Java 8


Descargamos detnav-1.0.tar.gz dentro de /opt/

- [Descargamos de Servisofts](https://repo.servisofts.com/client/tycsis/detnav/1.0/detnav-1.0.tar.gz)

```bash

cd  /opt/
tar -xvf detnav-1.0.tar.gz

```

Registramos la variable de entorno en el archivo ~/.bashrc or ~/.zshrc 

```bash

detnavuser@detnavnode:~$ vim ~/.bashrc

export DETNAV_HOME=/opt/detnav-1.0
export PATH=$PATH:$DETNAV_HOME

```
Ahora cargue las variables de entorno en la sesión abierta ejecutando el siguiente comando

```bash
detnavuser@detnavnode:~$ source ~/.bashrc

```

Provamos que funcione 

```bash
detnavuser@detnavnode:~$ detnav -h
# Deberia tener esta respuesta
Usage: detnav 0 [OPTIONS] COMMAND

Options:
  -h --help
  -v --version

Commands:
  compile           cmd/compile/index
  spark             cmd/spark/index

Run 'detnav COMMAND --help' for more information on a command.

To get more help with detnav, check out our guides at

```

Ajustamos las configuraciones de nuestro spark (/opt/detnav-1.0/detnav.conf)

```bash
    
detnavuser@detnavnode:~$ vim /opt/detnav-1.0/detnav.conf
# Add below lines at the end of the .bashrc file.
SPARK_DIR="/opt/detnav-1.0/resources/spark/spark-2.2.1-bin-hadoop2.7"
SPARK_MASTER="spark://10.85.18.48:7077"
SPARK_MASTER_IP="10.85.18.48"
SPARK_WORKER_INSTANCES=1
IMPORTADOR_JAR_DIR="/opt/detnav-1.0/resources/importdetnavtigo_2.11-1.0.jar"

```


Aplicamos los cambios al spark con el siguiente comando

```bash
detnav spark setup
```

Esta seria la respuesta correcta
```bash
SPARK_DIR=/opt/detnav-1.0/resources/spark/spark-2.2.1-bin-hadoop2.7
SPARK_MASTER=spark://10.85.18.48:7077
SPARK_MASTER_IP=10.85.18.48
SPARK_WORKER_INSTANCES=1
Starting setup config on spark
Permisiion to file:
Create config/spark-env.sh:
SPARK_MASTER_IP=10.85.18.48
SPARK_WORKER_INSTANCES=1
SPARK_MASTER_HOST=10.85.18.48
chmod 777 to config/spark-env.sh
Create config/slaves:
10.85.18.48
chmod 777 to config/slaves

```

stop master and slave
```bash
detnav spark stop
```


start master and slave
```bash
detnav spark start
```


Para encender el 
```bash
detnav spark sumbit importador
```



# EXTRAS

start only master 
```bash
detnav spark start -m
```

start only slave 
```bash
detnav spark start -s
```

stop only master 
```bash
detnav spark stop -m
```

stop only slave 
```bash
detnav spark stop -s
```


# MAC
para cambiar el java en la mac
```bash

rickypazd@Ricardos-MacBook-Pro ricky-sh % /usr/libexec/java_home -V
Matching Java Virtual Machines (4):
    11.0.10 (x86_64) "AdoptOpenJDK" - "AdoptOpenJDK 11" /Library/Java/JavaVirtualMachines/adoptopenjdk-11.jdk/Contents/Home
    1.8.111.14 (x86_64) "Oracle Corporation" - "Java" /Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home
    1.8.0_292 (x86_64) "AdoptOpenJDK" - "AdoptOpenJDK 8" /Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home
    1.8.0_111 (x86_64) "Oracle Corporation" - "Java SE 8" /Library/Java/JavaVirtualMachines/jdk1.8.0_111.jdk/Contents/Home
    /usr/libexec/java_home -V

rickypazd@Ricardos-MacBook-Pro ricky-sh % export JAVA_HOME=`/usr/libexec/java_home -v 1.8.0`
rickypazd@Ricardos-MacBook-Pro ricky-sh % export JAVA_HOME=`/usr/libexec/java_home -v 11`

```