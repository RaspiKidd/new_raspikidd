---
title: "Spooky Signals: Send a Ghost by Radio"
draft: false
platform: microbit
language: makecode
level: Beginner
duration: 15 mins
kit:
    - The micro:bit MakeCode editor
    - 2 x micro:bits
    - 1 x micro USB cable
    - 2 x Battery packs for micro:bit (optional)
image: /learn/microbit/makecode/spooky-signals/SpookySignals_Cover.svg
youtube: 
pdf: /learn/microbit/makecode/spooky-signals/spooky-signals.pdf
---



::::tutorial-steps

:::step{title="Overview"}
Have you ever wondered how two gadgets can talk to each other without wires? In this project, you’ll make a ghost jump from one :g[micro:bit]{slug="micro-bit"} to another. Shake one micro:bit, and a ghost appears on the other!


::callout{icon="🎯" color="green"}
**What you'll learn**
- How two micro:bits can talk to each other using radio
- How a micro:bit knows when it has been shaken
- How to show pictures on the :g[LED matrix]{slug="led-matrix"}
- How code runs one step at a time
::
:::

:::step{title="What you'll need"}
::what-youll-need
::
:::

:::step{title="Key words"}
::key-words{terms="accelerometer,led-matrix,micro-bit,radio-group,string,pairing"}
::
:::

:::step{title="Navigating to the MakeCode Editor"}
### On a Computer
1. Open your favourite web browser. We recommend either Google Chrome or Microsoft Edge.
2. In the Address bar type [makecode.microbit.org](https://makecode.microbit.org/#).
3. Select **New Project** and give it the name **Spooky Signals**.

![The MakeCode code area](/learn/microbit/makecode/spooky-signals/CodeArea.webp)

### On a Tablet or Phone
1. Open the **micro:bit app**. If you don't have the app yet you can download it from your devices app store by searching for **micro:bit**.
2. Select **Create Code**.
3. Select **New Project** and name it **Spooky Signals**.
:::


:::step{title="Set up the Code Area"}
1. Select the `forever` block and drop it on the **bin** icon to delete it.
2. Select **Radio**, then drag an `on radio received receivedString` block into the code area.
3. Select **Input**, then drag an `on shake` block into the code area.

![Setting up the code area](/learn/microbit/makecode/spooky-signals/SS_SettingUpCodeArea.webp)
:::

:::step{title="Set the radio group"}
1. Select **Radio**, then drag a `radio set group` block into the `on start` block.
2. Change the number **1** to **30**.

![Setting the radio group to 30](/learn/microbit/makecode/spooky-signals/SS_SettingRadioGroup.webp)
:::

:::step{title="Send the Ghost when shaken"}
1. Select **Basic**, then drag a `clear screen` block into the `on shake` block.
2. Select **Radio**, then drag a `radio send string` block under the `clear screen` block.
3. Type **GHOST** into the empty box.

![Sending the ghost icon when the micro:bit is shaken](/learn/microbit/makecode/spooky-signals/SS_OnShakeCode.webp)
:::

:::step{title="Show the ghost when a message arrives"}
1. Select **Basic**, then drag a `show icon` block into the `on radio received receivedString` block.
2. Select the **heart** picture and choose the **ghost** picture.

![Displaying the ghost icon on the micro:bit](/learn/microbit/makecode/spooky-signals/SS_OnRadioReceived.webp)
:::

:::step{title="Downloading Your Code"}
### Using a Computer
1. Select the **three dots** next to **Download**.
2. Select **Connect Device**.
3. Follow the on-screen instructions to connect the micro:bit.
4. Select **BBC micro:bit xxxxx** (your micro:bit’s own name will appear here), then select **Connect**.
5. Select **Download**.

![Downloading your code](/learn/microbit/makecode/spooky-signals/DownloadingCode.webp)

### Using a tablet or phone
1. Select **Download**.
2. Press the reset button on the back of the micro:bit **3 times** to put it into pairing mode.
3. Copy the pattern shown on the micro:bit into your app.
4. Select **Pair**, then select **Pair** again on the pop-up.
5. Your code will download to the micro:bit.

> **Important:** Do this for **both** micro:bits!
:::

:::step{title="Run it and Watch"}
1. Unplug the micro:bits from the computer.
2. Plug a battery pack into each micro:bit.
3. Shake one micro:bit, then look at the other one. A ghost should appear!

**Don’t have two micro:bits?** You can test the code in the MakeCode simulator. Select the white dot next to the shake button on the simulator, then watch the ghost appear.
:::

:::step{title="Try it yourself"}
::try-it
**Challenge: Ghost Timer**

**Goal:** Make the ghost disappear after 3 seconds.

**Hint:** Add a **pause (ms)** block from the **Basic** group after the **show icon** block. Then add a **clear screen** block after it. Change the pause to **3000**, because 1,000 milliseconds is one second.

**Bonus:** Can you make the ghost appear and disappear three times in a row? Try a **repeat** block from the **Loops** group.

Once your code works, shake the micro:bit and watch the ghost vanish. Did it work first time? That’s completely normal. Coding is all about trying, testing and trying again!
::
:::

:::step{title="Stuck? Quick fixes"}

| Problem                                        | Try this                                                                                                                                                |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The ghost won’t download                       | Use a data USB cable (not a charge-only one), make sure the micro:bit is paired, and try a different USB port.                                          |
| Nothing happens on the micro:bit               | Check the code is on **both** micro:bits. Make sure the battery packs are switched on and charged. Press the reset button on the back of the micro:bit. |
| The ghost doesn’t appear                       | Check both micro:bits use radio group **30**. Move them within a metre or two of each other, and try a firmer shake.                                    |
| Another pair’s ghost appears on your micro:bit | Give each pair a different radio group, such as 30 for one pair and 31 for another.                                                                     |
| The blocks look wrong or are missing           | Refresh the browser page and check you’re in the _Spooky Signals_ project.                                                                              |

:::

::::