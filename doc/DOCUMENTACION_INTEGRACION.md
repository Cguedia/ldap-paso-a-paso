# Documentación de integración LDAP y Apache

## 1. Objetivo

Esta práctica despliega un entorno virtual con tres máquinas Debian gestionadas mediante Vagrant y VirtualBox. El directorio LDAP centraliza usuarios y grupos, y Apache utiliza LDAP para autenticar el acceso a un recurso web privado.

## 2. Entorno y direccionamiento

| Máquina | Función | Dirección de red privada |
|---|---|---|
| `dns` | Máquina prevista para el servicio DNS | `192.168.57.5` |
| `negocio` | Servidor web Apache | `192.168.57.7` |
| `ldap` | Servidor OpenLDAP | `192.168.57.8` |

Las capturas 01 muestran las tres máquinas en estado `running (virtualbox)`.



## 3. Integración de Apache con LDAP

Apache está instalado en la máquina `negocio` (`192.168.57.7`). La configuración protege la ruta `/privado/` y consulta el servidor LDAP (`192.168.57.8`, puerto `389`).

### 3.1 Módulos utilizados

La integración requiere los módulos de Apache:

- `ldap`
- `authnz_ldap`

Se habilitaron mediante `a2enmod`. La configuración de autenticación se habilitó con:

```bash
sudo a2enconf ldap-auth
```

### 3.2 Parámetros de búsqueda LDAP

La URL LDAP configurada es:

```text
ldap://192.168.57.8:389/ou=Usuarios,dc=cristobal,dc=test?uid?sub?(objectClass=inetOrgPerson)
```

Sus componentes son:

| Parámetro | Significado |
|---|---|
| `ldap://192.168.57.8:389` | Servidor LDAP y puerto |
| `ou=Usuarios,dc=cristobal,dc=test` | Base de búsqueda de usuarios |
| `uid` | Atributo usado como identificador de inicio de sesión |
| `sub` | Búsqueda en el subárbol |
| `(objectClass=inetOrgPerson)` | Filtro de entradas de usuario |


La regla se aplica al recurso `/privado`.


## 5. Comprobaciones y evidencias

### 5.1 Estado de las máquinas

La captura 01 muestra `dns`, `negocio` y `ldap` en ejecución.

### 5.2 Creación del directorio

Las capturas 02–12 documentan la configuración inicial de OpenLDAP, la creación de OUs, el grupo y el usuario.

### 5.3 Autenticación del usuario

La captura 13 muestra el comando:

```bash
ldapwhoami -x -D "uid=jdoe,ou=Usuarios,dc=cristobal,dc=test" -W
```

La salida observada devuelve:

```text
dn:uid=jdoe,ou=Usuarios,dc=cristobal,dc=test
```

Esto acredita que las credenciales introducidas fueron aceptadas por LDAP.

### 5.4 Consulta del árbol LDAP completo

La evidencia recibida incluye una consulta de la entrada base del directorio, pero **no incluye una salida de `ldapsearch` que muestre el árbol completo**. Para obtener esa evidencia, ejecutar en la máquina `ldap`:

```bash
ldapsearch -x -LLL -H ldap://localhost \
  -D "cn=admin,dc=cristobal,dc=test" -W \
  -b "dc=cristobal,dc=test"
```

Guardar una captura donde se vean las entradas base, `ou=Usuarios`, `ou=Grupos`, `uid=jdoe` y `cn=webusers`. No mostrar ni fotografiar la contraseña introducida.

### 5.5 Prueba HTTP de Apache

La documentación de configuración no sustituye a la prueba real. En `negocio`, comprobar el acceso válido:

```bash
curl -i -u jdoe http://localhost/privado/
```

Introducir la contraseña de laboratorio de `jdoe` cuando `curl` la solicite. La prueba correcta debe devolver `HTTP/1.1 200 OK` y el contenido de la página privada.

A continuación, probar una contraseña incorrecta:

```bash
curl -i -u jdoe http://localhost/privado/
```

