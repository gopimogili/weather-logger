# weather-logger
logs weather data from sensors into storage devices

#include <DHT.h>

#define DHTPIN 2
#define DHTTYPE DHT22

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);

  dht.begin();

  Serial.println("WEATHER DATA LOGGER");
  Serial.println("------------------------------");
  Serial.println("Time(s),Temperature(C),Humidity(%)");
}

void loop() {
  delay(2000);

  float humidity = dht.readHumidity();
  float temperature = dht.readTemperature();

  if (isnan(humidity) || isnan(temperature)) {
    Serial.println("Sensor reading failed!");
    return;
  }

  unsigned long timeSeconds = millis() / 1000;

  Serial.print(timeSeconds);
  Serial.print(",");

  Serial.print(temperature);
  Serial.print(",");

  Serial.println(humidity);
}

