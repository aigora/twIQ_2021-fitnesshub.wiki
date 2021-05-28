![](https://github.com/aigora/twIQ_2021-fitnesshub/blob/master/Images/Logo.png)


El objetivo inicial del proyecto era crear un programa que pudiese ser utilizado en cualquier gimnasio como base de datos. En este programa se podría realizar distintas acciones como en cualquier otro programa profesional para este fin, entre los que se encuentran dar de alta o baja a los clientes, consultar los datos almacenados, o modificar estos datos, sin tener que eliminarlos y rehacerlos, en caso de necesidad. El programa lo hemos realizado de la siguiente manera:
* Lo primero fueron las librerías, donde la única que se sale un poco de lo normal es la <locale.h>,la cual daremos uso y explicaremos mas adelante.
```
#include <stdio.h>
#include <string.h>
#include <locale.h>
```
 * Una simple estructura donde recogemos los datos de los socios, como el nombre, el DNI, o el tipo de cliente que es.
```
struct socio {
	char nom[100];
	char DNI[10];
	int tipo;	
};    
```
* En la función _main_, establecemos el idioma a español gracias al setlocole, para así poder poner la ñ, acentos... y donde inicializamos la función _searchfile_, que es el buscador de archivos, y _menu_ donde se realiza el menú de nuestro programa. 
```
int main ()
{
	setlocale(LC_ALL, "spanish"); 
	searchfile();
	Menu();
		
}
```
* La función del buscador de archivo encargada de buscar el archivo _"basededatos.txt"_ y en caso de no encontrarlo, crea él mismo uno a través de la función _createfile_. Si lo ha encontrado, lo cierra.
```
int searchfile(){
	FILE * archivo;
	archivo = fopen("basedatos.txt","r");
	if (archivo == NULL){
		// si no existe el archivo se crea uno.
		fclose (archivo);
		createfile();
	} else {
		fclose (archivo);
		return 0;
	}
} 
```
* La función createfile usada antes, es la encargada de crear el fichero.
```
int createfile(){
	FILE * archivo; 
	archivo = fopen("basedatos.txt","w");
	fclose(archivo);
}
```
* El buscador busca el cliente deseado a través de su DNI. Este primero abre el archivo _"basededatos.txt"_ y va leyendo el fichero, y al final compara gracias al _"strcmp"_, el DNI introducido por el usuario con los almacenados en la base de datos hasta localizarlo.
```
int buscador(char DNIrecibido[20]){
	struct socio socio;
	FILE * archivo;
	archivo = fopen("basedatos.txt","r");	
	if ( archivo == NULL){
		printf ("Error, fichero no encontrado");
		return 0;
	}
	while(fscanf(archivo, "%s %s %d", socio.nom, socio.DNI, &socio.tipo) != EOF){
	if (strcmp(DNIrecibido,socio.DNI) == 0){
		fclose(archivo);
		return 1;
	} 
}
	fclose (archivo);	
	return 0;
	
}
```
* En nuestro menú principal, lo primero que se ve al iniciar el programa, se muestran las distintas opciones que se pueden elegir: dar de alta o baja a un cliente, modificar datos, ver los datos almacenados, o salir, y en cada uno de los casos haciendo una llamada a la función correspondiente de dicha opción. En cambio si el usuario introduce un elemento diferente al menú, se le pedirá repetir la elección de la opción.
```
int Menu(){
	int opcion;
	printf("===== MENÚ PRINCIPAL ===== \n");
	printf("1.- Dar de alta\n");
	printf("2.- Dar de baja\n");
	printf("3.- Modificar datos\n");
	printf("4.- Ver datos\n");
	printf("0.- Salir\n");
	printf("Opción introducida:\n");
	scanf ("%d", &opcion);
	switch(opcion){
		case 1:
			opcion1();
			break;
		case 2:
			opcion2();
			break;
		case 3:
			opcion3();
			break;
		case 4:
			opcion4();
			break;
		case 0:
			opcion0();
			break;
		default:
			printf("Elección no existente, por favor elija de las opciones del menú");
			Menu();
			return 0;
	}
}
```
El menu se vería de la siguiente manera una vez dentro del programa

![](https://github.com/aigora/twIQ_2021-fitnesshub/blob/master/Images/MenuPrincipal.PNG)



*(No está el código completo, solo lo que creo que es lo mas relevante) La opción 1, lo primero que hace es confirmar con el usuario haya elegido la opción correcta, y si este es el caso, se pide el nombre y el DNI. A continuación, el DNI se comprueba con los almacenados en la base de datos para comprobar que este no este almacenado ya, y en ese caso, se notifica a el usuario.
En caso de no estar registrado, se pregunta el tipo de cliente que quiere ser, si normal o _VIP_ y se le da la bienvenida al gimnasio.
```		
		if (num == 1){	
		
			system("cls");	
			printf ("Para poder dar de alta, por favor introduzca su nombre:\n");
			scanf("%s", socio.nom);
			fflush(stdin);
			comprobarDNI = 0; 
			
			while (comprobarDNI == 0){
				printf ("Hola %s introduzca su DNI: ", socio.nom);
				scanf("%s", socio.DNI);
				fflush(stdin);
				printf ("%s ¿es este su DNI? (En caso afirmativo pulse 1, en caso negativo pulse 0)\n", socio.DNI);
				scanf("%d", &comprobarDNI);
				
				if (comprobarDNI == 1){
					if (buscador(socio.DNI) == 1){
						comprobarDNI=0;
						printf("Error: DNI ya registrado. Inténtelo de nuevo.\n\n"); //se repite siempre esto
					}
				}
				
				else if (comprobarDNI == 0){
				printf("\n\n");
					}
				}	
				
				printf ("¿Qué tipo de socio desea ser?\n");
				printf("Tarifa normal (Pulse 1)\n");
				printf("Tarifa VIP (Pulse 2)\n");
				scanf("%d", &socio.tipo);
				
					if(socio.tipo == 1){
						printf("Usted ha elegido la opción de tarifa normal\n");
						printf("Bienvenido %s %s al Gimnasio UPM. ¡Ahora a ponerse en forma!\n\n", socio.nom, socio.DNI);
			   		}else if (socio.tipo == 2){
						printf("Usted ha elegido la opción de tarifa VIP\n");
						printf("Bienvenido %s %s al Gimnasio UPM. ¡Ahora a ponerse en forma!\n\n", socio.nom, socio.DNI);
					}
					
	
```
Todo este código,el cual puede parecer muy complejo a simple vista,es mas sencillo de lo que parece, y así se ve dentro del programa:

![](https://github.com/aigora/twIQ_2021-fitnesshub/blob/master/Images/Opcion1.PNG)




* (No está el código completo, solo lo que creo que es lo mas relevante). En la opción 2,lo primero que se hace, como en todas las demás opciones, es confirmar que el usuario haya puesto la opción correcta. Dentro de esta función, se pide el DNI utilizado por el usuario para inscribirse, y este es comparado con los almacenados en la base de datos, y para borrar dicho usuario lo que hace es pasar dicha información a un fichero auxiliar y así no aparecer en la base de datos.
```
if (n2==1){
		printf("Por favor introduzca el DNI con el que se inscribió:\n");
		scanf("%s", DNIrecibido);
		fflush(stdin);
		buscador(DNIrecibido);
	
		FILE * archivo;
		FILE * archivoAuxiliar;
		
		archivo = fopen("basedatos.txt","r");
		archivoAuxiliar = fopen("auxiliar.txt", "w");
		if ( archivo == NULL){
			printf ("Error, fichero no encontrado");
			return 0;
		}
	
		while(fscanf(archivo, "%s %s %d", socio.nom, socio.DNI, &socio.tipo) != EOF){
			 if (strcmp(socio.DNI, DNIrecibido) != 0){
				fprintf (archivoAuxiliar, "%s %s %d\n", socio.nom, socio.DNI, socio.tipo);		
			}
		}
	
		fclose (archivo);
		fclose (archivoAuxiliar);
		remove("basedatos.txt");
		rename("auxiliar.txt", "basedatos.txt");
```
La segunda opción,la cual es utilizada para dar de baja a los clientes, vista desde el programa:
![](https://github.com/aigora/twIQ_2021-fitnesshub/blob/master/Images/Opcion2.PNG)


* (No está el código completo, solo lo que creo que es lo mas relevante)En la opción 3,se pide al usuario el DNI con el que se inscribió, como en la opción 2.Una vez encontrado en la base de datos, se pide al usuario los nuevos datos, como el nombre, DNI, o el tipo de cliente, y estos datos sustituirán a los antiguos asociados al DNI introducido, todo esto gracias al uso de un fichero auxiliar.
```
printf("Por favor introduzca el DNI con el que se inscribió:\n");
			scanf("%s", DNIrecibido);
			fflush(stdin);
	
			buscador(DNIrecibido);
	
	char nuevoNombre[20];
	char nuevoDNI[10];
	int nuevoTipo;
	
		printf("Por favor introduzca sus nuevos datos:\n");
		printf("Su nombre:\n");
		scanf("%s", nuevoNombre);
		fflush(stdin);
	
		printf("Su DNI:\n");
		scanf("%s", nuevoDNI);
		fflush(stdin);
	
		printf("El tipo de socio:\n");
		scanf("%d", &nuevoTipo);
		
		FILE * archivo;
		FILE * archivoAuxiliar;
	
		archivo = fopen("basedatos.txt","r");
		archivoAuxiliar = fopen("auxiliar.txt", "w");

		if ( archivo == NULL){
			printf ("Error, fichero no encontrado");
			return 0;
		}
	
		while(fscanf(archivo, "%s %s %d", socio.nom, socio.DNI, &socio.tipo) != EOF){
			if (strcmp(socio.DNI, DNIrecibido) != 0){
				fprintf (archivoAuxiliar, "%s %s %d\n", socio.nom, socio.DNI, socio.tipo);	
			}
			else{
				fprintf (archivoAuxiliar, "%s %s %d\n", nuevoNombre, nuevoDNI, nuevoTipo);
			}
		}
		
		fclose (archivo);
		fclose (archivoAuxiliar);
		remove("basedatos.txt");
		rename("auxiliar.txt", "basedatos.txt");
```
La opción 'Modificar Datos':

![](https://github.com/aigora/twIQ_2021-fitnesshub/blob/master/Images/Opcion3.PNG)

* La cuarta y ultima opción, donde se pide al usuario el DNI, y con él, tras buscarlo en la base de datos, imprimir los datos asociados a dicho DNI. Acto seguido se pregunta al usuario si quiere modificar los datos, donde en caso afirmativo se iniciaría la opción 3, y en caso negativo, se le preguntaría, como en el resto de opciones, si quiere continuar usando el programa con un llamamiento a la función _Menu_, o salir.
```
if (n4==1){
			printf("Por favor introduzca el DNI con el que se inscribió:\n");
			scanf("%s", DNIrecibido);
			fflush(stdin);
	
			buscador(DNIrecibido);
			
			FILE * archivo;
			archivo = fopen("basedatos.txt","r");

			if ( archivo == NULL){
			printf ("Error, fichero no encontrado");
			return 0;
		}
			while(fscanf(archivo, "%s %s %d", socio.nom, socio.DNI, &socio.tipo) != EOF){
		
			if (strcmp(socio.DNI, DNIrecibido) == 0){
			printf("========================\nLos datos del socio con DNI %s son:\n========================\n", &socio.DNI);
			printf("Nombre: %s\n", socio.nom); 
			printf("DNI: %s\n", socio.DNI);
			printf("Tipo: %d \n", socio.tipo);
			
			if(socio.tipo==1){
				printf("Socio Normal");
			}else if(socio.tipo==2){
				printf("Socio VIP");
			} 
			
			printf("¿Desea modificar algo?(1-Sí, 0-No)");
			scanf("%d", &n5);
			if (n5==1){
				opcion3();
			}else if (n5==0){
				break;
			}

```

La cuarta y ultima opción,la cual,aparte de dejarte ver los datos,te permite modificarlos si es lo que se quiere:
![](https://github.com/aigora/twIQ_2021-fitnesshub/blob/master/Images/Opcion4.PNG)

* La pregunta de confirmación que se realiza siempre que se elige una opción, para que en caso de haberse confundido, poder dar marcha atrás.

```
system("cls");
		printf("Bienvenido, usted ha seleccionado 'Dar de Alta'\n");
		printf("¿Desea continuar? (En caso afirmativo pulse 1, en caso negativo pulse 0)\n");
		scanf ("%d", &num);
```

Dentro del programa,se vería asi:

![](https://github.com/aigora/twIQ_2021-fitnesshub/blob/master/Images/PantallaConfirmac%C3%B3n.PNG)

 * Finalmente si el usuario escoge la opción 0 de la función _Menu_ el programa finalizará.
