Welcome to the ListUsbCamsWin wiki!

Por motivos ajenos, me vi obligado a utilizar Windows para ejecutar una aplicación Python con varias cámaras.
El problema de esto es que la librería "OpenCV" no dispone de ninguna instrucción para listar los dispositivos de vídeo conectados.

Sin embargo, es una tarea sencilla si se realiza en Linux, ya que mediante la API "Video4Linux" y la instrucción "ls -l /dev/v4l/by-path", se obtiene el listado completo de cámaras conectadas y la dirección de sus puertos físicos.

Esto no sucede en Windows. La API con la que trabaja OpenCV en este sistema operativo es "DirectShow" y no dispone de una manera directa para obtener el listado de cámaras vinculadas a un determinado puerto físico. Para obtener el listado de cámaras debemos utilizar la aplicación "FFMPEG".

Dicho esto, procedemos con lo interesante.


PASO 1: DESCARGAR LA APLICACIÓN "FFMPEG"

1.- Ir al sitio https://ffmpeg.org/download.html
2.- Click en “Windows” → “Windows builds from gyan.dev” → “git” → “ffmpeg-git-full.7z”.

PASO 2: INSTALAR "FFMPEG"

1.- Extraer el archivo, renombrar la carpeta con “ffmpeg” y moverla a “C:\”.
2.- Abrir el panel de “variables de sistema”.
3.- Click en “Variables de entorno” → “path” → “editar”.
4.- Haz una nueva variable con la ruta “C:\FFmpeg\bin” y aceptar.

PASO 3: COMPROBAR QUE LA APLICACIÓN ESTÁ CORRECTAMENTE INSTALADA

1.- Escribir en Powershell “ffmpeg -version”.
2.- Escribir en Powershell "ffmpeg -list_devices true -f dshow -i dummy"
Con esta instrucción obtenemos el listado de dispositivos de video conectados. Sin embargo, no están vinculados a una dirección de un puerto físico, solamente a una instanciaID, la cual no permanece fija al reiniciar el PC, al añadir un nuevo dispositivo o al retirarlo.

PASO 4: VINCULAR UNA INSTANCIAID A UNA DIRECCIÓN DE PUERTO

1.- Para esta tarea hacemos uso de la siguiente instrucción propia de Powershell:
“Get-PnpDeviceProperty -InstanceId 'USB\VID...000' | Where-Object { $_.KeyName -match '^DEVPKEY_Device_LocationInfo' } | Select-Object -Property Data”
donde ‘USB\VID...000’ es la instanciaID del dispositivo.




Welcome to the ListUsbCamsWin wiki!

For laboral reason, I was forced to use Windows to run a Python application with multiple cameras.
The problem with this is that "OpenCV" library does not have any instructions to list the connected video devices.

It is a simple task if it is carried out in Linux, as with API "Video4Linux" and the instruction "ls -l/dev/v4l/by-path", you get the complete list of connected cameras and the address of its physical ports.

This does not happen in Windows. The API that OpenCV works with in this operating system is "DirectShow" and it does not have a direct way to obtain the list of cameras linked to a specific physical port. To obtain the list of cameras you must use the "FFMPEG" application.

With that said, we proceed with the interesting...


STEP 1: DOWNLOAD THE "FFMPEG" APP

1.- Go to the site "https://ffmpeg.org/download.html"
2.- Click on “Windows” → “Windows builds from gyan.dev” → “git” → “ffmpeg-git-full.7z”.

STEP 2: INSTALL "FFMPEG"

1.- Extract the file, rename the folder with “ffmpeg” and move it to “C:\”.
2.- Open the "system variables" panel.
3.- Click on "Environment variables" → "path" → "edit".
4.- Make a new variable with the path "C:\ffmpeg\bin" and accept.

STEP 3: VERIFY THAT THE APPLICATION IS CORRECTLY INSTALLED

1.- Write in Powershell "ffmpeg -version".
2.- Write in Powershell "ffmpeg -list_devices true -f dshow -i dummy"
With this instruction you obtain the list of connected video devices. However, they are not linked to a physical port address, only to an instanceID, which does not remain fixed when restarting the PC, adding a new device, or removing it.

STEP 4: LINK AN INSTANCE ID TO A PORT ADDRESS

1.- For this task we use the following Powershell instruction:
“Get-PnpDeviceProperty -InstanceId 'USB\VID...000' | Where-Object { $_.KeyName -match '^DEVPKEY_Device_LocationInfo' } | Select-Object -Property Data"
You must replace 'USB\VID...000' for the instanceID of the device. 