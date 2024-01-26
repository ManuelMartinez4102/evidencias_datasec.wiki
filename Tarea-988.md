# scripts 1

```
import socket

target_host = "www.google.com"
target_port = 80

# Crear un objeto de socket
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Conectar a la cliente
client.connect((target_host,target_port))

# enviar algunos datos
client.send("GET / HTTP/1.1\r\nHost: google.com\r\n\r\n")


# recibir algunos datos
response = client.recv(4096)

print (response)

```

# scripts 2
```
import socket

# Definir el host y el puerto objetivo
target_host = "127.0.0.1"
target_port = 80

# Crear un objeto socket
# AF_INET indica que será un socket de red IPv4
# SOCK_DGRAM indica que será un socket UDP
client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# Enviar algunos datos
# En Python 3, es necesario convertir la cadena a bytes
# usando la función str.encode()
client.sendto(b"AAABBBCCC", (target_host, target_port))

# Recibir algunos datos
# recvfrom devuelve los datos recibidos y la dirección del emisor
data, addr = client.recvfrom(4096)

# Imprimir los datos recibidos
# En Python 3, print es una función
print(data)


```
# scripts 3
```
import socket
import threading

# IP y puerto donde el servidor estará escuchando
bind_ip = "0.0.0.0"
bind_port = 9999

# Crear un objeto socket para manejar conexiones
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

#  Asociar el socket con la IP y el puerto específicos
server.bind((bind_ip, bind_port))

#  Comenzar a escuchar conexiones
server.listen(5)
print("[*] Escuchando en %s:%d" % (bind_ip, bind_port))

# Esta es nuestra función para manejar clientes
def handle_client(client_socket):
    # Imprimir lo que el cliente envía
    request = client_socket.recv(1024)
    print("[*] Recibido: %s" % request.decode())

    # Enviar un paquete de vuelta
    client_socket.send(b"ACK!")
    client_socket.close()

# Bucle principal del servidor
while True:
    #  Aceptar una conexión entrante
    client, addr = server.accept()
    print("[*] Conexión aceptada de: %s:%d" % (addr[0], addr[1]))

    #  Crear un hilo para manejar los datos entrantes del cliente
    client_handler = threading.Thread(target=handle_client, args=(client,))
    client_handler.start()


```
# scripts 4
```
import sys
import socket
import getopt
import threading
import subprocess

# Definición de variables globales
listen = False
command = False
upload = False
execute = ""
target = ""
upload_destination = ""
port = 0

#  Función para mostrar cómo se usa la herramienta
def usage():
    print("BHP Net Tool")
    print()
    print("Usage: bhpnet.py -t target_host -p port")
    print("-l --listen - escuchar en [host]:[port] para conexiones entrantes")
    print("-e --execute=file_to_run - ejecutar el archivo dado al recibir una conexión")
    print("-c --command - inicializar un shell de comandos")
    print("-u --upload=destination - al recibir una conexión, subir un archivo y escribir en [destination]")
    print()
    print("Ejemplos:")
    print("bhpnet.py -t 192.168.0.1 -p 5555 -l -c")
    print("bhpnet.py -t 192.168.0.1 -p 5555 -l -u=c:\\target.exe")
    print("bhpnet.py -t 192.168.0.1 -p 5555 -l -e=\"cat /etc/passwd\"")
    print("echo 'ABCDEFGHI' | ./bhpnet.py -t 192.168.11.12 -p 135")
    sys.exit(0)

# Función principal
def main():
    global listen
    global port
    global execute
    global command
    global upload_destination
    global target

    # Verificar si se proporcionaron argumentos en la línea de comandos
    if not len(sys.argv[1:]):
        usage()

    #  Procesar las opciones de la línea de comandos
    try:
        opts, args = getopt.getopt(sys.argv[1:], "hle:t:p:cu:", ["help", "listen", "execute", "target", "port", "command", "upload"])
    except getopt.GetoptError as err:
        print(str(err))
        usage()

    # Asignar las opciones a las variables correspondientes
    for o, a in opts:
        if o in ("-h", "--help"):
            usage()
        elif o in ("-l", "--listen"):
            listen = True
        elif o in ("-e", "--execute"):
            execute = a
        elif o in ("-c", "--command"):
            command = True
        elif o in ("-u", "--upload"):
            upload_destination = a
        elif o in ("-t", "--target"):
            target = a
        elif o in ("-p", "--port"):
            port = int(a)
        else:
            assert False, "Opción no manejada"

    #  Comprobar si se va a escuchar o solo se enviarán datos desde stdin
    if not listen and len(target) and port > 0:
        # Leer el buffer desde la línea de comandos
        # Esto se bloqueará, así que envía CTRL-D si no estás enviando entrada a stdin
        buffer = sys.stdin.read()
        # Enviar los datos
        client_sender(buffer)

    # Si se va a escuchar, potencialmente se subirán cosas, se ejecutarán comandos, y se creará un shell
    if listen:
        server_loop()

def client_sender(buffer):
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    try:
        # Conectar al host y puerto objetivo
        client.connect((target, port))

        #  Si el buffer contiene datos, enviarlos
        if len(buffer):
            client.send(buffer.encode())

        while True:
            # Esperar por datos de respuesta
            recv_len = 1
            response = ""

            #  Recibir datos hasta que no haya más
            while recv_len:
                data = client.recv(4096)
                recv_len = len(data)
                response += data.decode()

                if recv_len < 4096:
                    break

            print(response, end="")

            # Esperar más entrada del usuario
            buffer = input("")
            buffer += "\n"

            # Enviar la nueva entrada
            client.send(buffer.encode())

    except Exception as e:
        print(f"[*] Excepción! Saliendo. Error: {e}")

    # Cerrar la conexión
    client.close()
def server_loop():
    global target
    # Si no se define un objetivo, escuchamos en todas las interfaces
    if not len(target):
        target = "0.0.0.0"
    
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.bind((target, port))
    server.listen(5)

    while True:
        # Aceptar una conexión entrante
        client_socket, addr = server.accept()

        # Crear un hilo para manejar el nuevo cliente
        client_thread = threading.Thread(target=client_handler, args=(client_socket,))
        client_thread.start()

def run_command(command):
    # Eliminar el salto de línea
    command = command.rstrip()

    # Ejecutar el comando y obtener la salida
    try:
        #  Ejecutar el comando y capturar la salida
        output = subprocess.check_output(command, stderr=subprocess.STDOUT, shell=True)
    except Exception as e:
        # En caso de error, enviar un mensaje de fallo
        output = f"Failed to execute command.\r\nError: {e}"

    # Devolver la salida al cliente
    return output

def client_handler(client_socket):
    global upload
    global execute
    global command

    #  Comprobar si se necesita subir un archivo
    if len(upload_destination):
        # Leer todos los bytes y escribirlos en nuestro destino
        file_buffer = ""
        # Seguir leyendo datos hasta que no haya más disponibles
        while True:
            data = client_socket.recv(1024)
            if not data:
                break
            else:
                file_buffer += data

        #  Intentar escribir estos bytes en un archivo
        try:
            file_descriptor = open(upload_destination, "wb")
            file_descriptor.write(file_buffer)
            file_descriptor.close()
            # Confirmar que el archivo se guardó correctamente
            client_socket.send(f"Successfully saved file to {upload_destination}\r\n".encode())
        except Exception as e:
            # Enviar mensaje si falla la escritura del archivo
            client_socket.send(f"Failed to save file to {upload_destination}\r\nError: {e}".encode())

    # Comprobar si se debe ejecutar un comando
    if len(execute):
        # Ejecutar el comando
        output = run_command(execute)
        client_socket.send(output.encode())

    #  Entrar en un bucle si se solicitó un shell de comandos
    if command:
        while True:
            # Mostrar un prompt simple
            client_socket.send("<BHP:#> ".encode())
            # Recibir hasta que se presione la tecla Enter
            cmd_buffer = ""
            while "\n" not in cmd_buffer:
                cmd_buffer += client_socket.recv(1024).decode()

            # Ejecutar el comando recibido y enviar la respuesta
            response = run_command(cmd_buffer)
            client_socket.send(response.encode())


main()



```

