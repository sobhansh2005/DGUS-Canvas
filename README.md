# 🎮 VP Juggler – Async HMI Playground

### *We move numbers. Smoothly. Without blocking. Without delay().*

---

## 📖 The Story Behind This Project

> We are two friends.  
> One of us built a bridge. The other learned to dance on it.

This repository is our first collaborative HMI project. It does something simple but powerful: **it moves numbers around a DGUS screen using VP (Variable Pointers)** — without blocking the microcontroller, without `delay()`, and without headaches.

Normally, when you work with DWIN DGUS displays, the examples you find online are full of `delay()`-based logic. They work… until you add sensors, WiFi, motors, or anything else that needs real-time attention. Then everything breaks.

That's why my friend built **[DGUS-Async-Arduino](https://github.com/masihch/DGUS-Async-Arduino)** — a non-blocking, queue-based, callback-friendly library for DGUS displays. And this project is our playground to test it, learn it, and show it off.

---

## 🧠 What Does This Project Actually Do?

| Feature | Description |
|---------|-------------|
| **VP Value Transfer** | Reads a number from one VP address and writes it to another |
| **Async Communication** | Uses DGUS-Async to send/receive commands without blocking |
| **Page Tracking** | Knows which DGUS page is active and reacts accordingly |
| **Animation Helper** | Smoothly transitions numbers (just for fun) |
| **Serial Reliability** | Queued commands mean no dropped packets |

> In simple terms: you touch a button on the DGUS screen → a number jumps from one place to another → the microcontroller never freezes. Magic? No. Just good library design.

---

## 🧱 Built With

| Tool / Library | Role |
|----------------|------|
| **DGUS-Async-Arduino** | The heart of this project — async communication with DGUS displays |
| **DWIN DGUS Tool** | UI design (buttons, variable addresses, display pages) |
| **Arduino / ESP32** | Microcontroller that talks to the display |
| **UART (115200)** | The language they speak |

---

## 🙏 Special Thanks & Library Credit

This project would not exist without the work of my friend and collaborator, who built:

### 🔗 [DGUS-Async-Arduino by masihch](https://github.com/masihch/DGUS-Async-Arduino)

An **async, non-blocking, queue-based** Arduino library for DWIN DGUS displays.  
It supports:

- ✅ Non-blocking command queues  
- ✅ Callbacks for variable reads & page changes  
- ✅ Animation helpers  
- ✅ Clean, modern API  

> We used this library to handle all DGUS communication in this project. Every VP read, every VP write, every page transition — it goes through `DGUS-Async`. It's the engine under the hood.

**Please visit the library repository:**  
👉 [https://github.com/masihch/DGUS-Async-Arduino](https://github.com/masihch/DGUS-Async-Arduino)

---

## 🎯 What We Learned

- How to define **Variable Pointers (VP)** in DGUS Tool
- How to read/write values from/to those addresses using `DGUS-Async`
- How to keep the main loop **responsive** even while the display is talking
- That **friendship + open source** = the best way to learn embedded systems

---

## 🚀 Getting Started

### 1. Install the Library

Download or clone the library from:  
[https://github.com/masihch/DGUS-Async-Arduino](https://github.com/masihch/DGUS-Async-Arduino)

Then add it to your Arduino IDE:

## 📞 Support & Contact

Got questions? Stuck somewhere? Or just want to say hi?

Feel free to reach out to me on Instagram. I'm happy to help, chat about HMI, or just geek out over embedded systems.

**📱 Instagram:** [@sobhansh_2005](https://instagram.com/sobhansh_2005)

> I may not have all the answers, but I'll try my best to help — or at least point you in the right direction. Don't be shy!