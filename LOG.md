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

He vuelto a la versión V7, en la que se envía la secuencia 0xF0 y 0x0F. Aquí funciona.. Voy a partir de ella para volver a integrarla en Icestudio y seguir con las pruebas... El firmaware que estoy usando lo dejo "congelado". El fichero de memoria es el siguiente:

```
@00000000 C3 00 01
@00000008 ED 4D
@00000010 ED 4D
@00000018 ED 4D
@00000020 ED 4D
@00000028 ED 4D
@00000030 ED 4D
@00000038 ED 4D
@00000100 31 FF 9F CD 35 02 CD 1B 02 C3 04 02
@00000200 3E 02 CF C9 3E 00 CF 76 18 FD 11 00 00 21 02 00 39 7B 96 7A 23 9E D0
@00000217 00 13 18 F2 3E 0F D3 40 21 FF FF E5 CD 0A 02 F1 3E F0 D3 40 21 FF FF
@0000022E E5 CD 0A 02 F1 18 E6 C9
```

Este mismo fichero lo voy a probar en la versión actual de icestudio... Lo renombro a rom.list y lo cargo con icestudio....  ok... NO funciona!!! ok... Vuelvo para atrás a ver dónde está el problema....

¡¡He encontrado un bug!! la **lógica de selección** de la ram y la rom es incorrecta. Yo estaba pensando que era lógica positiva, pero es **negativa**. He añadido dos puertas inversoras y ahora el rom.list anterior funciona!

Las buenas noticias son que ese programa usa la pila y llamadas a procedimiento. Ahora la RAM funciona... sin embargo con el programa que hace 2 outs no va. Parece que hay otro bugs....  Voy a seguir indagando

Pruebo con el programa original de sacar 0xAA por los puertos y tiene el mismo problema anerior de que tarda mucho activarse halt. Demasiados ciclos.. Así que vuelvo hacia atrás. Voy a probar con la versión V12 que es la última en C, y que usa Icestudio. Voy a probar diferentes programas de ejemplo sencillos

```
            .module crt0
            .area	_HEADER (ABS)

            ;; Reset vector
            .org 	0
init:
            ld	a,#0x55
            out	(0x40),a
            halt
```

Este funciona correctamente, usando el SDCC. El código máquina es:

```
@00000000 3E 55 D3 40 76
```

Ahora pruebo con direccioamiento directo, a ver qué pasa...

```
            .module crt0
            .area	_HEADER (ABS)

            ;; Reset vector
            .org 	0
init:
            ld	a, (0x0000)
            out	(0x40),a
            halt

            .area _DATA
```

El código máquina es:

```
@00000000 3A 00 00 D3 40 76
```

Y efectivamente sale 3A por los LEDs... Voy a probar el mismo código máquina en la última versión de github... Joder... sí que funciona.... Y los códigos máquinas generados son los mismos...

Pruebo con otro programa:

```
            .module crt0
            .area	_HEADER (ABS)

            ;; Reset vector
            .org 	0
init:
            ld	a, (0x0000)
            out	(0x40),a
            inc a
            out (0x40),a
            halt

            .area _DATA
```

El código máquina es:

```
@00000000 3A 00 00 D3 40 3C D3 40 76
```

Este programa debería sacar por los LEDs el número 3B:  00111011

ups... me saca FF.... en la versión V12 hay algo que tampoco va bien...

Voy a seguir avanzando. De momento la lectura de variables de memoria funciona (direccionamiento directo)

## Sábado, 24 de Agosto de 2019

He hecho dos releases, la v1.0.0 y la v1.1.0. Ambas tienen los mismo elementos: 8KB ROM, 8KB RAM y un puerto de salida conectado a los LEDs. En la V1.0.0 se mantiene la estructura del proyecto Z0mb1e, pero en la V1.1.0 se han hecho cambios para que sea más fácil de entender: paso a lógica positiva, reorganización de los bloques, etc... Pero esencialmente son similares

