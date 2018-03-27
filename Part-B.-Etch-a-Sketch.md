**1. Describe which sensors you are using as inputs and why.**

We chose to use potentiometers to set the x and y position of the drawing cursor as they most closely represented the original etch-a-sketch controls. We used a button to clear the canvas because clearing the canvas is binary action not requiring a sensor with an analog output. We chose to add an additional potentiometer to adjust the thickness of the drawing line, as the potentiometer gives a nice range of analog values. Finally we used a rotary encoder to set the color of the drawing line because when turning the rotary encoder the user can feel distinct clicks that they could associate with distinct colors.

**2. In what format does the server expect the X & Y values from the Arduino?**

As a two element array shown below, where x and y are integers.

```
var transmitData = [x,y];
```

**3. What else does the Arduino need to do?**

The Arduino needs to read the values of each sensor, write them to the Serial monitor with some distinguishing character that allows the server to differentiate each input, and finally give the user visual feedback on the LCD screen.

**4. What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code ? Why?**

The range of output x and y values can be retrieved from the _width_ and _height_ properties of the canvas object in _client.js_. Its better to perform this mapping on the client side as the client code has direct access to the canvas object and can adjust the width and height accordingly to the user's screen size.

**5. How often do you need to be sending data from the Arduino?**

Fast enough so that the user cannot notice the latency between giving an input and seeing the resultant feedback in their browser. In our case, serial communication with a baud rate of 9600 Hz was fast enough.

**6. Include a copy of the Arduino code, and a copy of your Server and client side code.**

**Arduino Code**  
**etchASketch.ino**

```
// include the library code:
#include <LiquidCrystal.h>

#define XAXIS A0 
#define YAXIS A2 
#define THICKNESS A1 
#define COLOR_A 7 
#define COLOR_B 6 
#define CLEAR 8 

int COLOR_POS= 0;
int COLOR_A_LAST = LOW;
int n = LOW;

int newX = 0;
int oldX = 0;
int newY = 0;
int oldY = 0;
int newT = 0;
int oldT = 0;

//LCD PINS
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

void setup(){
  pinMode(CLEAR, INPUT);
  pinMode (COLOR_B, INPUT_PULLUP);
  pinMode (COLOR_A, INPUT_PULLUP);
  lcd.begin(16,2);
  Serial.begin (9600);
}

void loop()
{
  static unsigned int counter4x = 0;      //the SparkFun encoders jump by 4 states from detent to detent
  static unsigned int counter = 0;
  static unsigned int prevCounter = 0;
  int tmpdata;
  tmpdata = read_encoder();
  if (tmpdata) {
    counter4x += tmpdata;
    counter = counter4x/4;
    counter = counter % 10;
    if (prevCounter != counter){
      Serial.print("c");
      Serial.println(counter);
    }
    prevCounter = counter;
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("Color");
    lcd.setCursor(0,1);
    
    switch (counter) {
      case 0: 
        lcd.print("Red");
        break;
      case 1: 
        lcd.print("Orange");
        break;
      case 2: 
        lcd.print("Yellow");
        break;
      case 3: 
        lcd.print("Light Green");
        break;
      case 4: 
        lcd.print("Green");
        break;
      case 5: 
        lcd.print("Teal");
        break;
      case 6: 
        lcd.print("Blue");
        break;
      case 7: 
        lcd.print("Purple");
        break;
      case 8: 
        lcd.print("Pink");
        break;
      case 9: 
        lcd.print("Black");
        break;
    }
  }

  if (digitalRead(CLEAR) == LOW) {
    Serial.println('d');
    lcd.clear();
    lcd.print("Cleared Image");
  }

  newX = analogRead(XAXIS);
  if (oldX >= newX + 10 || oldX <= newX - 10) {
    Serial.print('x');
    Serial.println(newX);
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("X-Axis");
   
    if(oldX > newX) {
      lcd.setCursor(0,1);
      lcd.print("---");   
    } else {
      lcd.setCursor(0,1);
      lcd.print("+++");   
    }
    
    oldX = newX;
  }

  newY = analogRead(YAXIS);
  if (oldY >= newY + 10 || oldY <= newY - 10) {
    Serial.print('y');
    Serial.println(newY);
    
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("Y-Axis");
    
    if(oldY > newY) {
      lcd.setCursor(0,1);
      lcd.print("---");   
    } else {
      lcd.setCursor(0,1);
      lcd.print("+++");   
    }
    
    oldY = newY;
  }

  newT = analogRead(THICKNESS);
  if (oldT >= newT + 10 || oldT <= newT - 10) {
    Serial.print('t');
    Serial.println(map(newT, 0, 1023, 3, 20));
    
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("Thickness");
    
    if(oldT > newT) {
      lcd.setCursor(0,1);
      lcd.print("---");   
    } else {
      lcd.setCursor(0,1);
      lcd.print("+++");   
    }
    oldT = newT;
  }
}
 
/* returns change in encoder state (-1,0,1) */
int read_encoder()
{
  static int enc_states[] = {
    0,-1,1,0,1,0,0,-1,-1,0,0,1,0,1,-1,0  };
  static byte ABab = 0;
  ABab *= 4;                   //shift the old values over 2 bits
  ABab = ABab%16;      //keeps only bits 0-3
  ABab += 2*digitalRead(COLOR_A)+digitalRead(COLOR_B); //adds enc_a and enc_b values to bits 1 and 0
  return ( enc_states[ABab]);
 
 
}
```

