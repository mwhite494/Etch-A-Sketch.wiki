**1. Where in this code does the drawing occur?**

Within the _client.js_ file when the socket receives a "new-pos" message.

'''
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
'''

**2. What are the inputs to the drawing function?**

An array with two values, the x and y position of the cursor of the canvas.

**3. How can the screen be cleared?**

By emitting the message "reset" to the socket and executing the code below.

'''
socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
  firstMessage=true;
  ctx.clear();
});
'''