## Viernes, 6 de Septiembre de 2019

El proyecto ha avanzado mucho. Vamos por la release V1.3.0, que tiene una RAM/ROM de 16KB (Direcciones 0x0000 - 0x4000), una uart mapeada, un puerto de salida, uno de entrada que permite leer el pulsador SW2 y lo más importante: carga del firmware a través de un bootloader hardware

He detectado los siguientes **problemas**:

- [ ] El auto-reset a través del DTR no se hace bien algunas veces. Al no funcionar no entra en modo bootloader y no carga
- [ ] Al arrancar un terminal, el DTR se activa y entra en modo bootloader. Solución: Bien usar el RTS (hay que comprobar si se activa automáticamente) o bien implementar un timeout
- [ ] Si entra en el modo bootloader porque se activa el DTR por la razón que sea, hay que hacer reset manual para salir. Solución: Implementar un timeout
- [ ] El cargador python no tiene feedback de lo que está pasando. Solución: usar las otras líneas de control para codificar los estados de Reset ok (modo bootloader on) y carga finalizada

Como primer paso para detectar el problema del reset voy a ver si es debido al cargador (que no baje la señal el tiempo suficiente o cualquier otra cosa). Es problema del software o del hardware?

No consigo reproducir el bug del reset. Ocurre tan aleatoriamente que es difícil... Voy a hacer más programas de prueba del z80, a ver si mientras desarrollo consigo reproducirlo

### TinyBasic

Me he liado a programar... antes de abordar los bugs voy a probar otra cosa: a ejecutar un programa más complejo, para verificar que el Z80 está bien

Voy a intentar poner en marcha el Tiny Basic que tiene jotego en su github: https://github.com/jotego/jtframe/tree/master/asm/z80

Antes de modificar nada, vamos a analizarlo. Generamos el ejecutable con make. Aparecen dos ficheros: Basic.bin y Basic.lst. Analizando este último vemos que comienza en la dirección 0x0000 (claro) y termina en la 0x075C, es decir, que su **tamaño es MENOR a 2K**

La disposición original es:

* 0x0000 - 0x0800: ROM (2K)
* 0x8000: Variables
* 0x087FF: PILA (2K)

Yo tengo 16KB. Mi mapa de memoria será el siguiente:
* ROM: 0x0000 - 0x0800 (2K)
* Variables: 0x0800-0x0F00
* Pila: 0x3FFF

Lo he cambiado en el código. Empieza ejecutando la rutina INIT. He hecho que se envíe por los LEDs el valor 0xFF para comprobar que llega hasta ahí.... OK! Se encienden los leds! El basic está cargado!! Ahora tengo que ver cómo hacerlo funcionar....

Voy poco a poco. Al arrancar ya consigo que envíe el CRLF inicial :-)

uuuueeeee ya me envía cadenas! Puedo ver la primera cadena que envía el intérprete:

```
Z80 TINY BASIC 2.0g
```

Madre mía, qué épico es esto!!!!!!!

Llego hasta la etiqueta **RSTART**: aquí es donde realmente empieza el intérprete. Los mensajes que salen hasta aquí son:

```
Z80 TINY BASIC 2.0g
PORTED BY DOUG GABBARD, 2017
OK

```

Madre mía... ya me lee el teclado y el intérprete se está ejecutando!!! Puede escribir cosas y reacciona, aunque no tengo ni idea de qué escribir todavía!! :-)

```
Z80 TINY BASIC 2.0g
PORTED BY DOUG GABBARD, 2017
OK
>test
WHAT?

OK
>hello
WHAT?

OK
>help
WHAT?

OK
>HELP
WHAT?

OK
>:-)
WHAT?

OK
>

```

Los comandos escritos de manera aislada están funcionando, pero NO la parte de almacenamiento del propio programa. Tengo que revisar qué está pasando... pero... madre mía... es una pasada!!!!

