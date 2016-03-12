# ECE 387 Midterm: An LCD that understands you

![GIF](http://i864.photobucket.com/albums/ab205/WhiteTurkey/2016-03-11%2021_58_24_zpso3u8rldi.gif)

### Introduction
Liquid crystal displays aren’t that complex. Most people just attach them to the rest of their project, have it display the temperature or something. So why would someone pick an LCD module as the sole focus of a project? Because having an LCD tell you something is only a small part of its potential. It’s a one way conversation. Instead, this project demonstrates a scenario that requires the user to communicate with the system in a more complex fashion. So not only is the LCD printing some text for you to read, but also giving you a tool, making it easy to input information into the embedded system. This is LCD password verification module.

### Starter Stuff (Hardware)
The final version of this project required the following components:
* An Arduino UNO R3  [ ($20.88) ](http://www.amazon.com/Arduino-Board-Module-ATmega328P-Blue/dp/B008GRTSV6/ref=sr_1_3?s=electronics&ie=UTF8&qid=1457651393&sr=1-3&keywords=arduino+uno "arduino amazon")
* 16 x 2 LCD display [($9.95)](https://www.adafruit.com/products/181 "LCD product page")
* Rotary Encoder [($4.50)](https://www.adafruit.com/products/377 "rotary encoder")

Additionally, you would find all of the necessary hardware in [Sunfounder’s Arduino Uno Project Starter kit](http://www.amazon.com/SunFounder-Project-Starter-Arduino-Mega2560/dp/B00D9NQDAG/ref=sr_1_1?ie=UTF8&qid=1457652432&sr=8-1&keywords=sunfounder+arduino+kit "sunfounder amazon kit") ($52.99), which also includes the basic wires and breadboard you would need to assemble this project. Another valuable resource is [Sunfounder’s project tutorials](http://www.sunfounder.com/index.php?c=case_incs&a=detail_&id=96&name=super%20kit), which was referenced when researching this project. I didn’t end up using any of their code, but it’s still a great place to start when you are just beginning with LCDs.

Now let’s take a look at the LCD display. Nearly every 16 x 2 LCD (including the one linked above) runs off of a Hitachi HD44780 chipset. What’s awesome about this chip, is that it comes pre-loaded with an entire character library. This means that, for displaying text, you don’t have to define the state of each individual pixel. You can simply send the address data that corresponds to the character pattern you need (Ex: 0010 0100 = “$”). The entire code library, as well as the hardware schematics and tons of other useful information can be found in the [HD44780 data sheet](https://www.sparkfun.com/datasheets/LCD/HD44780.pdf "datasheet").

Before getting into the code, I’m also going to briefly run through the different pins of the LCD module, and how the components should be wired. There are 16 pins on the LCD:
* **VSS and VDD:** powers the chipset (connected to ground and 5V)
* **VO:** adjusts contrast (connected to D5)
* **RS:** selects which register you are writing to (connected to D4)
* **R/W:** read/write pin (in this project we won’t be reading anything so connected to ground)
* **E:** enable pin (connected to D6)
* **D0-D7:** digital data pins (connect 4-7 to D10-D12)
* **A and K:** powers LED backlight (connect to ground and 3.3 V)

Of course there’s also a matter of connecting the rotary encoder, which will be used to select  the digits of our password. It has 2 pins for power (use 5 V) and 3 data pins, connected to the remaining  vacant digital inputs on the uno board. Obviously this can all be a little hard to picture, so I’ve also included a wiring diagram for my setup (Figure 1).

![Figure 1](http://i864.photobucket.com/albums/ab205/WhiteTurkey/387%20Midterm_bb_zpsmyzj2mwq.jpg "Figure 1: Wiring Diagram")

You will notice that there’s also a pushbutton wired into this schematic. While it is not currently being utilized in the latest version of this project, I do have future plans for incorporating this piece into the software for added functionality, so I’ve included it in this wiring diagram.  You can also reference the more detailed schematic in Figure 2.

![Figure 2](http://i864.photobucket.com/albums/ab205/WhiteTurkey/387%20Midterm_schem%20wire_zpsbjeatlco.jpg "Figure 2: Schematic")

### Starter Stuff (Software)
As mentioned earlier, I started this project by referencing Sunfounder’s LCD tutorial (Reference 1). And while it was a good learning resource, most of the code was used to implement scrolling text. However it did lead me to [Arduino’s Liquid Crystal Library](https://www.arduino.cc/en/Reference/LiquidCrystal). This library was an invaluable source for this project, and the majority of my “starter code”. After initializing the pins being used to control the LCD:

`LiquidCrystal lcd(4, 6, 10, 11, 12, 13);`

…the usual challenges of displaying text on an LCD becomes a simple matter of calling the appropriate command. This project utilizes `.home()`, `.clear()`, `.print()`, and `.setCursor()` to name a few. Apart from this library, no code was directly copied for the purpose of controlling the display module. However, code for controlling the rotary encoder was taken from 2 sources.

Reading the direction change of the rotary encoder was handled by code found in another one of [Sunfounder’s tutorials](http://www.sunfounder.com/index.php?c=case_incs&a=detail_&id=102&name=super%20kit).  In this code you’ll find a getEncoderTurn() function, which returns an int value representing the turn of the rotary encoder’s knob:

	int getEncoderTurn(void)
	{
	  static int oldA = HIGH;
	  static int oldB = HIGH;
	  int result = 0;
	  int newA = digitalRead(clkPin);//read the value of clkPin to newA
	  int newB = digitalRead(dtPin);//read the value of dtPin to newB
	  if (newA != oldA || newB != oldB)
	  {
	    // something has changed
	    if (oldA == HIGH && newA == LOW)
	    {
	      result = (oldB * 2 - 1);
	    }
	  }
	  oldA = newA;
	  oldB = newB;
	  return result;
	}

On top of turning the knob, the encoder also acts as a pushbutton. Since my understanding of button implementation in software was a little rusty, I also referenced a tutorial in [Arduino’s learning page](https://www.arduino.cc/en/Tutorial/Button). This code allowed me to use a somewhat sophisticated implementation of button logic. It’s primary advantages are a software-based debounce, and implementing logic **once** for each button press (instead of infinite looping while the button is in the HIGH state). The primary function of this code can be seen below:

	void loop() {
	  // read the state of the pushbutton value:
	  buttonState = digitalRead(buttonPin);
	
	  // check if the pushbutton is pressed.
	  // if it is, the buttonState is HIGH:
	  if (buttonState == HIGH) {
	    // turn LED on:
	    digitalWrite(ledPin, HIGH);
	  } else {
	    // turn LED off:
	    digitalWrite(ledPin, LOW);
	  }
	}

This concludes my beginning resources for this project. Essentially,  this allows me to print text on the LCD, and read the rotation/button press of the rotary encoder. Next I’ll explain all of the logic that went into accepting user input, and storing passwords.

### Modifying the Design
With the liquid crystal library at hand, the next major step was to give the user the ability to cycle through 10 digits, 0 - 9, using the turn of the rotary encoder. By calling getEncoderTurn(), we can get a positive or negative integer that can be used to “update” the current value of the digit selection. And at each loop of the code, this value is updated, printed to the LCD, and the cursor is set back to the current position being entered:

	int change = getEncoderTurn();
	encoderVal = encoderVal + change;
	if (encoderVal == 10)
	{
	  encoderVal = 0;
	}
	if (encoderVal == -1) {
	  encoderVal = 9;
	}
	// display the current value on LCD and reset cursor
	lcd.print(encoderVal);
	lcd.setCursor(n, 1); 

Next, the button logic was used to store the value of that digit into an integer array, and then increment the value of “n” (which is the variable used to control the length of the password and which digit is being entered):

	if (buttonState != lastButtonState) {
	if (digitalRead(swPin) == LOW) {
	  lcd.noCursor();
	  password[n] = encoderVal;
	  n++;

These concepts make up the basic logic of this project. It allows you to input a passcode (of a length chosen by the programmer) digit-by-digit, and the value will be stored into an array. The remaining aspects of the project, which you can further examine in the full code directory, were a matter of creating the different scenarios of this password verification process. It involved the creation of 3 methods: `createPassword()`, `checkPassword()`, and `verifyPassword()`. First the user creates a password that’s saved into the system’s memory. CheckPassword then puts the user into a looping cycle, where they try to re-enter the correct password. Each time this second set of numbers is entered, the code calls verifyPassword() to determine if it is, in fact, the correct password.

Because most of the logic resides in these methods, the main() section looks pretty bare, but you can still make out the “skeleton process” of this system:
	void loop() {
	  
	  if (!pwSet) {
	createPassword();
	  } else {
	checkPassword();
	  }
	}

Now that’s a pretty brief rundown of the **most important parts** of the code. There’s a lot more code that went into setting up these processes, as well as code that defines the outcomes of this particular application. For example: the section of code that gives the user a “Password Saved” message, before moving onto the re-entering process. But for brevity, I’ll just refer you to the [full code](https://github.com/fisherc8/387-midterm/blob/master/LCD_Midterm__full_code_.ino) if you have further interest in these details.

### Moving Forward
And after all this work, you’re left with…a sort of boring LCD screen. And I’d probably agree with you, except the most exciting accomplishment of this project is not the physical device sitting on the desk in front of you: it’s where you can take this concept into future designs. We’ve now developed a user interface that is not only efficient at accepting information input from a human user, but it’s also very easy for that user to understand. It’s not a matter of blindly pressing buttons and watching some LED’s light up (to be deciphered by some coded manual). No, instead the user look at the numbers they’ve chosen, they can see what stage they are at in this embedded systems process.

Taking apart and putting this project back together is it’s primary function. The rotary encoder is fun and all, but maybe you want to replace it with a 10 digit keypad? Maybe add a microphone, implement some voice recognition, and the user can **say** their password. Maybe, you don’t need a password system at all. This system could be easily adapted to create, say, a menu selection screen. I know people throw this expression around a lot, but really, the possibilities are endless.

### Resources
Electrical Components 
* [http://www.amazon.com/Arduino-Board-Module-ATmega328P-Blue/dp/B008GRTSV6/ref=sr\_1\_3?s=electronics&ie=UTF8&qid=1457651393&sr=1-3&keywords=arduino+uno](http://www.amazon.com/Arduino-Board-Module-ATmega328P-Blue/dp/B008GRTSV6/ref=sr_1_3?s=electronics&ie=UTF8&qid=1457651393&sr=1-3&keywords=arduino+uno)(03/10/2016)
* [https://www.adafruit.com/products/181](https://www.adafruit.com/products/181)(3/10/2016)
* [https://www.adafruit.com/products/377](https://www.adafruit.com/products/377)(3/10/2016)
* [http://www.amazon.com/SunFounder-Project-Starter-Arduino-Mega2560/dp/B00D9NQDAG/ref=sr\_1\_1?ie=UTF8&qid=1457652432&sr=8-1&keywords=sunfounder+arduino+kit](http://www.amazon.com/SunFounder-Project-Starter-Arduino-Mega2560/dp/B00D9NQDAG/ref=sr_1_1?ie=UTF8&qid=1457652432&sr=8-1&keywords=sunfounder+arduino+kit)(3/10/2016)

Referenced

1. [http://www.sunfounder.com/index.php?c=case\_incs&a=detail\_&id=96&name=super%20kit](http://www.sunfounder.com/index.php?c=case_incs&a=detail_&id=96&name=super%20kit) (2/20/2016)

Cited

1. [https://www.arduino.cc/en/Reference/LiquidCrystal](https://www.arduino.cc/en/Reference/LiquidCrystal) (2/20/2016)
2. [http://www.sunfounder.com/index.php?c=case\_incs&a=detail\_&id=102&name=super%20kit](http://www.sunfounder.com/index.php?c=case_incs&a=detail_&id=102&name=super%20kit) (2/28/2016)
3. [https://www.arduino.cc/en/Tutorial/Button](https://www.arduino.cc/en/Tutorial/Button) (2/29/2016)