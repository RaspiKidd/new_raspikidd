---
title: "Spooky Signals"
platform: microbit
language: edublocks
level: Beginner
duration: 20 mins
kit:
    - 2 x micro:bit
    - EduBlocks coding editor
    - Micro USB cable
    - 2 xBattery pack (optional)
image: /learn/microbit/edublocks/spooky-signals/SpookySignals_Cover.svg
youtube: ""
pdf: /learn/microbit/edublocks/spooky-signals/.pdf
draft: false
---

::::tutorial-steps

:::step{title="Overview"}
#### Can you send a ghost across the room without touching it? Let’s find out!

In this project you will learn how to send messages between two :g[micro:bits]{slug="micro-bit"} using :g[radio]{slug="radio-group"}. You will write a :g[while loop]{slug="while-loop"} that keeps checking for messages and shakes, and use an :g[accelerometer]{slug="accelerometer"} to notice when your micro:bit is shaken. When a message arrives, it gets stored in a :g[variable]{slug="variable"}, and the code shows a ghost on the :g[LED Matrix]{slug="led-matrix"}. Shake one micro:bit, and the ghost jumps to the other one!

Before you start, you’ll import the tools your code needs. Each step adds a little more to your ghost game, so take your time and test as you go.

::callout{icon="🎯" color="green"}
**What you'll learn**

- How to connect two micro:bits using radio
- How to use an accelerometer to detect a shake
- How to use a while loop to keep checking for messages
- How to store a message in a variable
- How to show a picture on the LED Matrix
::
:::

:::step{title="What you'll need"}
::what-youll-need
::
:::

:::step{title="Key words"}
::key-words{terms="accelerometer,importing-libraries,micro-bit,led-matrix,radio-group,variable,while-loop"}
::
:::

:::step{title="Navigating to the EduBlocks editor "}
First, let’s create a new EduBlocks project.