```
Z80 TINY BASIC 2.0g
PORTED BY DOUG GABBARD, 2017
OK
>LIST

OK
>PRINT "HOLA"

OK
>LET A=100

OK
>PRINT A/100
     1

OK
>INPUT B
B:200

OK
>PRINT B
   200

OK
>

```

Estoy depurando pero no llego a ninguna conclusión. He visto el lugar donde aparentemente se hace una llamada a una subrutina de la que nunca retorna. Anteriormente he encontrado otro punto donde hace algo raro. Estos bugs extraños me hacen dudar de si en el micro he cometido algún error al intergrarlo. ¿Todas las instrucciones funcionan como deberían? Necesitaría algún programa de test. Puedo hacer la prueba de ejecutar el TinyBasic en el antiguo Z80, el que tiene los ficheros en verilog, sólo para ver qué ocurre....

He hecho una prueba rápida con el z80 versión verilog... con los mismos resultados... Tengo que pensar otra forma de depurarlo... Se me ocurren dos caminos por donde seguir...

1. Simular el fichero .bin. Hay que buscar un buen depurador/simulador de z80 y probar el código, para aprender bien qué es lo que está haciendo

2. Hacerme elementos de depuración, como la visualización hardware en los 7 segmentos (spi), o enviar por el puerto serie valores de 6 bits...

3. Buscar programa de test para verificar que el z80 va bien...

Empiezo por la opción 1. En este link hay varios enlaces para procesar:

https://retrocomputing.stackexchange.com/questions/441/looking-for-a-z80-simulator-emulator-for-linux

Empiezo por este:

http://www.mathematik.uni-ulm.de/users/ag/yaze-ag/
y luego seguiré por este:

https://www.autometer.de/unix4fun/z80pack/

#### Yaze-ag

Es bastante enrevesado... mejor pruebo otro de momento....

#### z80pack

He encontrado la versión en github:

https://github.com/udo-munk/z80pack/releases

Me la he bajado. se descomprime y me voy al directorio: z80pack-1.36/z80sim/srcsim  
He renombrado makefile.linux ---> makefile y he ejecutado make. Ya tengo el ejecutable

El problema de este simulador es que no funciona con el ensamblador de gnu. El que usan viene en el propio z80pack y también se llama z80asm. Lo he renombrado a Z80ASM

Del simulador he encontardo poca informació. Pero lo más importante es que con el comando ? sale la ayuda. Con eso podría ir tirando...

En este web he encontrado un poquito de información: http://wiki.joanillo.org/index.php/Home-Built_Z-80_Computer

Hay un tio que usa fuse-emulator (es para espectrum). Al fin y al cabo es un z80....

## Sábado, 7 de Septiembre de 2019

Voy a explorar la vía de los programas de prueba

http://mdfs.net/Software/Z80/Exerciser/

Este enlace nos lo pasó el usuario Martín Ribelotta en la lista de FPGAwars

https://groups.google.com/d/msg/fpga-wars-explorando-el-lado-libre/U5c7-6gQAqQ/GHfuVFTLAAAJ

Empiezo descargando el YAZE.zip

Para hacer pruebas con el simulador. Compilamos con Z80ASM (Ojo! NO es el de GNU. Es el de Z80pack)