Introducir una contraseña deliberadamente incorrecta. La respuesta esperada es `HTTP/1.1 401 Unauthorized`.

**Las capturas recibidas hasta ahora no incluyen estas dos respuestas HTTP.** Añadirlas a `capturas/` y enlazarlas en esta sección cuando se hayan obtenido.

## 6. Relación de capturas incluidas

Las capturas se guardan en la carpeta `capturas/`. Se han numerado en el orden de recepción. En las copias incluidas se han ocultado los valores de hash que aparecían en algunas imágenes.

### Captura 01

Estado de Vagrant: las máquinas dns, negocio y ldap aparecen en ejecución.

![Captura 01](../capturas/1.png)

### Captura 02

Pantalla de configuración del paquete slapd solicitando la contraseña administrativa. No se muestra la contraseña.

![Captura 02](../capturas/2.png)

### Captura 03

Configuración del dominio DNS de LDAP: cristobal.test.

![Captura 03](../capturas/3.png)

### Captura 04

Consulta de la entrada base del directorio: dc=cristobal,dc=test y organización Empresa S.A.

![Captura 04](../capturas/4.png)

### Captura 05

Creación de la carpeta compartida files/ldif.

![Captura 05](../capturas/5.png)

### Captura 06

Contenido del LDIF que crea las unidades organizativas Usuarios y Grupos.

![Captura 06](../capturas/6.png)

### Captura 07

Carga correcta de las unidades organizativas mediante ldapadd.

![Captura 07](../capturas/7.png)

### Captura 08

Definición LDIF del grupo posixGroup webusers, con gidNumber 2000 y memberUid jdoe.

![Captura 08](../capturas/8.png)

### Captura 09

Carga correcta del grupo webusers mediante ldapadd.

![Captura 09](../capturas/9.png)

### Captura 10

Generación de un hash de contraseña con slappasswd. El valor del hash se ha ocultado en esta copia.

![Captura 10](../capturas/10.png)

### Captura 11

Definición del usuario jdoe en usuarios.ldif. El hash de userPassword se ha ocultado en esta copia.

![Captura 11](../capturas/11.png)

### Captura 12

Carga correcta de la entrada uid=jdoe mediante ldapadd.

![Captura 12](../capturas/12.png)

### Captura 13

Autenticación LDAP correcta de jdoe: ldapwhoami devuelve su DN.

![Captura 13](../capturas/13.png)

### Captura 14

Generación adicional de un hash con slappasswd. El valor del hash se ha ocultado en esta copia.

![Captura 14](../capturas/14.png)

### Captura 15

Archivo ldap-reader.conf que permite a Apache consultar el directorio LDAP sin necesidad de autenticación. El valor del hash se ha ocultado en esta copia.

![Captura 15](../capturas/15.png)

### Captura 16

 los módulos de Apache necesarios para la autenticación LDAP.

![Captura 15](../capturas/18.png)

![Captura 15](../capturas/20.png)

### Captura 17

Fichero de configuración de Apache ldap-auth.conf que protege la ruta /privado/ y consulta el servidor LDAP.
![Captura 15](../capturas/19.png)

### Capturas o informe de pruebas (Logs):







Salida de la consulta ldapsearch sobre el árbol completo (dc=tunombre,dc=test).

![Captura 15](../capturas/16.png)



Salida de la consulta ldapsearch sobre el árbol completo (dc=tunombre,dc=test) mostrando la entrada base, ou=Usuarios, ou=Grupos, uid=jdoe y cn=webusers.

![Captura 15](../capturas/17.png)




![Captura 15](../capturas/22-no-entra.png)

Acceso no autorizado a la página privada de Apache con usuario jdoe y contraseña incorrecta. La respuesta HTTP es 401 Unauthorized.

![Captura 15](../capturas/23-si-entra.png)

Acceso satisfactorio a la página privada de Apache con usuario jdoe y contraseña correcta. La respuesta HTTP es 200 OK.

