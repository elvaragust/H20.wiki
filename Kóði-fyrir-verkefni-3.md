# her er koðinn fyrir 3.9 import serial
## fyrir transmitter

###  //Include Libraries
###  #include <SPI.h>
###  #include <nRF24L01.h>
###  #include <RF24.h>

###  //create an RF24 object
###  RF24 radio(9, 8);  // CE, CSN

###  //address through which two modules communicate.
###  const byte address[6] = "00001";

###  void setup()
###  {
  ###  radio.begin();
  
###  //set the address
  ###  radio.openWritingPipe(address);
  
  ###  //Set module as transmitter
  ###  radio.stopListening();
###  }
###  void loop()
###  {
  ###  //Send message to receiver
  ###  const char text[] = "Elvar Ágúst";
  ###  radio.write(&text, sizeof(text));
  
  ###  delay(1000);
  ###  }


## Herna fyrir receiver

###  //Include Libraries
###  #include <SPI.h>
###  #include <nRF24L01.h>
###  #include <RF24.h>

###  //create an RF24 object
###  RF24 radio(9, 8);  // CE, CSN

###  //address through which two modules communicate.
###  const byte address[6] = "00001";

###  void setup()
###  {
###    while (!Serial);
###      Serial.begin(9600);
  
###    radio.begin();
  
###    //set the address
###    radio.openReadingPipe(0, address);
  
###    //Set module as receiver
###    radio.startListening();
###  }

###  void loop()
###  {
###    //Read the data if available in buffer
###    if (radio.available())
###    {
###      char text[32] = {0};
###      radio.read(&text, sizeof(text));
###      Serial.println(text);
###    }
###  }