```
Z80ASM  test-1-1-sim.s
z80sim -z
#######  #####    ###            #####    ###   #     #
     #  #     #  #   #          #     #    #    ##   ##
    #   #     # #     #         #          #    # # # #
   #     #####  #     #  #####   #####     #    #  #  #
  #     #     # #     #               #    #    #     #
 #      #     #  #   #          #     #    #    #     #
#######  #####    ###            #####    ###   #     #

Release 1.36, Copyright (C) 1987-2017 by Udo Munk

CPU speed is unlimited
>>> r test-1-1-sim.bin
Loader statistics for file test-1-1-sim.bin:
START : 0000
END   : 000b
LOADED: 000c

>>> x

PC   A  SZHPNC I  IFF BC   DE   HL   A'F' B'C' D'E' H'L' IX   IY   SP
0000 58 110001 00 00  d77f f880 dae1 80ec 5e1f d5e4 01b8 7b12 3f17 d307
>>> l
0000 - LD	A,01
0002 - CP	02
0004 - JP	Z,0000
0007 - LD	A,AA
0009 - OUT	(40),A
000b - HALT
000c - LD	D,H
000d - LD	D,D
000e - LD	(HL),A
000f - OUT	(4A),A
>>>
```
¡Ya tengo los test preliminares del YAZE (prelim.s) pasados! El fichero prelim.s es para ensamblador con el make y cargarlo con el bootloader. Una vez pasados todos los test se deja un led moviéndose (rotación a la derecha)

En el prelim-sim.s tengo el mismo código pero para hacer las simulaciones.

Aunque son test preliminares... madre mía! se prueban cantidad de cosas!!! :-)

## Viernes, 13 de Septiembre de 2019

Ya tengo todos los test migrados y probados. Algunos fallan sólo en el simulador, otros sólo en el z80 real y algunos en ambos. Estos son los resultados preliminares:

