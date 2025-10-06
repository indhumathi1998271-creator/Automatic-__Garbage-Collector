# Automatic-__Garbage-Collector
To design a smart garbage bin that automatically opens its lid when a person approaches and collects trash using sensors and motors. This reduces human contact, improves hygiene, and promotes smart waste management.
#include <Servo.h>

Servo lidServo;          // Create servo object
const int trigPin = 9;   // Ultrasonic TRIG pin
const int echoPin = 10;  // Ultrasonic ECHO pin
long duration;
int distance;

void setup() {
  Serial.begin(9600);
  lidServo.attach(3);      // Servo connected to pin 3
  lidServo.write(0);       // Close lid initially
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.println("Automatic Garbage Collector Started");
}

void loop() {
  // Send ultrasonic pulse
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // Read echo time
  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2;  // Convert to cm
  Serial.print("Distance: ");
  Serial.println(distance);

  // If object detected within 10 cm
  if (distance <= 10 && distance > 0) {
    lidServo.write(90);    // Open lid
    delay(3000);           // Wait for trash to drop
    lidServo.write(0);     // Close lid
  }

  delay(500);
}
