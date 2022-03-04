

https://user-images.githubusercontent.com/100887194/156815123-fc2895bf-e2ad-4f96-ad69-0d9d036d01af.mp4


Welcome to the reto_act_en_clase wiki!


Introducción: 

La actividad consiste en crear una figura, que pueda moverse a través de la pantalla con las teclas, 'w'(arriba), 's'(abajo), 'a'(derecha) y 'd'(izquierda). Las condiciones principales son: 
---Cuando el objeto llegue al límite de la pantalla derecho, el fondo cambia a color rosa.
---Cuando el objeto llegue al límite de la pantalla izquierdo, el fondo cambia a color morado.
---Cuando el objeto llegue al límite de la pantalla inferior, el fondo cambia a color café.
---Cuando el objeto llegue al límite de la pantalla superior, el fondo cambia a color amarillo.

Desarrollo:

En este caso se decidió realizar la figura de pacman, para esto decidió realizar una clase pacman, que principalmente tiene como atributos, color (c), posición(xpos, ypos), velocidad(xspeed), y un color de background(R, G, B).

```C

https://user-images.githubusercontent.com/100887194/156814586-86d4d42d-6ae2-4ecc-831e-03b6cf72c85b.mp4


  color c;
  float xpos;
  float ypos;
  float xspeed;
  int R;
  int G;
  int B;
``` 

Como atributos están las funciones, display, drive y el constructor.

Constructor: Este nos permitirá crear a nuestro objeto, a través de los parámetros que deseemos usar, mediante variables temporales.
```C
  Pacman(color tempC, float tempXpos, float tempYpos, float tempXspeed, int r, int g, int b) { 
    c = tempC;
    xpos = tempXpos;
    ypos = tempYpos;
    xspeed = tempXspeed;
    R = r;
    G = g;
    B = b;
    }
```

Display: Esta función nos permitirá desplegar nuestra figura en pantalla.  
```C 
 void display() {
    stroke(0);
    fill(c);
    arc(xpos,ypos,60,60,QUARTER_PI,QUARTER_PI+HALF_PI+PI); //figura
  }
```
cabe mencionar que la figura (pacman), esta dada por la siguiente instrucción;
```C 
    arc(xpos,ypos,60,60,QUARTER_PI,QUARTER_PI+HALF_PI+PI); //figura
```

Drive: Nos permite mover el objeto por la pantalla y hacer el cambio de colores cuando este toque los bordes. 
Para que se cumpla esto, se necesitan declarar condiciones que le permitan saber que tecla se debe oprimir, para que se mueva al lado que deseemos.
```C
if ((keyPressed==true)&&(key=='s')){
    ypos = ypos+xspeed*2;}
    if ((keyPressed==true)&&(key=='w')){
    ypos = ypos-xspeed*2;}

    if ((keyPressed==true)&&(key=='d')){
    xpos = xpos+xspeed*2;}
    if ((keyPressed==true)&&(key=='a')){
    xpos = xpos-xspeed*2;}
```
Para el cambio de colores cuando se tocan los bordes, también se declaran condiciones con el borde y el color que se desea cambiar. 

```C
if (ypos > 647) { // abajo cafe
     ypos = 650;
     R = 141;
     G = 73;
     B = 37;
     //background( R, G, B);
    }
    if (ypos < 30) { //Arriba amarillo
      ypos = 26;
      R = 219;
      G = 221;
      B = 0;
     //background( R, G, B);
}
    if (xpos > 647) { //Derecha Rosa

      xpos = 650;
      R = 255;
      G = 192;
      B = 203;
      //background( R, G, B);      
    }
    if (xpos < 30) { //Izquierda Morado 
      xpos = 26;
      R = 127;
      G = 0;
      B = 255;
     //background( R, G, B);      
    }
```
Por ultimo, se declara al final que el background, siga siendo el mismo que el del ultimo borde que se quedo.
```C
 background(R, G, B);
```

Creamos una figura nueva, en la función setup:
```C
void setup() {
  size(680,680);
  pacman1 

https://user-images.githubusercontent.com/100887194/156815332-e03e0cb3-9b82-416d-8629-1097293578b4.mp4

= new Pacman(color(255, 255, 0),300,300,2,190,190,190);  
}
```

En nuestra funcion que se ejecutara constantemente, mandamos a llamar a los métodos de la figura que creamos anteriormente. 

```C
void draw() {
 
  pacman1.drive();
  pacman1.display();
}
```


Conclusiones: 

La actividad se pudo llevar a cabo de manera exitosa, cumpliendo con cada uno de los requerimientos y condiciones necesarias. 
Los resultados obtenidos fueron gracias a los conocimientos adquiridos en clases anteriores. 









