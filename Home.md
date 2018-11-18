#The Bored Bros Electric Longboard

![Capture.JPG](https://bitbucket.org/repo/qEgezRX/images/1742688745-Capture.JPG)

Check out our video [Here!](https://www.youtube.com/watch?v=KHuwPriVj1I&t=19s)

##Overview
This is the Bored Bros final project for CPE 185. We created an electric longboard that is controlled with an application on the user's android phone. While in use the user can view the direction the board is facing in the app.

##Operation
The user first must turn two power switches. One for the ESC/motor and one for the raspberry pi. Once powered on the user opens the app on their phone. The app first prompts them to turn on Bluetooth if they haven't then displays a list of paired devices. Once connected, the user is brought to the control screen which consists of a slide-bar, a stop button, and a disconnect button. the speed of the board is controlled with the slide-bar. to the left slows the board and to the right speed the board up. the stop button immediately cuts power to the motor, thus putting it in "neutral" so the board slows down naturally without throwing the user off.
The disconnect button also cuts power to the motor in the same fashion, but it also closes the BT connection between the devices.

##parts
The board consists of a few purchased electrical components:

- 270KV brushless DC motor

- 150A 1/8 Electric Speed Controller

- 14.8V 4S LiPo battery

- 5V 1A battery pack

- Raspberry Pi 3

- Electrical Compass module.

- A lot of Tape

#How We Did It
Using the parts above we had to connect everything together and strap it to the board. The diagram below shows how each part connects to each other.
![New Doc 2017-12-09 - Page 3.jpg](https://bitbucket.org/repo/qEgezRX/images/1483768300-New%20Doc%202017-12-09%20-%20Page%203.jpg)

There are really two circuits working together here to create a working product. There's the control circuit that includes the bluetooth connection, RPi, and compass. Then there's the power circuit which consists of the LiPo battery, Electric Speed Controller (ESC), and the DC motor.

The ESC is essentially a voltage controller that limits the voltage flowing from the battery to the motor. It does this by the means of a PWM input. the bigger the signal, the more voltage goes to the motor. A huge decision in this project was what to use to control this PWM signal. Many store-bought boards include an RF transmitter that the user holds to adjust the speed. Here at Bored Bros we decided that having a clumsy remote to add to your already full pockets wasn't going to cut it. Instead we decided to use your phone as the remote, and the PWM signal be controlled with a Raspberry Pi micro-computer.

#Code Snippets

All the source code can be found here:

* [Android App Source Code](https://bitbucket.org/theboredbros/source/src/9c20e408e0f928506f2eb67558b9df443096dac2/LED/app/src/main/java/com/boredbros/led/?at=master)

* [RPi Source Code](https://bitbucket.org/theboredbros/source/src/9c20e408e0f928506f2eb67558b9df443096dac2/RPi%20Source/Project.py?at=master&fileviewer=file-view-default)

First, lets look at the program that runs on the Pi.
After setting up the libraries and variables, the program enters an infinite loop. Once we're in the loop, we initialize a Bluetooth connection and start the PWM signal in the off position.
```
#!python
        server_socket=bluetooth.BluetoothSocket( bluetooth.RFCOMM ) 
        port = 1
        server_socket.bind(("",port))
        client_socket = 0				#setting up the bluetooth module to get ready for a connection
        print ("Awaiting SPP bluetooth connection")
        server_socket.listen(1)			#waits for an incoming connection before moving on.
 
        client_socket,address = server_socket.accept()	#accepts incoming connection.
        print ("Accepted connection from ",address)
        p.start( 2.5 ) #start PWM on MOTOR pin
```

Once there is a connection, we enter another while loop, this one checking if there's still a connection. If there's not, we turn of the PWM signal and return to waiting for a connection.
the first thing the loop does is read data from the bluetooth socket. It then reads input from the compass and sends it back to the phone.
```
#!python
                        data = client_socket.recv(1024)	#Stores input into "data". Data can have a value from 0-100.
                        print ("Received: %s" % data)

                        heading = hmctest.getHeading()	#Stores measured heading 
                        dirs = ["N", "NE", "E", "SE", "S", "SW", "W", "NW"]
                        i = (heading[0] + 22)//45
                        test = dirs[i%8]	#checks heading and assigns "test" to one of the 8 directions.
                        client_socket.send(test)	#sends the direction to the phone
```

The loop then determines what the PWM signal is to be sent to the ESC. It first checks to see if the user pressed disconnect, then calculates the PWM duty cycle corresponding to the input.
```
#!python
                        if (data == "q"):	#checks to see of the user pressed disconnect.
                                print ("Quit")
                                p.ChangeDutyCycle( 2.5 )	#set PWM signal to the zero position.
                                time.sleep ( 1 )
                                client_socket = 0	#disconnect bluetooth
                        elif (data != "q" ):
                                drive = (float(data) / 12.0) + 2.3	#calculates the PWM signal based off of "data". converts 0-100 to 2.3-10.83
                        if (drive < 101): #checks to see if drive is within it's limit.
                                p.ChangeDutyCycle( drive ) #sets the duty cycle based on drive.
```
This is the end of the inner loop. If the client is still connected we return to the beginning of the loop and run it again. All of this code is in a try/except statement for an added safety feature. If for any reason at all the bluetooth connection is lost unexpectedly we turn of the PWM signal and break from the inner loop. This cuts power to the motor allowing it to slow down naturally and not throw the user off. And that's the end of the program.

Looking at the Android application, things get a bit more complicated. I will only cover the basic methods that handle user input and send Bluetooth signals.

Once the Bluetooth is connected, the app waits for one of three things to happen. It either updates the seek-bar position of it's changed, waits for the stop button to be pressed, or waits for the disconnect button to be pressed.

If the seek-bar position is changed, it displays the position on the screen and sends it's new position over BT. It also updates the direction variable by receiving input. If there is input to receive it updates the display.
```
#!java
        speed.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener(){
            @Override
            public void onProgressChanged(SeekBar seekBar, int progress, boolean fromUser) {
                if( fromUser == true) {
                    speed_display.setText(String.valueOf(progress));
                    try {
                        btSocket.getOutputStream().write(String.valueOf(progress).getBytes());
                        bytes = btSocket.getInputStream().read(buffer);
                        if( bytes !0 NULL ) {
                            String inMessage = new String(buffer, 0, bytes);
                            Dir_display.setText(inMessage);
                        }
                    }
                    catch( IOException e) {
                        msg("Error");
                    }
                }
            }
```

If the stop button is pressed, we set the position of the seek-bar to 0. This in turn changes the position so the previous code will be ran and '0' will get sent over Bluetooth.
```
#!java
        btnOff.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                turnOffMotor();   //method to turn off
                speed.setProgress(0);
                speed_display.setText("0");
            }
        });

//turnOffMotor method
    private void turnOffMotor()
    {
            if (btSocket!=null)
            {
                try
                {
                    btSocket.getOutputStream().write('0' );
                }
                catch (IOException e)
                {
                    msg("Error");
                }
            }
    }
```

If the disconnect button is pressed we send 'q' over bluetooth
```
#!java
        btnDis.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Disconnect(); //close connection
            }
        });

//disconnect method
    private void Disconnect() {
        if (btSocket != null) //If the btSocket is busy
        {
            try {
                btSocket.getOutputStream().write('q');
                btSocket.close(); //close connection
            } catch (IOException e) {
                msg("Error");
            }
        }
        finish(); //return to the first layout

    }
```

#Current State

![IMG_20171210_202954204.jpg](https://bitbucket.org/repo/qEgezRX/images/685306400-IMG_20171210_202954204.jpg)
![Capture1.JPG](https://bitbucket.org/repo/qEgezRX/images/1622199084-Capture1.JPG)

As you can see from the picture above, it's not quite finalized. looking at the electronics, it works exactly as intended. But everything is connected to the board via a healthy amount of electrical tape. In the near future we plan on drafting an enclosure for the electronics and using a 3D printer to bring it into reality.