| Num | Nombre |  Sim  |  Descripción               | Ciclos | Z80 Real |
|-----|--------|-------|----------------------------|--------|----------|
| 01  | adc16  |  OK   | <adc,sbc> hl,<bc,de,hl,sp> | 38.912 |  OK      |
| 02  | add16  |  OK   | add hl,<bc,de,hl,sp>       | 19,456 |  OK      |
| 03  | add16x |  OK   | add ix,<bc,de,ix,sp>       | 19,456 |  OK      |
| 04  | add16y |  OK   | add iy,<bc,de,iy,sp>       | 19,456 |  OK      |
| 05  | alu8i  |  OK   | aluop a,nn                 | 28,672 |  OK      |
| 06  | alu8r  |  OK   |aluop a,<b,c,d,e,h,l,(hl),a>| 753,664|  OK      |
| 07  | alu8rx |**FAIL**|aluop a,<ixh,ixl,iyh,iyl>  | 376,832|  OK      |
| 08  | alu8x  |  OK   | aluop a,(<ix,iy>+1)        | 229,376|  OK      |   
| 09  | bitx   |  OK   | bit n,(<ix,iy>+1)          | 2048   |  OK      |
| 10  | bitz80 |  OK   | bit n,<b,c,d,e,h,l,(hl),a> | 49,152 |  OK      |
| 11  | cpd1   |**FAIL**| cpd<r>                    | 6144   | **FAIL** |
| 12  | cpi1   |  OK   |  cpi<r>                    | 6144   | **FAIL** |
| 13  | daa    |  OK   |  <daa,cpl,scf,ccf>         | 65,536 | **FAIL** |
| 14  | inca   |  OK   |  <inc,dec> a               | 3072   | OK       |
| 15  | incb   |  OK   |  <inc,dec> b               | 3072   | OK       |
| 16  | incbc  |  OK   |  <inc,dec> bc              | 1536   | OK       |
| 17  | incc   |  OK   |  <inc,dec> c               | 3072   | OK       |
| 18  | incd   |  OK   |  <inc,dec> d               | 3072   | OK       |
| 19  | incde  |  OK   |  <inc,dec> de              | 1536   | OK       |
| 20  | ince   |  OK   |  <inc,dec> e               | 3072   | OK       |   
| 21  | inch   |  OK   |  <inc,dec> h               | 3072   | OK       |
| 22  | inchl  |  OK   |  <inc,dec> hl              | 1536   | OK       |
| 23  | incix  |  OK   |  <inc,dec> ix              | 1536   | OK       |
| 24  | inciy  |  OK   |  <inc,dec> iy              | 1536   | OK       |
| 25  | incl   |  OK   |  <inc,dec> l               | 3072   | OK       |
| 26  | incm   |  OK   |  <inc,dec> (hl)            | 3072   | OK       |
| 27  | incsp  |  OK   |  <inc,dec> sp              | 1536   | OK       |
| 28  | incx   |  OK   |  <inc,dec> (<ix,iy>+1)     | 6144   | OK       |
| 29  | incxh  |**FAIL**| <inc,dec> ixh             | 3072   | **FAIL** |
| 30  | incxl  |**FAIL**| <inc,dec> ixl             | 3072   | OK       |
| 31  | incyh  |**FAIL**| <inc,dec> iyh             | 3072   | OK       |
| 32  | incyl  |**FAIL**| <inc,dec> iyl             | 3072   | OK       |
| 33  | ld161  |  OK   | ld <bc,de>,(nnnn)          | 32     | OK       |
| 34  | ld162  |  OK   | ld hl,(nnnn)               | 16     | OK       |
| 35  | ld163  |  OK   | ld sp,(nnnn)               | 16     | OK       |
| 36  | ld164  |  OK   | ld <ix,iy>,(nnnn)          | 32     | OK       |
| 37  | ld165  |  OK   | ld (nnnn),<bc,de>          | 64     | OK       |
| 38  | ld166  |  OK   | ld (nnnn),hl               | 16     | OK       |
| 39  | ld167  |  OK   | ld (nnnn),sp               | 16     | OK       |
| 40  | ld168  |  OK   | ld (nnnn),<ix,iy>          | 64     | OK       |
| 41  | ld16im |  OK   | ld <bc,de,hl,sp>,nnnn      | 64     | OK       |
| 42  | ld16ix |  OK   | ld <ix,iy>,nnnn            | 32     | OK       |
| 43  | ld8bd  |  OK   | ld a,<(bc),(de)>           | 44     | OK       |
| 44  | ld8im  |  OK   | ld <b,c,d,e,h,l,(hl),a>,nn | 64     | OK       |
| 45  | ld8imx |  OK   | ld (<ix,iy>+1),nn          | 32     | OK       |
| 46  | ld8ix1 |  OK   | ld <b,c,d,e>,(<ix,iy>+1)   | 512    | OK       |
| 47  | ld8ix2 |  OK   | ld <h,l>,(<ix,iy>+1)       | 256    | OK       |
| 48  | ld8ix3 |  OK   | ld a,(<ix,iy>+1)           | 128    | OK       |
| 49  | ld8ixy |**FAIL**| ld <ixh,ixl,iyh,iyl>,nn   | 32     | OK       |
| 50  | ld8rr  |  OK   | ld \<bcdehla\>,\<bcdehla\> | 3456   | OK       |
| 51  | ld8rrx |**FAIL**|ld \<bcdexya\>,\<bcdexya\> | 6912   | **FAIL** |
| 52  | lda    |  OK   | ld a,(nnnn) / ld (nnnn),a  | 44     | OK |
| 53  | ldd1   |  OK   | ldd<r> (1)                 | 44     | OK |
| 54  | ldd2   |  OK   | ldd<r> (2)                 | 44     | OK |
| 55  | ldi1   |  OK   | ldi<r> (1)                 | 44     | OK |
| 56  | ldi2   |  OK   | ldi<r> (2)                 | 44     | OK |
| 57  | neg    |  OK   | neg                        | 16,384 | OK |
| 58  | rld    |  OK   | <rrd,rld>                  | 7168   | OK |
| 59  |rot8080 |  OK   | <rlca,rrca,rla,rra>        | 6144   | OK |
| 60  | rotxy  |**FAIL**| shf/rot (<ix,iy>+1)       | 416    | OK |
| 61  | rotz80 |  OK   | shf/rot <b,c,d,e,h,l,(hl),a> | 6784 | OK |
| 62  | srz80  |  OK   | <set,res> n,<bcdehl(hl)a>  | 7936   | OK |
| 63  | srzx   |  OK   | <set,res> n,(<ix,iy>+1)    | 1792   | OK |
| 64  | st8ix1 |  OK   | ld (<ix,iy>+1),<b,c,d,e>   | 1024   | OK |
| 65  | st8ix2 |  OK   | ld (<ix,iy>+1),<h,l>       | 256    | OK |
| 66  | st8ix3 |  OK   | ld (<ix,iy>+1),a           | 64     | OK |
| 67  | stabd  |  OK   | ld (<ix,iy>+1),a           | 96     | OK |

