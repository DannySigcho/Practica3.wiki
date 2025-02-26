# implementación de diversos servicios básicos (DNS, Apache, Postfix, Dovecot) en CentOS 9
### **Estudiante:** Danny Sigcho
### Datos
* Ip del Servidor: 192.168.18.21
* Dominio: danny2025.com
## Paso 1: Configuración inicial del servidor
### Instalar CentOS 9:

* Instalar CentOS 9 en una máquina virtual (VM).procurar de que la red esté configurada correctamente y que la IP estática sea 192.168.18.21.
### Actualizar el sistema:
> sudo dnf update -y
### Instalar herramientas básicas:
> sudo dnf install -y vim wget curl net-tools
## Paso 2: Configurar DNS local
### Instalar BIND (servidor DNS):
> sudo dnf install -y bind bind-utils
### Configurar BIND:
* Editar el archivo de configuración principal de BIND:
> sudo nano /etc/named.conf
* Modificar las siguientes líneas:
> `options {
    listen-on port 53 { 127.0.0.1; 192.168.18.21; };
    allow-query     { localhost; 192.168.18.0/24; };
    recursion yes;
};`
* Agregar la zona para el dominio danny2025.com:
> zone "danny2025.com" IN {
    type master;
    file "/var/named/danny2025.com.zone";
    allow-update { none; };
};
### Crear el archivo de zona:
* Crear el archivo de zona:
> sudo nano /var/named/danny2025.com.zone
* Agregar el siguiente contenido:
> `$TTL 86400
@   IN  SOA     ns1.danny2025.com. admin.danny2025.com. (
                2023101001 ; Serial
                3600       ; Refresh
                1800       ; Retry
                1209600    ; Expire
                86400 )    ; Minimum TTL
@   IN  NS      ns1.danny2025.com.
@   IN  A       192.168.18.21
ns1 IN  A       192.168.18.21
www IN  A       192.168.18.21
mail IN A       192.168.18.21`
### Configurar el archivo de resolución inversa:
* Editar el archivo de configuración de BIND nuevamente:
> sudo nano /etc/named.conf
### Agregar la zona inversa:
> `zone "18.168.192.in-addr.arpa" IN {
    type master;
    file "/var/named/192.168.18.rev";
    allow-update { none; };
};`
### Crear el archivo de zona inversa:
> sudo vim /var/named/192.168.18.rev
### Agregar el siguiente contenido:
> `$TTL 86400
@   IN  SOA     ns1.danny2025.com. admin.danny2025.com. (
                2023101001 ; Serial
                3600       ; Refresh
                1800       ; Retry
                1209600    ; Expire
                86400 )    ; Minimum TTL
@   IN  NS      ns1.danny2025.com.
21  IN  PTR     danny2025.com.`
### Iniciar y habilitar el servicio BIND:
> sudo systemctl start named
> sudo systemctl enable named
### Configurar el cliente para usar el DNS local:
* Editar el archivo /etc/resolv.conf:
> sudo nano /etc/resolv.conf
* Agregar la siguiente línea:
> nameserver 192.168.18.21
## Paso 3: Instalar y configurar Apache
* Instalar Apache:
> sudo dnf install -y httpd
### Configurar Apache:
* Crear un archivo de configuración para el dominio danny2025.com:
> sudo nano /etc/httpd/conf.d/danny2025.com.conf
* Agregar el siguiente contenido:
> `<VirtualHost *:80>
    ServerAdmin webmaster@danny2025.com
    DocumentRoot "/var/www/html/danny2025.com"
    ServerName danny2025.com
    ServerAlias www.danny2025.com
    ErrorLog "/var/log/httpd/danny2025.com-error_log"
    CustomLog "/var/log/httpd/danny2025.com-access_log" common
</VirtualHost>`
### Crear el directorio del sitio web:
> sudo mkdir -p /var/www/html/danny2025.com
> sudo echo "Bienvenido a danny2025.com" > /var/www/html/danny2025.com/index.html
### Iniciar y habilitar Apache:
> sudo systemctl start httpd
> sudo systemctl enable httpd
### Probar el sitio web:
* 
![image](https://github.com/user-attachments/assets/a169e8d5-279f-4600-b162-d06e758d5750)

## Paso 4: Instalar y configurar un servidor de correo (Postfix y Dovecot)
### Instalar Postfix y Dovecot:
> sudo dnf install -y postfix dovecot
### Configurar Postfix:
* Editar el archivo de configuración principal de Postfix:
> sudo nano /etc/postfix/main.cf
* Modificar las siguientes líneas:
> `myhostname = mail.danny2025.com
mydomain = danny2025.com
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 192.168.18.0/24, 127.0.0.0/8
home_mailbox = Maildir/`
### Configurar Dovecot:
* Editar el archivo de configuración principal de Dovecot:
> sudo nano /etc/dovecot/dovecot.conf
* Modificar las siguientes líneas:
> protocols = imap pop3 lmtp
> mail_location = maildir:~/Maildir
### Crear usuarios para el correo:
* Crear un usuario:
> sudo adduser danny01
> sudo passwd danny01
* Crear el directorio Maildir:
> sudo -u danny01 mkdir /home/danny01/Maildir
### Iniciar y habilitar Postfix y Dovecot:
> sudo systemctl start postfix
> sudo systemctl enable postfix
> sudo systemctl start dovecot
> sudo systemctl enable dovecot
