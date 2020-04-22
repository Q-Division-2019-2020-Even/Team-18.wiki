### const int ledPin = 13;
### const int ldrPin = A0;
### void setup() {
###  // put your setup code here, to run once:
### pinMode(1,OUTPUT);
### pinMode(2,OUTPUT);
### pinMode(3,OUTPUT);
### pinMode(4,OUTPUT);
### pinMode(5,OUTPUT);
### pinMode(6,OUTPUT);
### pinMode(7,OUTPUT);
### pinMode(8,OUTPUT);
### pinMode(9,OUTPUT);
### pinMode(10,OUTPUT);
### pinMode(ledPin, OUTPUT);
### pinMode(ldrPin, INPUT);
### Serial.begin(9600);
}

### void loop()
 {

### int ldrStatus = analogRead(ldrPin);
### if (ldrStatus <= 200) {
### digitalWrite(ledPin, HIGH);
### Serial.print("Its DARK, Turn on the LED : ");
### Serial.println(ldrStatus);}
### else {
### digitalWrite(ledPin, LOW);
### Serial.print("Its BRIGHT, Turn off the LED : ");
### Serial.println(ldrStatus);}
### digitalWrite(1,HIGH);
### digitalWrite(2,LOW);
### delay(1000);
### digitalWrite(1,LOW);
### digitalWrite(2,HIGH);
### delay(1000);
### digitalWrite(1,LOW);
### digitalWrite(2,LOW);
### delay(1000);
### digitalWrite(3,HIGH);
### digitalWrite(4,LOW);
### delay(1000);
### digitalWrite(3,LOW);
### digitalWrite(4,HIGH);
### delay(1000);
### digitalWrite(3,LOW);
### digitalWrite(4,LOW);
### delay(1000);
### digitalWrite(5,HIGH);
### digitalWrite(6,LOW);
### delay(1000);
### digitalWrite(5,LOW);
### digitalWrite(6,HIGH);
### delay(1000);
### digitalWrite(5,LOW);
### digitalWrite(6,LOW);
### delay(1000);
### digitalWrite(7,HIGH);
### digitalWrite(8,LOW);
### delay(1000);
### digitalWrite(7,LOW);
### digitalWrite(8,HIGH);
### delay(1000);
### digitalWrite(7,LOW);
### digitalWrite(8,LOW);
### delay(1000);
### digitalWrite(9,HIGH);
### digitalWrite(10,LOW);
### delay(1000);
### digitalWrite(9,LOW);
### digitalWrite(10,HIGH);
### delay(1000);
### digitalWrite(9,LOW);
### digitalWrite(10,LOW);
### delay(1000);