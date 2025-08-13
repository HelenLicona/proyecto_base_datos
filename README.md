# Proyecto Base de Datos
# App ClimaMóvil 😎

ClimaMóvil es una aplicación móvil multiplataforma que permite consultar el clima en tiempo real en cualquier ciudad del mundo, utilizando una interfaz moderna y amigable. 😍

## Objetivos 👌

1. Obtener datos meteorológicos en tiempo real desde una API externa.
2. Mostrar el clima actual, pronóstico y condiciones generales.
3. Optimizar la app para Android y iOS con una sola base de código.

## Tecnologías utilizadas 💻

- Flutter
- Dart
- OpenWeatherMap API
- Firebase (para autenticación)

> "No hay mal clima, solo ropa inapropiada." – Proverbio escandinavo

[Consulta la API de OpenWeatherMap](https://openweathermap.org/api)

![App de clima](https://cdn-icons-png.flaticon.com/512/1779/1779940.png)

```dart
// Ejemplo de función para obtener clima
Future<void> obtenerClima(String ciudad) async {
  final respuesta = await http.get(Uri.parse(
    'https://api.openweathermap.org/data/2.5/weather?q=$ciudad&appid=TU_API_KEY&units=metric'));

  if (respuesta.statusCode == 200) {
    var datos = jsonDecode(respuesta.body);
    print("Temperatura: ${datos['main']['temp']}°C");
  } else {
    print("Error al obtener el clima.");
  }
}
git add README.md
