# **WebServer**

Integrantes:

* Garcia Rodríguez Javier Rodrigo
* Náchez Sánchez Haziel Enrique
* Montes Arellano Hiram David
* Zanella Camacho Ana Paula

##  Descripción General
Este proyecto configura un ESP32 como un servidor web autónomo que permite monitorear temperatura y humedad en tiempo real usando un sensor DHT11. Al conectarse a la red del ESP32 y acceder a su IP en un navegador, el usuario puede visualizar datos de temperatura y humedad, que se actualizan automáticamente cada dos segundos.

## Requisitos
Este proyecto utiliza las siguientes bibliotecas:

* WiFi.h, WiFiClient.h: Para la conectividad Wi-Fi del ESP32.
* WebServer.h: Para configurar un servidor web que maneja solicitudes HTTP.
* ESPmDNS.h: Para permitir el acceso a través de un nombre de dominio local (esp32.local).
* DHT.h: Para leer los datos del sensor de temperatura y humedad DHT11.

## Configuración de Wi-Fi
Define las credenciales del punto de acceso de la red Wi-Fi, para que los usuarios se puedan conectar al ESP32.

```
const char *ssid = "Esp32-Tilico";
const char *password = "Tilico123456";
```

## Inicialización del Servidor Web
Se crea un servidor web que escucha en el puerto 80, y se inicializa el sensor DHT en el pin D4.

```
WebServer server(80);      // Crear un servidor en el puerto 80
DHT dht(D4, DHT11);        // Configurar el sensor DHT11 en el pin D4
```

<img src="https://github.com/user-attachments/assets/101041e3-fcb0-4798-b351-e8a541a82edf" width=60% height=60%>

## Definición de Funciones
### Función handleRoot
Muestra la página HTML principal en la ruta "/". La página HTML contiene un script JavaScript que, mediante AJAX, solicita datos de temperatura y humedad cada dos segundos y los muestra en la interfaz.

```
void handleRoot() {
  server.send(200, "text/html", "<html> ... </html>");
}
```

### Función handleData
Envía los datos de temperatura y humedad en formato JSON cuando el cliente realiza una solicitud a la ruta "/data". Los datos se obtienen de las funciones readDHTTemperature() y readDHTHumidity().

```
void handleData() {
  String json = "{";
  json += "\"temperature\": " + String(readDHTTemperature(), 2) + ",";
  json += "\"humidity\": " + String(readDHTHumidity(), 2);
  json += "}";
  server.send(200, "application/json", json);
}
```

## Loop Principal
El bucle principal atiende las solicitudes entrantes. La función server.handleClient() verifica si hay peticiones del cliente, como cargar la página principal o solicitar datos.

```
void loop(void) {
  server.handleClient();
  delay(2);  // Retardo de 2 ms
}
```

## Funciones Auxiliares
Las funciones readDHTTemperature y readDHTHumidity leen datos del sensor DHT11 y manejan posibles errores de lectura. Si hay un error (como cuando el sensor está desconectado), se registra en el monitor serie.

```
float readDHTTemperature() {
  float t = dht.readTemperature();
  if (isnan(t)) {          // Si falla la lectura
    Serial.println("Failed to read from DHT sensor!");
    return -1;              // Devolver -1 en caso de error
  } else {
    return t;               // Devolver temperatura
  }
}

float readDHTHumidity() {
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("Failed to read from DHT sensor!");
    return -1;
  } else {
    return h;               // Devolver humedad
  }
}
```

## HTML y JavaScript Integrado
La función handleRoot devuelve una página HTML con un diseño simple que muestra los datos de temperatura y humedad. Incluye un script JavaScript que llama cada dos segundos a la ruta "/data" para actualizar los datos sin recargar la página completa.

* HTML: Estructura la página con elementos para mostrar la temperatura y humedad.
* JavaScript (AJAX): Cada dos segundos, envía una solicitud a "/data" para actualizar los valores en pantalla.

Este código HTML permite que los usuarios vean en tiempo real los datos de temperatura y humedad obtenidos por el ESP32, actualizándose sin recargar la página.

## Funcionamiento

<img src="https://github.com/user-attachments/assets/3ce1df0c-b6ba-496c-9729-6925d8e29ea6" width=40% height=40%>
<img src="https://github.com/user-attachments/assets/89ae7025-0e64-42c4-a8e8-70a7f5ada497" width=40% height=40%>

Se observan las distintas mediciones del DHT11, para acceder a la pagina web, basta con conectarse a la red del ESP32 e ingresar la IP que se imprime en consola.