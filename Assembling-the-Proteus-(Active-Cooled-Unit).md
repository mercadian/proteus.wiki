# Assembling the Proteus (Active-Cooled Unit)

This guide will walk you through the complete process of assembling a Proteus active-cooled unit from the raw parts.

Users who ordered the **active-cooled conversion kit** should follow this guide. Users who ordered a regular **active-cooled unit** won't need to follow these steps because the unit comes fully-assembled, but they may find it useful if they ever need to disassemble it to perform maintenance.


## List of Parts

Below is an image that shows the list of parts for a Proteus active-cooled unit:

[[/images/active/exploded-view.jpg]]

*Note that this picture doesn't include the included Ethernet cable or the optional Wi-Fi card and its antenna, though assembly instructions and pictures for the Wi-Fi card and antenna are included in the instructions below.* 

The screws included are as follows:

- 1x M2 x 4mm hex head for securing the SSD
- 1x M2 x 4mm hex head for securing the Wi-Fi card (optional)
- 8x M3 x 8mm hex head for securing the fan mount to the Rock, and the Rock to the Case Bottom
- 4x M3 x 25mm hex head for securing the fan to the fan mount (already assembled)


## Required Tools

To assemble the Proteus you will need the following tools:

- A 1.5mm (or 1/16") hex wrench / screwdriver bit for the M2 screws
- A 2mm (or 5/64") hex wrench / screwdriver bit for the M3 screws
- (Recommended) a pair of gloves to prevent fingerprints
- (Recommended) a pair of tweezers to help remove the protective film from the heatsinks


## Step 1: Add Heatsinks

Begin by peeling the blue film off the back of the CPU heatsink to reveal its adhesive thermal pad:

[[/images/active/cpu-heatsink-peel.jpg]]

**Carefully** place the heatsink onto the CPU, following these guidelines:
- Place it so **the fins are horizontal** to allow for proper airflow.
- Align the **top edge** of the heatsink with the **top edge** of the CPU so the fan mount screws have some clearance.
- Push the heatsink down firmly to ensure it's well-adhered to the CPU.

These pictures show proper installation:

[[/images/active/cpu-heatsink-top.jpg]]

[[/images/active/cpu-heatsink-side.jpg]]

Next, add the RAM heatsinks to the RAM chips, the power heatsink to the power converter chip, and the Ethernet heatsink to the Ethernet controller chip.
The RAM heatsinks are elongated rectangles.
The latter two are square and interchangeable with each other.

Position the fins on the power converter and Ethernet heatsinks horizontally; they should be the same orientation as the CPU heatsink to allow for maximum airflow:

[[/images/active/heatsinks.jpg]]

As with the CPU heatsink, press firmly on each one to ensure proper adhesion.


## Step 2: Attach the Fan Mount

Place the fan mount over the CPU, ensuring the fan's cable is coming from the **bottom left corner**:

[[/images/active/fan-mount-alignment.jpg]]

Flip the Rock over and fasten the fan mount to the board using four of the M3x8mm screws:

[[/images/active/fan-mount-screws.jpg]]


## Step 3: Attach and Mount the SSD Heatsink

Remove **one side** of the the transparent film from one of the SSD heatsink's thermal pads:

[[/images/active/ssd-heatsink-film.jpg]]

Place it in the middle of the steel heatsink container. Put the side you removed the film from face down, and **firmly press it** to ensure it's well-attached to the steel:

[[/images/active/ssd-heatsink-1.jpg]]

Remove the film from the **top side** of the pad now, and carefully place the SSD onto the pad so the **bottom of the SSD** (the side without the label) is facing the thermal pad. Align it so the lip of the SSD's m.2 connector side aligns with the edge of the steel container:

[[/images/active/ssd-heatsink-2.jpg]]

Looking on the bottom, both the m.2 connector and the mounting hole should be **fully exposed** and not hidden behind the steel container:

[[/images/active/ssd-heatsink-3.jpg]]

Once you are happy with its position, **firmly press it** down into the thermal pad to ensure a good connection.

Next, remove **one side** of the transparent film from the remaining thermal pad and place it on top of the SSD:

[[/images/active/ssd-heatsink-4.jpg]]

**Firmly press** on the thermal pad to couple it to the SSD's flash modules and label.

Now, remove the film from the **top side** of the pad.

Place the SSD heatsink onto the pad, tilted to one side like this:

[[/images/active/ssd-heatsink-5.jpg]]

Gently press on the heatsink and rock it up and down so that it pushes in-between the clamping jaws of the steel container:

[[/images/active/ssd-heatsink-6.jpg]]

Once in this position, **firmply press it** down to sandwich the SSD between the steel container and the heatsink as tightly as possible:

[[/images/active/ssd-heatsink-7.jpg]]

Finally, connect the SSD to the underside of the Rock in its m.2 slot, and screw an M2x4mm screw into the mounting hole:

[[/images/active/ssd-heatsink-mounted.jpg]]

Rock the SSD back and forth to ensure the mount is secure and it won't fall out.


## Step 4: Attach the RTC Battery

Connect the RTC battery plug into the RTC battery header on the left side of the Rock:

[[/images/active/rtc-battery.jpg]]

Don't worry about getting the cable polarity right; the connector is keyed, so there's only one way it will actually fit into the plug.

If you like, you can use some electrical tape to fasten the battery to the underside of the Rock but this isn't strictly necessary.


## Step 5: Attach the Front Panel Cable to the GPIO Pins

**This step is a bit tricky, so take your time and ensure you've done it correctly before proceeding!**

The front panel cable has four connectors which are color-coded: **red, black, green, and yellow**. The side with the **longer cable ends** is the side that will plug into the Rock's GPIO pins:

[[/images/active/fp-cable-connectors.jpg]]

Each connector will connect to a pin that has **the same color as the connector**. They are as follows:

- The **green** connector (activity LED) will connect to the **green** pin which is on the **top row, second from the right**.
- The **yellow** connector (+3.3v) will connect to the **yellow** pin which is on the **top row, first from the right**.
- The **black** connector (ground) will connect to the **black** pin which is on the **bottom row, third from the right**.
- The **red** connector (+5v) will connect to the **red** pin which is on the **bottom row, second from the right**.

The correct connections are shown here:

[[/images/active/fp-cable-pins.jpg]]

When inserting a connector into the corresponding pin, follow these guidelines:

- Ensure the connector is pushed **all the way down** so it is flush with the black plastic base of the pin.
- The **metal opening** in the connector should be faced towards the **outside, away from the pins**.

This is what a correct connection should look like:

[[/images/active/fp-cable-pin-in.jpg]]

When all four connectors have been inserted onto the pins, they should look like this:

[[/images/active/fp-cable-all-in.jpg]]


## Step 6 (Optional): Attach the Wi-Fi Card and Antenna