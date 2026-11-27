---
title: "Spooky Signals"
platform: microbit
language: python
level: Beginner
duration: 20 mins
kit:
    - 2 x micro:bit
    - Python coding editor
    - Micro USB cable
    - 2 xBattery pack (optional)
image: /learn/microbit/python/spooky-signals/SpookySignals_Cover.svg
youtube: ""
pdf: /learn/microbit/python/spooky-signals/.pdf
draft: false
---

::::tutorial-steps

:::step{title="Overview"}

#### Can you send a ghost across the room without touching it? Let's find out!

In this project you will make a ghost that can travel between two :g[micro:bits]{slug="micro-bit"}. Shake one micro:bit, and a ghost appears on the other one. The ghost is the message, and the micro:bits pass it along using :g[radio]{slug="radio-group"}.

You will write a :g[while loop]{slug="while-loop"} that keeps checking for messages and shakes, and use an :g[accelerometer]{slug="accelerometer"} to notice when a micro:bit is shaken. When a message arrives, you'll store it in a :g[variable]{slug="variable"}, then use an :g[if statement]{slug="if-statement"} to decide what to show on the :g[LED matrix]{slug="led-matrix"}.

Each step adds a little more to your ghost game, so take your time and test as you go.

::callout{icon="🎯" color="green"}
**What you'll learn**

- How two micro:bits can talk to each other wirelessly
- How to use an accelerometer to detect a shake
- How to use a while loop to keep checking for messages
- How to show a picture on the LED matrix
- How code runs one step at a time
::
:::

:::step{title="What you'll need"}
::what-youll-need
::
:::

:::step{title="Key words"}
::key-words{terms="accelerometer,if-statement,importing-libraries,micro-bit,led-matrix,radio-group,variable,while-loop"}
::
:::

:::step{title="Navigating to the Python editor "}
1. Open your favourite web browser. We recommend either Google Chrome or Microsoft Edge.
2. In the address bar, type [python.microbit.org](https://python.microbit.org/v/3).
3. Close the left-hand panel by selecting the arrow pointing left.
4. Delete the example code below `from microbit import *`, so you have a clean space to type in.


![Creating a new micro:bit project in Python](/learn/microbit/python/spooky-signals/SS_PythonEditor.webp)

:::

:::step{title="Import the Radio Library"}
1. Under `from microbit import *`, type `import radio`, then press **Enter**.

This adds the radio library, so your code can send and receive messages.

![The Python code to import the radio library](/learn/microbit/python/spooky-signals/SS_ImportingLibraries.webp)

:::

:::step{title="Turn On the Radio"}
1. Type `radio.on()` under `import radio`, then press **Enter**.
2. Type `radio.config(group=30)`, then press **Enter**.

This turns on the radio and sets the radio group. Both micro:bits need the same group number to hear each other.

![Turning the radio on and configuring radio group](/learn/microbit/python/spooky-signals/SS_ConfiguringRadio.webp)

::callout{icon="💡" color="green"}
**Note:** If you are working with more than one pair of micro:bits, give each pair a different radio group number. Groups range from 1 to 255.
::
:::

:::step{title="Create the While Loop"}
1. Type `while True:` under `radio.config(group=30)`, then press **Enter**.

When you press **Enter**, the cursor moves in automatically. Everything you type from now on goes inside the while loop, so the code keeps running and checking for messages and shakes.

![Creating the while loop to make our code run forever](/learn/microbit/python/spooky-signals/SS_CreateWhileLoop.webp)

:::

:::step{title="Create the incoming Variable"}
1. Inside the while loop, type `incoming = radio.receive()`, then press **Enter**.

The **incoming** variable is a labelled box. It stores any message the micro:bit receives. If no message has arrived, the box stays empty.

![Creating the incoming variable](/learn/microbit/python/spooky-signals/SS_CreateVariable.webp)
:::

:::step{title="Show the Ghost When a Message Arrives"}
1. Type `if incoming:`, then press **Enter**. The cursor will move in automatically.
2. Type `display.show(Image.GHOST)`, then press **Enter**.
3. Press **Backspace** once. This moves the cursor back so the next line lines up with `if incoming:`.

Picture names start with a capital **I**, and they must match exactly, so check the spelling carefully.

![Showing the incoming message as a GHOST](/learn/microbit/python/spooky-signals/SS_IncomingMessage.webp)

:::

:::step{title="Send the Ghost When Shaken"}
1. Type `if accelerometer.was_gesture("shake"):`, then press **Enter**. Check that this line lines up with `if incoming:`, not inside it.
2. Type `display.clear()`, then press **Enter**.
3. Type `radio.send("GHOST")`.

When you shake the micro:bit, the ghost clears from its screen, and the word GHOST is sent to the other micro:bit.

![Sending the ghost to other micro:bit](/learn/microbit/python/spooky-signals/SS_OutgoingMessage.webp)

You have now finished the Spooky Signals code. Next, you'll download it to your micro:bits and see the ghost in action.

:::

:::step{title="Download your code"}
Your spooky signals is ready to transfer to the micro:bit.

1. Plug one micro:bit into your computer using the micro USB cable.
2. Select the **three little dots** next to **Send to micro:bit**.
3. Select **Connect**, then follow the on-screen prompts.
4. Select **Send to micro:bit** to download the code.
5. Unplug that micro:bit, then plug in the other one and repeat steps 1 to 4.

Both micro:bits need the same code, so don't skip the second one!

![Downloading the code](/learn/microbit/python/spooky-signals/DownloadingCode.webp)

:::

:::step{title="Test your Spooky Signals"}
Unplug both micro:bits from the computer, and plug in a battery pack for each one. Shake one micro:bit. Its ghost vanishes, and a ghost appears on the other micro:bit's screen. Shake the other one to send the ghost back!

It's like a game of supernatural catch. Grab a friend and have a go!

Grab a friend and have a go!

:::

:::step{title="Try it yourself"}
::try-it
**Challenge: Ghost Timer**

**Goal:** Make the ghost disappear after 3 seconds.

**Hint:** Under `display.show(Image.GHOST)`, type `sleep(3000)` at the same indent, then press **Enter**. On the next line, type `display.clear()`. Each 1000 is one second, so 3000 is three seconds.

_Good to know: If the ghost doesn't vanish, check that both lines are indented to the same level as `display.show(Image.GHOST)`._

::
:::

:::step{title="Stuck? Quick fixes"}
| Problem                                         | Try this                                                                                                                         |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| The editor shows an error in red                | Check your spelling and capital letters, such as `Image.GHOST`. Check that the lines inside each `if` or `while` are indented.   |
| The ghost doesn't appear on the other micro:bit | Make sure **both** micro:bits have the code, and that both use **group 30**. Keep them close together.                           |
| Shaking doesn't send a ghost                    | Check that the `if accelerometer.was_gesture("shake"):` line lines up with `if incoming:`, and that it's inside `while True:`.   |
| The micro:bit doesn't show up when you connect  | Use a data USB cable, not a charge-only one. Press the reset button on the back of the micro:bit, then select **Connect** again. |
| Another pair's ghost appears on your micro:bit  | Give each pair a different radio group, such as 30 for one pair and 31 for another.                                              |
:::

::::