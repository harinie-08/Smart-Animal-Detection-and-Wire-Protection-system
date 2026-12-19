# Smart-Animal-Detection-and-Wire-Protection-system
An Arduino-based smart animal detection system designed to prevent animal-related wire damage through real-time detection and alert mechanisms
#define PIR_SENSOR 27
#define BUZZER 25
#define LED 2
#define WIRE_SENSOR 26

void setup() {
  Serial.begin(115200);

  pinMode(PIR_SENSOR, INPUT);
  pinMode(BUZZER, OUTPUT);
  pinMode(LED, OUTPUT);

  pinMode(WIRE_SENSOR, INPUT_PULLUP);

  digitalWrite(BUZZER, LOW);
  digitalWrite(LED, LOW);

  Serial.println("Smart Animal Detection System Started");
}

void loop() {

  int animal = digitalRead(PIR_SENSOR);
  int wireStatus = digitalRead(WIRE_SENSOR);

  if (animal == HIGH) {

    Serial.println("Animal Detected!");

    digitalWrite(BUZZER, HIGH);
    digitalWrite(LED, HIGH);

  }

  else if (wireStatus == HIGH) {

    Serial.println("WARNING! Wire Disconnected!");

    digitalWrite(BUZZER, HIGH);
    digitalWrite(LED, HIGH);

  }

  else {

    Serial.println("System Normal");

    digitalWrite(BUZZER, LOW);
    digitalWrite(LED, LOW);

  }

  delay(500);
}