**Server Code**  
**server.js**

```

var express = require('express'); // web server application
var app = express(); // webapp
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http); // connect websocket library to server
var serverPort = 8000;
var serialPort = require('serialport'); // serial library
var readLine = serialPort.parsers.Readline; // read serial data as lines
var x = 0; 
var y = 0;

//---------------------- WEBAPP SERVER SETUP ---------------------------------//
// use express to create the simple webapp
app.use(express.static('public')); // find pages in public directory


// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});
//----------------------------------------------------------------------------//


//---------------------- SERIAL COMMUNICATION --------------------------------//
// start the serial port connection and read on newlines
const serial = new serialPort('/dev/tty.SLAB_USBtoUART', {
 baudRate:9600

});
const parser = new readLine({
  delimiter: '\r\n'
});

// Read data that is available on the serial port and send it to the websocket
serial.pipe(parser);
parser.on('data', function(data) { // on data from the arduino
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }else{ // any other data we try to forward by spliting it
    switch (data.charAt(0)) {
      case 'c': //COLOR
        let color = data.substring(1, data.length);
        console.log(color); 
        io.emit('color', color);
        break;
      case 'x':
        x = data.substring(1, data.length);
        console.log(x);
        break;
      case 'y':
        y = data.substring(1, data.length);
        console.log(y);
        break;
      case 'd': //DELETE
        io.emit('reset');
        break;
      case 't': //THICKNESS
        let thickness = data.substring(1, data.length)
        io.emit('thickness', thickness);
        break;
      default:
        console.log('hi');
    }
    var transmitData = [x,y];
    io.emit('new-pos', transmitData);
  }
});
//----------------------------------------------------------------------------//


//---------------------- WEBSOCKET COMMUNICATION -----------------------------//
// this is the websocket event handler and say if someone connects
// as long as someone is connected, listen for messages
io.on('connect', function(socket) {
  console.log('a user connected');
  io.emit('reset'); // call reset to make sure the website is clean

// if you get the 'disconnect' message, say the user disconnected
  io.on('disconnect', function() {
    console.log('user disconnected');
  });
});
```

**Client Code**  
**client.js**

```
var COLOUR =  '#505050';  // This is the drawing color
var radius = 3;           // Constant radio for the line
var socket = io();        // websocket to the server
var previousPosition=[0,0]; // previous position to draw a line from
var ctx = Sketch.create(); //Creating the drawing context
var firstMessage=true;    // What the first message, to start on the first value

    ctx.container = document.getElementById( 'container' ); //reference drawing canvas
    ctx.autoclear= false; // making sure it stays
    ctx.retina='auto';
    ctx.setup = function() { console.log( 'setup' );} // Setup all variables
    ctx.keydown= function() { if ( ctx.keys.C ) ctx.clear();} // handeling keydowns

    socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
    });

    socket.on('new-pos', function(newPosition) { // handling new sensor values

      let width = ctx.width;
      let height = ctx.height;

      newPosition[0] = map(newPosition[0], 0, 1023, 0, width);
      newPosition[1] = map(newPosition[1], 0, 1023, 0, height);

      if(firstMessage){ // if its the first message store that value as previous
        firstMessage=false;
        previousPosition=newPosition;
      }else{ // any other message we use to draw.
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';
        ctx.fillStyle = ctx.strokeStyle = COLOUR;
        ctx.lineWidth = radius;
        ctx.beginPath();  //begin a adrawing
        ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
        ctx.lineTo( newPosition[0],  newPosition[1]); // to
        ctx.stroke(); // and only draw a stroke
        previousPosition=newPosition; // update to the new position.
       }
    });
    
    socket.on('thickness', function(value) {
      radius = value;
    });

    socket.on('color', function(value) { 
      switch (value) {
        case '0': 
          COLOUR ="#f42424";
          break;
        case '1': 
          COLOUR = "#f48c42";
          break;
        case '2': 
          COLOUR = "#f2d21f";
          break;
        case '3': 
          COLOUR = "#8cf226";
          break;
        case '4': 
          COLOUR = "#01ad15";
          break;
        case '5': 
          COLOUR = "#28f4ff";
          break;
        case '6': 
          COLOUR = "#2800f0";
          break;
        case '7': 
          COLOUR = "#8f70ff";
          break;
        case '8': 
          COLOUR = "#ff07f6";
          break;
        case '9': 
          COLOUR = "#505050";
          break;
      }

      console.log(COLOUR);

      ctx.fillStyle = ctx.strokeStyle = COLOUR;
    });
```

**index.html**

```
<html>
<head>
<script src="/socket.io/socket.io.js"></script>
<script src="sketch.min.js" type="text/javascript"></script>
<script type="text/javascript">
    function saveMe() {
        let canvas = document.getElementsByTagName("canvas")[0];
        let img = canvas.toDataURL("image/png");
        document.getElementById("saveMeImage").src = img;
        
    }
</script>
<title>sketch.js &raquo; Basic Example</title>
        <style type="text/css">
            html, body {
                background: #EEEEEE;
            }
        </style>

</head>

<body>
 <div id="container"></div>
 <ul style="list-style: none; font-size: 16px;">
     <li><input type="button" style="width:220px; height:50px; font-size: 1.5em;" value="Save" id="saveMe" onClick="saveMe();"/></input>
 </ul>
 <script src ="client.js" type="text/javascript"> </script>

 <img id="saveMeImage" >
</body>

</html>
```