Esto son notas en sucio, sobre el desarrollo del proyecto

## Miércoles, 21-Agosto-2019

Hay un problema de lectura de memoria. Lo he conseguido acotar al siguiente prograama mínimo:

```
    org 0x0000

    ld	a, (0x0000)
    out (0x40), a
    halt
```

Carga en el registro A lo que hay en la dirección 0 (que es el opcode de la propia instrucción: 3A), y lo saca por los LEDs. En los LEDs se debería ver 0x3A en binaario: 0011_1010, pero están apagados

El código máquina generado es:

```
@00000000 3A 00 00 D3 40 76
```

Que es correcto...

Para buscar el error vamos a partir del ejemplo "hola mundo" que sí funciona: enviar un valor a los LEDs:

```
org 0x0000

ld a, 0xAA
out (0x40), a
halt
```
Al cargarlo aparece el valor binario 1010_1010 en los LEDs. OK!

Vamos a usar el analizador lógico para visualizar algunas señales del procesador, y entender bien el core y lo que está ocurriendo. El core original el proyecto Z0mbie sí funciona correctamente, por lo que debe haber alguna errata al pasarlo a Icestudio

Estoy tomando medidas... pero hay algo extraño al arrancar. Parece que la inicialización no se hace bien...

He vuelto a la versión V7, en la que se envía la secuencia 0xF0 y 0x0F. Aquí funciona.. Voy a partir de ella para volver a integrarla en Icestudio y seguir con las pruebas...
