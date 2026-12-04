```cpp# project-
#include <OneWire.h>
#include <DallasTemperature.h>
 
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
 
// Data wire is connected to GPIO 8
//#define ONE_WIRE_BUS 8
const int SENSOR_PIN = 13;
 
OneWire oneWire(SENSOR_PIN);         // setup a oneWire instance
DallasTemperature tempSensor(&oneWire); // pass oneWire to DallasTemperature library
 
LiquidCrystal_I2C lcd_i2c(0x27, 20, 4);
 
const int turbiditypin = A0; ///ESP32 C3 - 4 pin
int turbidityvalue;
 
const int TDS_PIN=A1;  ///ESP32 C3 - 5 pin
const float VREF=5;
 
const int ph = A2; ///ESP32 C3 - 4 pin
 
 
void setup()
{
  Wire.begin();
  lcd_i2c.init(); // Initialize the LCD I2C display
  lcd_i2c.backlight();
 
  tempSensor.begin();
  //analogReadResolution(12);  //Enable for ESP32 C3
 
  lcd_i2c.clear();              // clear display
  lcd_i2c.setCursor(0, 0);      // move cursor to   (0, 0)
  lcd_i2c.print("   Water Pollution  ");       // print message at (0, 0)
  lcd_i2c.setCursor(0, 1);      // move cursor to   (2, 1)
  lcd_i2c.print("    Monitoring      "); // print message at (2, 1)
  //delay(2000);                  // display the above for two seconds
  //lcd_i2c.clear();                  // clear display
  lcd_i2c.setCursor(0, 2);          // move cursor to   (3, 0)
  lcd_i2c.print("      System       ");        // print message at (3, 0)
  lcd_i2c.setCursor(0, 3);          // move cursor to   (0, 1)
  lcd_i2c.print(" Diploma - Project "); // print message at (0, 1)
  delay(2000);                      // display the above for two seconds
 
  lcd_i2c.clear();              // clear display
  lcd_i2c.setCursor(0, 0);      // move cursor to   (0, 0)
  lcd_i2c.print("Done: Asiha Al-Amri");       // print message at (0, 0)
  lcd_i2c.setCursor(0, 1);      // move cursor to   (2, 1)
  lcd_i2c.print(" Ayat Al-Masiroor  "); // print message at (2, 1)
  //delay(2000);                  // display the above for two seconds
  //lcd_i2c.clear();                  // clear display
  lcd_i2c.setCursor(0, 2);          // move cursor to   (3, 0)
  lcd_i2c.print("Mariyam Al-Hashimi ");        // print message at (3, 0)
  lcd_i2c.setCursor(0, 3);          // move cursor to   (0, 1)
  lcd_i2c.print("  Fida Al-Maskry   "); // print message at (0, 1)
  delay(2000);
  lcd_i2c.clear();
}
 
void loop()
{
  int raw=analogRead(TDS_PIN);
  float voltage= raw*(5.0/1023.0);
  float TDS=voltage*500.0;
 
  lcd_i2c.setCursor(0, 0);
  lcd_i2c.print("Estd TDS: ");
  lcd_i2c.print(TDS,0);
  lcd_i2c.print("ppm");
 
  float turbidityvalue = analogRead(turbiditypin);
  //lcd_i2c.setCursor(0, 0);
  //lcd_i2c.print("R-Turb Val: ");
  //lcd_i2c.print(turbidityvalue);
  float turbidityvoltage = turbidityvalue*(5.0/1023.0);
  float ntu = 0.0;
  ntu= -1120.4 * sq(turbidityvoltage) + 5742.3 * turbidityvoltage - 4353.8;
 
  lcd_i2c.setCursor(0, 1);
  if (ntu < 50)  
  lcd_i2c.print("Clear Water");
  else if (ntu < 250)
  lcd_i2c.print("Cloudy Water");
  else
  lcd_i2c.print("Very Mud/Dirty Wa");
 
  float voltagepH;
  float phvalue; float fphvalue;
  int sensorValuepH = analogRead(ph);
  voltagepH = sensorValuepH * (5 / 1023.0);
  phvalue = 7 + ((2.5 - voltagepH) / 0.25);
  fphvalue = phvalue - 2.50;
  lcd_i2c.setCursor(0, 2);
  lcd_i2c.print("pH Val = ");
  lcd_i2c.print(fphvalue);
  lcd_i2c.setCursor(0, 1);
 
  /*lcd_i2c.setCursor(0, 1);
  lcd_i2c.print("turb-vol= ");
  lcd_i2c.print(turbidityvoltage);*/
  tempSensor.requestTemperatures();             // send the command to get temperatures
  float tempCelsius = tempSensor.getTempCByIndex(0);  // read temperature in Celsius
  lcd_i2c.setCursor(0, 3);
  lcd_i2c.print("Temp = ");
  lcd_i2c.print(tempCelsius);
  lcd_i2c.write(0xDF);
  lcd_i2c.print("C");
 
 
  /*lcd_i2c.setCursor(0, 2);
  lcd_i2c.print("NTU Val= ");
  lcd_i2c.print(ntu);*/
   
  delay(1000);
  lcd_i2c.clear();
}
```cpp
