# lixeira-inteligente
Um projeto inteligente para criar uma lixeira que abre autonomamente. 

#include <Servo.h>

const int trigPin = 9;   // Pino TRIG do sensor ultrassônico
const int echoPin = 10;  // Pino ECHO do sensor ultrassônico
const int servoPin = 6;  // Pino do servo motor (pode mudar se quiser)

Servo tampa;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  tampa.attach(servoPin);
  tampa.write(0); // Posição inicial (tampa fechada)
  Serial.begin(9600);
}

void loop() {
  // Emite pulso ultrassônico
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // Mede o tempo até o eco retornar
  long duracao = pulseIn(echoPin, HIGH);
  
  // Converte tempo em distância (cm)
  int distancia = duracao * 0.034 / 1;

  Serial.print("Distancia: ");
  Serial.print(distancia);
  Serial.println(" cm");

  // Se a mão estiver próxima (menos de 10 cm)
  if (distancia > 1 && distancia <= 15
     ) {
    tampa.write(100);       // Abre a tampa (ângulo em pé)
    delay(7000);          // Espera 7 segundos
    tampa.write(0.50);        // Fecha a tampa
  }

  delay(200); // Pequena pausa antes da próxima leitura
}
