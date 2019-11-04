


#include <Stepper.h>

const int stepsPerRevolution = 2038;  // change this to fit the number of steps per revolution


// initialize the stepper library on pins 8 through 11:
Stepper myStepper(stepsPerRevolution, 8, 9, 10, 11);

void setup() {
  // set the speed at 60 rpm:
  myStepper.setSpeed(15);
  // initialize the serial port:
  Serial.begin(9600);
  //initialize button & LEDs
  pinMode(7, INPUT);
  pinMode(12, OUTPUT);
  pinMode(13, OUTPUT);

}

void loop() {

  if (digitalRead (7) == HIGH) {    // Set as a condition for the if the push button of a High signal

    digitalWrite(12, HIGH);  // Turn on the LEDs
    digitalWrite(13, HIGH);
  

    Serial.println("clockwise");
    myStepper.step(stepsPerRevolution); // Connect the motor clockwise
    delay(500);   //Wait half a second

    
    Serial.println("counterclockwise");  // step one revolution in the other direction
    myStepper.step(-stepsPerRevolution);
    delay(2000);

    digitalWrite(12, LOW);      // Turn off the LEDs
    digitalWrite(13, LOW);
  }
}