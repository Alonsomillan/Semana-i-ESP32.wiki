# SEMANA i ESP32 FireBse

## Como proyecto de semana i realizamos un proyecto en el que implementamos diversas herramientas de IoT tales como: una base de datos de FireBase, la cual podemos modificar mediante una aplicación creada en MIT App Inventor en la que podemos visualizar los datos adquiridos por los sensores y procesados mediante la ESP32 que se envían a la nube, gracias a su capacidad de conectarse a la red, mediante la aplicación, también, podemos modificar los valores de PWM y Digito, los cuales dependiendo de su valor cambian el duty cycle en el que se prende un led y el número en hexadecimal que se presenta en el display de 7 segmentos.


### Definimos las constantes necesarias e incluimos las librerías necesarias
```python
/***FIREBASE DATABASE***/
#include <esp_wpa2.h>
#include <Arduino.h>
#if defined(ESP32)
  #include <WiFi.h>
#elif defined(ESP8266)
  #include <ESP8266WiFi.h>
#endif
#include <Firebase_ESP_Client.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Insert your network credentials
const char* ssid = "Tec"; 
#define EAP_IDENTITY "a01328817@tec.mx"
#define EAP_PASSWORD "...................."

// Insert Firebase project API Key
#define API_KEY "AIzaSyBTPd0GnHX4n4pI-S50kxixFoMl8ILaVy4"

// Insert RTDB URLefine the RTDB URL */
#define DATABASE_URL "https://anthony-pruebas-default-rtdb.firebaseio.com/" 

/***DHT11***/
#include "DHT.h"
#define DHTPIN 33     // Digital pin connected to the DHT sensor
#define DHTTYPE DHT11   // DHT 11
```

Definimos las variables de la base de datos y sensores
```python
//Define Firebase Data object
FirebaseData fbdo;

FirebaseAuth auth;
FirebaseConfig config;

float h = 0;
float t = 0;
float f = 0;
```