# scripts 5
```
import sys
import socket
import threading

# Función para iniciar el bucle del servidor
def server_loop(local_host, local_port, remote_host, remote_port, receive_first):
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    # Intentar enlazar el servidor a la dirección local
    try:
        server.bind((local_host, local_port))
    except Exception as e:
        print(f"[!!] Error al escuchar en {local_host}:{local_port}")
        print("[!!] Verifique otros sockets escuchando o los permisos correctos.")
        sys.exit(0)

    print(f"[*] Escuchando en {local_host}:{local_port}")
    server.listen(5)

    while True:
        # Aceptar conexiones entrantes
        client_socket, addr = server.accept()
        # Información de la conexión entrante
        print(f"[==>] Conexión entrante recibida de {addr[0]}:{addr[1]}")
        # Iniciar un hilo para comunicarse con el host remoto
        proxy_thread = threading.Thread(target=proxy_handler, args=(client_socket, remote_host, remote_port, receive_first))
        proxy_thread.start()

# Función principal
def main():
    # Comprobar argumentos de la línea de comandos
    if len(sys.argv[1:]) != 5:
        print("Uso: ./proxy.py [localhost] [localport] [remotehost] [remoteport] [receive_first]")
        print("Ejemplo: ./proxy.py 127.0.0.1 9000 10.12.132.1 9000 True")
        sys.exit(0)

    # Configurar parámetros de escucha local
    local_host = sys.argv[1]
    local_port = int(sys.argv[2])

    # Configurar objetivo remoto
    remote_host = sys.argv[3]
    remote_port = int(sys.argv[4])

    # Esta opción indica si el proxy debe conectar y recibir datos antes de enviar al host remoto
    receive_first = sys.argv[5] == "True"

    # Iniciar el socket de escucha
    server_loop(local_host, local_port, remote_host, remote_port, receive_first)

def proxy_handler(client_socket, remote_host, remote_port, receive_first):
    # Conectar al host remoto
    remote_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    remote_socket.connect((remote_host, remote_port))

    #  Recibir datos del extremo remoto si es necesario
    if receive_first:
        #  Leer los datos del host remoto
        remote_buffer = receive_from(remote_socket)
        #  Mostrar los datos recibidos (función hexdump no proporcionada)
        hexdump(remote_buffer)

        #  Enviar los datos recibidos a nuestro manejador de respuesta
        remote_buffer = response_handler(remote_buffer)

        # Si hay datos para enviar al cliente local, enviarlos
        if len(remote_buffer):
            print(f"[<==] Enviando {len(remote_buffer)} bytes al localhost.")
            client_socket.send(remote_buffer)

    # Bucle para leer del host local, enviar al remoto, y viceversa
    while True:
        # Leer del host local
        local_buffer = receive_from(client_socket)
        if len(local_buffer):
            print(f"[==>] Recibidos {len(local_buffer)} bytes del localhost.")
            hexdump(local_buffer)  # Mostrar los datos recibidos

            # Enviar los datos a nuestro manejador de solicitudes
            local_buffer = request_handler(local_buffer)

            # Enviar los datos al host remoto
            remote_socket.send(local_buffer)
            print("[==>] Enviado al remoto.")

        # Recibir la respuesta del host remoto
        remote_buffer = receive_from(remote_socket)
        if len(remote_buffer):
            print(f"[<==] Recibidos {len(remote_buffer)} bytes del remoto.")
            hexdump(remote_buffer)  # Mostrar los datos recibidos

            # Enviar los datos a nuestro manejador de respuesta
            remote_buffer = response_handler(remote_buffer)

            # Enviar la respuesta al socket local
            client_socket.send(remote_buffer)
            print("[<==] Enviado al localhost.")

        #  Si no hay más datos en ninguno de los lados, cerrar las conexiones
        if not len(local_buffer) or not len(remote_buffer):
            client_socket.close()
            remote_socket.close()
            print("[*] No hay más datos. Cerrando conexiones.")
            break

#  Esta es una función para hacer un volcado hexadecimal de los datos
def hexdump(src, length=16):
    result = []
    # Ajustar el número de dígitos basado en si 'src' es unicode
    digits = 4 if isinstance(src, unicode) else 2

    for i in range(0, len(src), length):
        s = src[i:i+length]
        hexa = b' '.join(["%0*X" % (digits, ord(x)) for x in s])
        text = b''.join([x if 0x20 <= ord(x) < 0x7F else b'.' for x in s])
        result.append(b"%04X %-*s %s" % (i, length*(digits + 1), hexa, text))

    print(b'\n'.join(result))

#  Función para recibir datos de una conexión
def receive_from(connection):
    buffer = ""
    # Configurar un tiempo de espera de 2 segundos; puede necesitar ajustes
    connection.settimeout(2)
    
    try:
        # Continuar leyendo en el buffer hasta que no haya más datos
        # o se agote el tiempo de espera
        while True:
            data = connection.recv(4096)
            if not data:
                break
            buffer += data
    except:
        pass

    return buffer

#  Función para manejar las solicitudes destinadas al host remoto
def request_handler(buffer):
    # Aquí se pueden realizar modificaciones en el paquete
    return buffer

#  Función para manejar las respuestas destinadas al host local
def response_handler(buffer):
    # Aquí se pueden realizar modificaciones en el paquete
    return buffer


main()


```


