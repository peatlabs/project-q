# Serial cables and adapters for the QS and QSR

Every QS keyboard and the QSR rack have a round **serial port** on the back. It carries exactly the same MIDI data as the MIDI jacks, sysex included, so a computer can play, edit and back up the keyboard with no MIDI interface at all. All you need is a USB serial adapter and the right cable.

> **Coming in the next beta:** serial connections in QEngine and QForge, with built-in drivers for the **Keyspan USA-28XG** and the **Belkin F5U103**. macOS has had no drivers for these two for years, so QEngine will drive them itself. FTDI adapters use the driver macOS already has.

This page tells you what to buy, or how to make it.

![Three ways to connect: Keyspan, Belkin or FTDI adapter, each to the QS serial port](images/setups.svg)

## Choose an adapter

| Adapter | Cable you need | Keyboard's I/O setting | Tested |
|---|---|---|---|
| **Keyspan USA-28XG** (two round ports) | Crossed mini-DIN-8 cable | **PC 31.25K** | Yes, on a QSR, either port |
| **Belkin F5U103** (one round and one 9-pin port) | Crossed mini-DIN-8 cable, in the **round** port | **PC 38.4K** (this adapter can't run at 31,250) | Yes, on a QSR |
| **FTDI FT232R** USB to RS-232 (DB9 plug) | A home-made DB9 to mini-DIN-8 cable | **PC 31.25K** | Yes, on a QS and a QSR |

The Keyspan and the Belkin are long discontinued but easy to find used. Several older Keyspan and Belkin models look alike, so check the model number on the label: these two are the ones tested. FTDI adapters are still sold new. Make sure it says **FTDI** and **RS-232**, not "TTL". A TTL adapter can't drive the QS's port.

Got a different adapter? [Open an issue](https://github.com/peatlabs/project-q/issues) with its make, model and, if you can, its USB vendor and product ID (System Information › USB). We'll add drivers for more adapters over time.

## Set up the keyboard

- **QS6, QS7, QS8 (and their .1 versions):** set the rear **PC / MAC** switch to **PC**. Then go to **Global** page 15 (I/O) and pick the setting from the table above.
- **QSR:** go to **Global** page 11 (I/O Mode) and pick the setting from the table above.
- While serial is on, the MIDI jacks are off. **Set it back to MIDI** when you're done. Alesis notes that a QS left in serial mode with no computer attached can behave erratically.
- Don't use the **MAC** setting with these adapters. That mode was made for the serial ports on old Macs, which took a timing clock from the keyboard.

## The pins

The keyboard, the Keyspan and the Belkin's round port all use the same 8-pin mini-DIN socket that old Macs had.

![Mini-DIN-8 pin numbers, socket and plug views, with the signal on each pin](images/mini-din-8-pins.svg)

## Buying the cable (Keyspan and Belkin)

You need a **mini-DIN-8 male to mini-DIN-8 male cable that is crossed** (also called "null-modem"). Apple's own version is the **System Peripheral-8 Cable, part M0187**, which came with Macs of the late 1980s for the ImageWriter II printer and the Apple Personal Modem. This is the cable the QS manuals mean when they say "any standard Mac DIN-8 cable".

![Crossed mini-DIN-8 cable: 1 to 2, 2 to 1, 3 to 5, 5 to 3, 6 to 8, 8 to 6, 4 and 7 straight](images/crossed-cable.svg)

**What to look for when buying.** Many listings, including ones called "ImageWriter II printer cable" or "Mac printer cable", don't say how they're wired. Treat those as unknown: they may be straight. In order of safety:

1. A cable whose listing says **crossed** or **null-modem**, or shows the pinout (pin 3 to pin 5).
2. An original Apple **System Peripheral-8 cable (M0187, part 590-0552)**, identified by its part number.
3. Anything else only if you're ready to check it with a meter when it arrives, and to rewire it if it's straight (see below).

If a listing doesn't say, ask the seller to check pin 3 to pin 5 before you buy.

**Check a cable before you rely on it.** Sellers don't always say how a cable is wired, and some sell straight ones. With a multimeter on continuity, touch pin 3 at one end:

- It beeps on **pin 5** at the other end: the cable is crossed. Good.
- It beeps on **pin 3**: the cable is straight and won't work. See below.

### Fixing a straight cable

A straight cable can be turned into a crossed one. Cut it in the middle. On each half, use the meter to find which wire reaches which pin; colours vary between makers, so don't go by colour. Then join the wires like this:

![Fixing a straight cable: join A1 to B2, A2 to B1, A3 to B5, A4 to B4, A5 to B3, A6 to B8, A8 to B6](images/fix-straight-cable.svg)

| Wire from plug A, pin | Joins wire from plug B, pin |
|---|---|
| 1 | 2 |
| 2 | 1 |
| 3 | 5 |
| 4 | 4 |
| 5 | 3 |
| 6 | 8 |
| 7 | 7 (optional) |
| 8 | 6 |

Twist the joints and test the cable with the keyboard first. Then solder each joint, cover each one with heat-shrink tubing, and put a larger piece over the whole bundle.

## Making the FTDI cable

There's no ready-made cable for this one, but it's five wires. You need:

- A **USB to RS-232 DB9 adapter with an FTDI FT232R chip** (DB9 male plug).
- An old **Mac serial cable** with a mini-DIN-8 plug, or any mini-DIN-8 male plug with wire.

Two moulded DB9 plugs can't be screwed together, so don't try to chain a DB9 adapter to a separate DB9 cable. Join the wires directly instead.

![DB9 male plug pin numbers, with pins 2, 3, 5, 7 and 8 marked](images/db9-pins.svg)

![FTDI cable wiring: DB9 2 to mini-DIN 3, DB9 3 to mini-DIN 5, DB9 5 to mini-DIN 4, DB9 7 to mini-DIN 2, DB9 8 to mini-DIN 1](images/ftdi-cable.svg)

| DB9 pin (adapter) | Signal | Mini-DIN-8 pin (QS) |
|---|---|---|
| 2 | Data in (RXD) | 3 (TXD, data out) |
| 3 | Data out (TXD) | 5 (RXD, data in) |
| 5 | Ground | 4 |
| 7 | Handshake out (RTS) | 2 (Return) |
| 8 | Handshake in (CTS) | 1 (HSKO) |

All other wires, on both sides, stay unconnected. Insulate each one separately.

1. **Map the wires before you cut.** On many adapters the electronics sit inside the fat DB9 plug, and cutting the plug off destroys the adapter. Look inside the hood first. If the chip is in the plug, cut the cable on the **other** side of it, or use an adapter that has the electronics in the USB end.
2. With the meter on continuity, write down which wire colour reaches DB9 pins 2, 3, 5, 7 and 8, and which reaches mini-DIN pins 1 to 5.
3. Twist the five joints, plug everything in, set the keyboard to **PC 31.25K**, and test. Then solder, heat-shrink each joint, and add a larger sleeve over the bundle for strain relief.
4. Plug the adapter straight into the Mac, not through a hub, and keep the cable reasonably short.

The keyboard only talks when the computer raises its handshake line (pin 2, "Return"). QEngine will do that for you. That's why the RTS and CTS wires matter: a cable with only data and ground won't work.

## Is serial faster than MIDI?

Only a little, and only at 38,400. Old forum posts say serial loads take half the time. Our measurements don't support that.

We read the same 128 KB card sector from a QSR both ways (December 2026):

| Route | Speed | Time |
|---|---|---|
| MIDI (a USB MIDI interface) | 31,250 baud | 50.1 s |
| Serial (Belkin F5U103) | 38,400 baud | 41.4 s |

Both reads returned exactly the same data. Serial was about 18% faster, which is simply the higher speed: 31,250 ÷ 38,400 is 0.81. At **PC 31.25K** (the Keyspan, or an FTDI cable at that setting), serial runs at MIDI's own speed and is no faster.

Writing a card gains even less, because the card's own erase and programming time is the same either way. Serial's real advantage is that you don't need a MIDI interface.

## Sources

- QS7.1/QS8.1 and QS8 manuals (direct computer link, Global I/O) and the QS service manual (serial port tables).
- Apple's Macintosh technotes on the mini-DIN-8 serial port and the System Peripheral-8 cable.
- Measurements and tests on a QSR and a QS, December 2026.
