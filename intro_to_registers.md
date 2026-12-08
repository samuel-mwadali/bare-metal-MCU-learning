# Introduction to registers 
* Learn to appreciate Arduino
* Branch out to other microcontrollers

## Memory section

### Data memory (SRAM)
<img src="images/screenshot1.png" alt="Data Memory Map with 2048 byte internal data SRAM" width="300" />

### Program memory (Flash)
<img src="images/screenshot2.png" alt="Program Memory Map ATmega328/P" width="300" />

## Registers
<img src="images/screenshot3.png" alt="Register diagram 1" width="300" />
<img src="images/screenshot4.png" alt="Register diagram 2" width="300" />
<img src="images/screenshot5.png" alt="Register diagram 3" width="300" />

## Arduino pinout
<img src="images/screenshot12.png" alt="Arduino pinout diagram 1" width="300" />
<img src="images/screenshot13.png" alt="Arduino pinout diagram 2" width="300" />

### Blink using `pinMode()` and `PORTB`
```cpp
void setup() {
    // initialize digital pin LED_BUILTIN as an output
    pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
    PORTB = 32; // Sets PB5 (Digital Pin 13) HIGH
    delay(1000);
    PORTB = 0;  // Sets PB5 LOW
    delay(1000);
}
```

### Blink using direct registers (`DDRB` and `PORTB`)
```cpp
void setup() {
    // Set PB5 (Digital Pin 13) as OUTPUT using Data Direction Register B
    DDRB = 32; // 0b00100000
}

void loop() {
    PORTB = 32;
    delay(1000);
    PORTB = 0;
    delay(1000);
}
```

### Speed comparison: Registers vs. `digitalWrite()`
The register code below is much faster:
```cpp
void loop() {
    PORTB = 32;
    PORTB = 0;
}
```
Than the standard Arduino function below:
```cpp
void loop() {
    digitalWrite(13, HIGH);
    digitalWrite(13, LOW);
}
```

### Delay
```cpp
void setup() {
    // Set PB5 (Digital Pin 13) as OUTPUT using Data Direction Register B
    DDRB = 32; // 0b00100000
}

void loop() {
    PORTB = 32;
    for (long i = 0; i < 1000000; i++) {}
    PORTB = 0;
    for (long i = 0; i < 1000000; i++) {}
}
```
**Why this code does not work:**  
Arduino's compiler is too smart. It sees that this empty loop does nothing, so it optimizes it away to save speed. We need to trick the compiler into thinking we are doing something it cannot ignore.

---

### Let's trick the compiler
For now, repeating the register assignment inside the loop is enough to trick the compiler into keeping our dummy delay loop. Because `PORTB` is a hardware register (marked `volatile` under the hood), the compiler is afraid to optimize it away since external hardware could depend on it.

```cpp
void setup() {
    // Set PB5 (Digital Pin 13) as OUTPUT using Data Direction Register B
    DDRB = 32; // 0b00100000
}

void loop() {
    PORTB = 32;
    for (long i = 0; i < 1000000; i++) { PORTB = 32; }
    PORTB = 0;
    for (long i = 0; i < 1000000; i++) { PORTB = 0; }
}
```