1. Open your favourite web browser. We recommend either Google Chrome or Microsoft Edge.
2. In the address bar, type [app.edublocks.org](https://app.edublocks.org/).
3. Select **micro:bit** under **Create New Project**.
4. Name your project **Spooky Signals**, and make sure **Blocks** is selected under **Type**.
5. Select **Create** to open the micro:bit code editor.

The EduBlocks micro:bit editor will now open.

![Creating a new micro:bit project in EduBlocks](/learn/microbit/edublocks/spooky-signals/ProjectSetup.webp)

::callout{icon="💡" color="gray"}
EduBlocks lets you build Python code using colourful blocks. The blocks snap together and help you see how the finished Python code is organised.
::
:::

:::step{title="Import the Tools"}
1. Select **Basic**, then select **Imports**. Drag a `from microbit import *` block under the `# Start code here` block.
2. Select **Basic**, then select **Imports** again. Drag an `import radio` block under the `from microbit import *` block.

Your starting code should look like this:

![The EduBlocks code to import libraries](/learn/microbit/edublocks/spooky-signals/SS_ImportingLibraries.webp)

:::

:::step{title="Turn On the Radio"}
1. Select **Radio**, then drag a `radio.on()` block under the `import radio` block.
2. Select **Radio**, then drag a `radio.config(group=23)` block under the `radio.on()` block.

The radio group is like a secret channel. Both micro:bits need the same number to hear each other.

![Turning the radio on and configuring radio group](/learn/microbit/edublocks/Spooky-Signals/SS_ConfiguringRadioModule.webp)

::callout{icon="💡" color="green"}
**Note:** If you are working with more than one pair of micro:bits, give each pair a different radio group number. Groups range from 1 to 255.
::
:::

:::step{title="Create the While Loop"}
1. Select **Basic**, then select **Loops**. Drag a `while True:` block under the `radio.config(group=23)` block.

The code inside a while loop keeps running, so your micro:bit is always ready to check for messages and shakes.

![Creating the while loop to make our code run forever](/learn/microbit/edublocks/spooky-signals/SS_WhileLoopCreation.webp)

:::

:::step{title="Create the incoming Variable"}
1. Select **Variables**, then select **Create variable**. Name it **incoming**.
2. Select **Variables**, then drag an `incoming = 0` block inside the `while True:` block.
3. Select **Radio**, then drag a `radio.receive()` block onto the **0**.

The **incoming** variable is a labelled box. It stores any message the micro:bit receives. If no message has arrived, the box stays empty.

Your code should look like this:

![Creating the incoming variable](/learn/microbit/edublocks/spooky-signals/SS_IncomingVariable.webp)
:::

:::step{title="Show the Ghost When a Message Arrives"}
1. Select **Basic**, then select **Logic**, then drag an `if True:` block under the `incoming = radio.receive()` block. Keep it inside the `while True:` block.
2. Drag an **incoming** block onto the **True** part of the `if` block.
3. Select **Display**, then drag a `display.show("Hello")` block inside the `if incoming:` block.
4. Select **Display**, then drag an `Image.RABBIT` block onto the word **Hello**. Change **RABBIT** to **GHOST**, so it reads `Image.GHOST`.

![Showing the incoming message as a GHOST](/learn/microbit/edublocks/spooky-signals/SS_IncomingMessage.webp)

:::

:::step{title="Send the Ghost When Shaken"}
1. Select **Basic**, then select **Logic**. Drag another `if True:` block under the `if incoming:` block. Make sure it lines up with the `if incoming:` block, and is not inside it.
2. Select **Accelerometer**, then drag an `accelerometer.was_gesture('shake')` block onto the **True** part of the new `if` block.
3. Select **Display**, then drag a `display.clear()` block inside the `if accelerometer.was_gesture('shake'):` block.
4. Select **Radio**, then drag a `radio.send("Hello")` block under the `display.clear()` block. Change **Hello** to **GHOST**.

When you shake the micro:bit, the ghost clears from its screen, and the word GHOST is sent to the other micro:bit.

![Sending the ghost to other micro:bit](/learn/microbit/edublocks/spooky-signals/SS_OutgoingMessage.webp)

:::

:::step{title="Download your code"}
Your spooky signals is ready to transfer to the micro:bit.

1. Connect the micro:bit to your computer using the micro USB cable.
2. In EduBlocks, select **Connect**.
3. Follow the instructions on the screen to pair your micro:bit.
4. If your browser asks for permission, choose the micro:bit from the list.
5. Select **Connect**.
6. Select **Flash** to send the code to the micro:bit.

![Downloading the code](/learn/microbit/edublocks/spooky-signals/DownloadingCodeEB.webp)

::callout{icon="🔌" color="gray"}
If EduBlocks cannot find the micro:bit, try another USB cable. Some cables can only charge devices and cannot transfer code.
::
:::

:::step{title="Test your Spooky Signals"}
Unplug both micro:bits from the computer, and plug in a battery pack for each one. Shake one micro:bit. Its ghost vanishes, and a ghost appears on the other micro:bit’s screen. Shake the other one to send the ghost back!

It’s like a game of supernatural catch. Grab a friend and have a go!
:::

:::step{title="Try it yourself"}
::try-it
**Challenge: Ghost Timer**
**Hint:** Inside the `if incoming:` block, after the `display.show(Image.GHOST)` block, add a `sleep(3000)` block from **Basic**. Then add a `display.clear()` block after it. Each 1000 is one second, so 3000 is three seconds.

**Bonus:** Can you make the ghost appear and vanish three times in a row? Try a `for` loop from **Loops**.

_Good to know: If the ghost doesn’t vanish, check that the `sleep` block is inside the `if incoming:` block, and that you typed 3000, not 300._

::
:::

:::step{title="Stuck? Quick fixes"}
| Problem                                         | Try this                                                                                                                     |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| The ghost doesn’t appear on the other micro:bit | Make sure **both** micro:bits have the code, and that both use **group 23**. Keep them close together.                       |
| Shaking doesn’t send a ghost                    | Check that the second `if` block lines up with the `if incoming:` block, and sits inside the `while True:` block.            |
| The Flash button doesn’t work                   | Select **Connect** first, choose the right micro:bit, then try **Flash** again. Use a data USB cable, not a charge-only one. |
| There’s an error message in red                 | Check your capital letters: `Image.GHOST` and `radio.send("GHOST")`. Make sure every word is in quotation marks.             |
| Another pair’s ghost appears on your micro:bit  | Give each pair a different radio group, such as 23 for one pair and 24 for another.                                          |

::callout{icon="🐛" color="green"}
Don’t worry if it doesn’t work first time. That’s how coding works! Check one block at a time and compare it with the pictures.
::
:::

::::