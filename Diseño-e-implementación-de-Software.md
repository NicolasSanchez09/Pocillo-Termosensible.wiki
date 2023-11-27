# *_Diseño del código que permitió crear este proyecto_*

## _Diagramas de flujo sobre las tareas del proyecto_

Estos diagramas son bastante sencillos, ya que expresan el funcionamiento de cada componente y hacen más fácil la programación

#### Diagrama de flujo del Buzzer:

![image](https://github.com/NicolasSanchez09/Pocillo-Termosensible/assets/145825532/1e2a8bf9-ef02-4e37-acee-4e71c46a1047)

### Diagrama de flujo del monitor:

![image](https://github.com/NicolasSanchez09/Pocillo-Termosensible/assets/145825532/3b11ea1c-4651-4e20-a951-13bdfb2880d2)

### Diagrama de flujo de la sonada:

![image](https://github.com/NicolasSanchez09/Pocillo-Termosensible/assets/145825532/d8fb2085-076f-4c09-b163-1814c6ecbe39)

## _Código de prueba de los diferentes componentes:_

### Prueba del buzzer:

El buzzer no tuvo que ser probado con código, se conectó a una pila de 9v para probar su funcionamiento y luego a una de 1.5 para asegurar que sirviera con el voltaje enviado por la PCB.

### Prueba de la sonda:

`valor_adc = adc.read() #lee el valor del sensor y lo expresa en las unidades de ADC

temperatura = round((valor_adc()/40.95) #Convierte el valor ADC a grado Celsius

print(temperatura)
`

### Prueba del monitor:

Luego de descargar las respectivas librerías, se corrieron las siguientes líneas de código para verificar que todos los leds funcionaban correctamente.

oled.fill(0)

oled.fill(1)

## _Código total explicado_

#Librerias:

import machine

from machine import RTC, I2C, Pin, ADC

from ssd1306 import SSD1306_I2C

import time

def dibujar_carita_feliz():

    oled.fill(0)  # Limpia el display (fondo negro)

    # Dibuja el rostro (círculo)

    oled.fill_rect(55, 10, 70, 50, 1)

    # Dibuja los ojos (círculos)

    oled.fill_rect(75, 25, 10, 10, 0)  # Ojo izquierdo (fondo negro)

    oled.fill_rect(105, 25, 10, 10, 0)  # Ojo derecho (fondo negro)

    # Dibuja la boca (arco)

    oled.fill_rect(70, 45, 40, 10, 0)# Boca (fondo negro)

    oled.fill_rect(80, 45, 20, 5, 1) #Curva pa la sonrisa (Fondo Azul)

    oled.show()  # Actualiza el display

def dibujar_carita_triste():

    oled.fill(0)  # Limpia el display (fondo negro)

    # Dibuja el rostro (círculo)

    oled.fill_rect(55, 10, 70, 50, 1)

    # Dibuja los ojos (círculos)

    oled.fill_rect(75, 25, 10, 10, 0)  # Ojo izquierdo (fondo negro)

    oled.fill_rect(105, 25, 10, 10, 0)  # Ojo derecho (fondo negro)

    # Dibuja la boca (arco)

    oled.fill_rect(70, 45, 40, 10, 0)# Boca (fondo negro)

    oled.fill_rect(80, 50, 20, 5, 1) #Curva de la boca triste (Fondo Azul)

    oled.show()  # Actualiza el display

def dibujar_carita_normal():

    oled.fill(0)  # Limpia el display (fondo negro)

    # Dibuja el rostro (círculo)

    oled.fill_rect(55, 10, 70, 50, 1)

    # Dibuja los ojos (círculos)

    oled.fill_rect(75, 25, 10, 10, 0)  # Ojo izquierdo (fondo negro)

    oled.fill_rect(105, 25, 10, 10, 0)  # Ojo derecho (fondo negro)

    # Dibuja la boca (arco)

    oled.fill_rect(70, 45, 40, 10, 0)# Boca (fondo negro)

    oled.show()  # Actualiza el display

def encender_buzzer():

    buzzer.value(1)

def apagar_buzzer():

    buzzer.value(0)

def ciclo_buzzer_1():

    encender_buzzer()

    time.sleep(1)

    apagar_buzzer()

def temperatura_fria():

    while True:

        dibujar_carita_normal()

        temperatura = round((adc.read()/40.95))

        if int(temperatura) > 30:

            break

        oled.text("Temp:",0,20)

        oled.text("{} C".format(temperatura),0,40)

        oled.show()

        time.sleep(1)
        

def temperatura_media():

    while True:

        dibujar_carita_feliz()

        temperatura = round((adc.read()/40.95))

        if int(temperatura) > 60:

            break

        if int(temperatura) <= 30:

            break

        oled.text("Temp:",0,20)

        oled.text("{} C".format(temperatura),0,40)

        oled.show()

        time.sleep(1)

        
def temperatura_caliente():

    while True:

        dibujar_carita_triste()

        temperatura = round((adc.read()/40.95))

        if int(temperatura) <= 60:

            break

        oled.text("Temp:",0,20)

        oled.text("{} C".format(temperatura),0,40)

        oled.show()

        time.sleep(1)


#Ciclo principal

while True:

    temperatura_fria()

    ciclo_buzzer_1()

    temperatura_media()

    ciclo_buzzer_1()

    temperatura_caliente()

    ciclo_buzzer_1() #esta última parte del ciclo se enfoca en ejecutar todas las funciones al tiempo.