* Simulación: 9/67
  * **Test 7**: Op-code trap at 036e: **dd 84**

; aluop a,<ixh,ixl,iyh,iyl> (376,832 cycles)
alu8rx:	db	0d7h		; flag mask
	tstr	<0ddh,084h>,0d6f7h,0c76eh,0accfh,02847h,022ddh,0c035h,0c5h,038h,0234bh
	tstr	<020h,039h>,0,0,0,0,0,0,0,-1,0		; (8,192 cycles)
	tstr	0,0ffh,0,0,0,-1,-1,0d7h,0,0		; (46 cycles)
	db	0a4h,002h,06dh,05ah			; expected crc
	tmsg	'aluop a,<ixh,ixl,iyh,iyl>'

  * **Test 11**: Error 0x80
; cpd<r> (1) (6144 cycles)
	cpd1:	db	0d7h		; flag mask
		tstr	<0edh,0a9h>,0c7b6h,072b4h,018f6h,msbt+17,08dbdh,1,0c0h,030h,094a3h
		tstr	<0,010h>,0,0,0,0,0,010,0,-1,0		; (1024 cycles)
		tstr	0,0,0,0,0,0,0,0d7h,0,0			; (6 cycles)
		db	0a8h,07eh,06ch,0fah			; expected crc
		tmsg	'cpd<r>'

  * **Test 29**: Op-code trap at 0366: dd 25

; <inc,dec> ixh (3072 cycles)
incxh:	db	0d7h		; flag mask
	tstr	<0ddh,024h>,0b838h,0316ch,0c6d4h,03e01h,08358h,015b4h,081h,0deh,04259h
	tstr	<0,1>,0,0ff00h,0,0,0,0,0,0,0		; (512 cycles)
	tstr	0,0,0,0,0,0,0,0d7h,0,0			; (6 cycles)
	db	06fh,046h,036h,062h			; expected crc
	tmsg	'<inc,dec> ixh'

  * **Test 30**: Op-code trap at 0366: dd 2d

; <inc,dec> ixl (3072 cycles)
incxl:	db	0d7h		; flag mask
	tstr	<0ddh,02ch>,04d14h,07460h,076d4h,006e7h,032a2h,0213ch,0d6h,0d7h,099a5h
	tstr	<0,1>,0,0ffh,0,0,0,0,0,0,0		; (512 cycles)
	tstr	0,0,0,0,0,0,0,0d7h,0,0			; (6 cycles)
	db	002h,07bh,0efh,02ch			; expected crc
	tmsg	'<inc,dec> ixl'

  * **Test 31**: Op-code trap at 0366: dd 25

; <inc,dec> iyh (3072 cycles)
incyh:	db	0d7h		; flag mask
	tstr	<0ddh,024h>,02836h,09f6fh,09116h,061b9h,082cbh,0e219h,092h,073h,0a98ch
	tstr	<0,1>,0ff00h,0,0,0,0,0,0,0,0		; (512 cycles)
	tstr	0,0,0,0,0,0,0,0d7h,0,0			; (6 cycles)
	db	02dh,096h,06ch,0f3h			; expected crc
	tmsg	'<inc,dec> iyh'


  * **Test 32**: Op-code trap at 0366: dd 2d

