# IDIYANALE
- This project is about measuring Nitrogen, Phosphorus, and Potassium concentrations, the NPK Soil Health Monitoring System assesses soil fertility. It delivers real-time feedback on soil condition and helps users select appropriate crops according to nutrient profiles. Through data-informed choices, this tool seeks to boost agricultural yields, minimize resource inefficiency, and encourage environmentally sustainable farming.
</BR>
#include <Wire.h> #include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 20, 4);

int button = A3; int menuCounter = 0;

int nitrogenPin = A0; int phosphorusPin = A1; int potassiumPin = A2;

int nitrogen; int phosphorus; int potassium;

void setup(){ Display_Lcd(); delay(2000); Serial.begin(9600);

} void loop(){

Npk_Show();

}

void Npk_Show(){ nitrogen = analogRead(nitrogenPin); phosphorus = analogRead(phosphorusPin); potassium = analogRead(potassiumPin); int Value_button = analogRead(button); Serial.println(Value_button);

lcd.clear();
lcd.print("Nitrogen:"); lcd.print(nitrogen); lcd.print(" mg/kg");
lcd.setCursor(0, 1);
 lcd.print("Phosphorus:"); lcd.print(phosphorus); lcd.print(" mg/kg");
lcd.setCursor(0, 2);
lcd.print("Potassium:");   lcd.print(potassium);   lcd.print(" mg/kg");
if(nitrogen >= 60 && nitrogen <= 100 && phosphorus >= 40 && phosphorus <= 60 && potassium >= 200 && potassium <= 300) { lcd.setCursor(0, 3); lcd.print("HEALTHY SOIL"); } else { lcd.setCursor(0, 3); lcd.print("UNHEALTHY SOIL");

  }
delay(2000);

}

void Display_Lcd(){ lcd.init(); lcd.backlight();

lcd.setCursor(0,0); lcd.print("NPK System Ready");

} void Eggplant(){ if(nitrogen >= 60 && nitrogen <= 100 && phosphorus >= 40 && phosphorus <= 60 && potassium >= 200 && potassium <= 300)

} void Pechay(){ if(nitrogen >= 60 && nitrogen <= 100 && phosphorus >= 40 && phosphorus <= 60 && potassium >= 200 && potassium <= 300)

} void Ampalaya(){ if(nitrogen >= 60 && nitrogen <= 100 && phosphorus >= 40 && phosphorus <= 60 && potassium >= 200 && potassium <= 300)

} void BellPepper(){ if(nitrogen >= 60 && nitrogen <= 100 && phosphorus >= 40 && phosphorus <= 60 && potassium >= 200 && potassium <= 300)

} void Kamatis(){ if(nitrogen >= 60 && nitrogen <= 100 && phosphorus >= 40 && phosphorus <= 60 && potassium >= 200 && potassium <= 300)

}
