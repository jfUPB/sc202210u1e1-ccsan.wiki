Welcome to the sc202210u1e1-ccsan wiki!

# Este es el codigo final en alto nivel

![image](https://user-images.githubusercontent.com/56357701/153799316-508dc9d2-2961-45f8-b271-4d66e7a0a8be.png)

### Sustención
```
	p01 = 16384;
```
Esta linea de codigo guarda en una variable la posicion en memoria de donde se empieza a dibujar la pantalla
en el lenguaje ensamblador seria

**@16384**

```
	while (true)
    
```
Esta linea permite que sea un ciclo que siempre se reproduce
```
p = p01;
			if (RAM[24576] == 70)
            {
				while (p <=24575)
                {
					RAM[p] = 1;
					p++;
                }
            }
```
Esta parte del codigo comprueba si se esta presionando la F que en la posicion 24576 de la RAM corresponde al numero 70
y si es asi que mientras sea menor a 24575, que es el ultimo pixel de la pantalla, se escriba un "-1" que es el color negro

### en lenguaje ensamblador:
```
(KEYCHECK)
@24576  //se carga el valor que haya en la posicion de la ram que recibe el input del teclado
D=M    //esta se carga en el input D
@70    
D=D-A
@FILL
D;JEQ
```
1. Se carga el valor que haya en la posicion de la ram que recive el input del teclado
2. esta se carga en el input D
3. Se carga el valor 70 en el input A
4. luego se resta el valor de la tecla presionada a el 70 
5. si esta es igual a 0 salta a la parte del codigo donde rellena la pantalla de negro