; <inc,dec> iyl (3072 cycles)
incyl:	db	0d7h		; flag mask
	tstr	<0ddh,02ch>,0d7c6h,062d5h,0a09eh,07039h,03e7eh,09f12h,090h,0d9h,0220fh
	tstr	<0,1>,0ffh,0,0,0,0,0,0,0,0		; (512 cycles)
	tstr	0,0,0,0,0,0,0,0d7h,0,0			; (6 cycles)
	db	0fbh,0cbh,0bah,095h			; expected crc
	tmsg	'<inc,dec> iyl'

  * **Test 49**: Op-code trap at 0370: dd 26
; ld <ixh,ixl,iyh,iyl>,nn (32 cycles)
ld8ixy:	db	0d7h		; flag mask
	tstr	<0ddh,026h>,03c53h,04640h,0e179h,07711h,0c107h,01afah,081h,0adh,05d9bh
	tstr	<020h,8>,0,0,0,0,0,0,0,0,0		; (4 cycles)
	tstr	0,0,0,0,0,0,0,0,-1,0			; (8 cycles)
	db	024h,0e8h,082h,08bh			; expected crc
	tmsg	'ld <ixh,ixl,iyh,iyl>,nn'

  * **Test 51**: Op-code trap at 036d: dd 40

; ld <b,c,d,e,ixy,a>,<b,c,d,e,ixy,a> (6912 cycles)
ld8rrx:	db	0d7h		; flag mask
	tstr	<0ddh,040h>,0bcc5h,msbt,msbt,msbt,02fc2h,098c0h,083h,01fh,03bcdh
	tstr	<020h,03fh>,0,0,0,0,0,0,0,0,0		; (128 cycles)
	tstr	0,0ffh,0,0,0,-1,-1,0d7h,-1,0		; (54 cycles)
	db	047h,08bh,0a3h,06bh			; expected crc
	tmsg	'ld <bcdexya>,<bcdexya>'

  * **Test 60**: Error de CRC. Código 80

; shift/rotate (<ix,iy>+1) (416 cycles)
rotxy:	db	0d7h		; flag mask
	tstr	<0ddh,0cbh,1,6>,0ddafh,msbt-1,msbt-1,0ff3ch,0dbf6h,094f4h,082h,080h,061d9h
	tstr	<020h,0,0,038h>,0,0,0,0,0,0,080h,0,0	; (32 cycles)
	tstr	0,0ffh,0,0,0,0,0,057h,0,0		; (13 cycles)
	db	071h,03ah,0cdh,081h			; expected crc
	tmsg	'shf/rot (<ix,iy>+1)'


* Real: 62/67 Test pasados. Falla en 5
  * Test 11: Código 0x80
  * Test 12: Código 0x80
; cpi<r> (1) (6144 cycles)
cpi1:	db	0d7h		; flag mask
	tstr	<0edh,0a1h>,04d48h,0af4ah,0906bh,msbt,04e71h,1,093h,06ah,0907ch
	tstr	<0,010h>,0,0,0,0,0,010,0,-1,0		; (1024 cycles)
	tstr	0,0,0,0,0,0,0,0d7h,0,0			; (6 cycles)
	db	006h,0deh,0b3h,056h			; expected crc
	tmsg	'cpi<r>'

  * Test 13: Código 0x80
; <daa,cpl,scf,ccf>
daa:	db	0d7h		; flag mask
	tstr	027h,02141h,009fah,01d60h,0a559h,08d5bh,09079h,004h,08eh,0299dh
	tstr	018h,0,0,0,0,0,0,0d7h,-1,0		; (65,536 cycles)
	tstr	0,0,0,0,0,0,0,0,0,0			; (1 cycle)
	db	09bh,04bh,0a6h,075h			; expected crc
	tmsg	'<daa,cpl,scf,ccf>'

   * Test 29: Código 0x80
   * Test 51: Código 0x80