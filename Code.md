
#define outputA 2
 #define outputB 3
 #define reset_button 5
 int counter = 0;
 int star = 0;
 int aState;
 int aLastState;
 void setup() { 
 pinMode (outputA,INPUT);
 pinMode (outputB,INPUT);
 pinMode (reset_button, INPUT);
 
 Serial.begin (115200);
 // Reads the initial state of the outputA
 aLastState = digitalRead(outputA); 
 } 
 void loop() { 
 aState = digitalRead(outputA); // Reads the "current" state of the outputA
 // If the previous and the current state of the outputA are different, that means a Pulse has occured
 if (aState != aLastState){ 
 // If the outputB state is different to the outputA state, that means the encoder is rotating clockwise
 if (digitalRead(outputB) != aState) { 
 counter ++;
 } else {
 counter --;
 }
 if (counter == 40 || counter == - 40){
counter = 0;
 }
 if (counter > -6 && counter <= 4){
star = 1;
//Serial.println("Minnie");
 }
 if (counter > 4 && counter <= 14){
star = 4;
//Serial.println("John");
 }
 if (counter > 14 && counter <= 24){
star = 3;
//Serial.println("Amy");
 }
 if (counter > 24 && counter <=34){
star = 2;
//Serial.println("David");
 }
if (counter < -6 && counter >= - 16){
star = 2;
//Serial.println("David");
 }
 if (counter < - 16 && counter >= - 26){
star = 3;
//Serial.println("Amy");
 }
 if (counter < - 26 && counter >= - 36){
star = 4;
//Serial.println("John");
 }
 if (counter > 34 && counter < 40){
star = 1;
//Serial.println("Minnie");
 }
 if (counter < - 36 && counter > -40){
star = 1;
//Serial.println("Minnie");
 }
 //Serial.print("Position: ");
 //Serial.println(counter);
 Serial.write(star);
 delay(1);
 }
 aLastState = aState; // Updates the previous state of the outputA with the current state
 if (digitalRead(reset_button) == HIGH){
 }
 else {
 }
 }