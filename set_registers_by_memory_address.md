## Where did `PORTB` and `DDRB` come from?
Arduino (via AVR-GCC header files) has hidden definitions that map readable names like `PORTB` and `DDRB` directly to specific memory addresses.

<img src="images/screenshot1.png" alt="Data Memory Map ATmega328/P" width="300" />

Instead of using Arduino's built-in names, we can create our own pointer to memory:

<img src="images/screenshot3.png" alt="Register diagram 1" width="300" />
<img src="images/screenshot4.png" alt="Register diagram 2" width="300" />
<img src="images/screenshot5.png" alt="Register diagram 3" width="300" />

To turn pin 13 ON, we need to set the register at memory address `0x25` (`PORTB`) to `32`.  
How do we write that in code?

### Warning: Boring stuff! (Pointer refresher)

1. **Create a pointer to a variable's memory address:**
```cpp
int sam = 45;
int* pointerToSam = &sam;
```

2. **Use the pointer to change the value at that address:**
```cpp
int sam = 45;
int* pointerToSam = &sam;

*pointerToSam = 33; // Dereference and set.
```

---

### Step-by-Step: Writing Directly to Address `0x25`
**Goal:** Set memory address `0x25` (`PORTB`) to a value of `32`.

1. **Point directly to address `0x25` (requires typecasting in C++):**
```cpp
byte* portBRegister = (byte*) 0x25;
*portBRegister = 32;
```

2. **Add `volatile` so the compiler doesn't optimize it away:**
```cpp
volatile byte* portBRegister = (volatile byte*) 0x25;
*portBRegister = 32;
```

3. **Full blink test using our pointer:**
```cpp
void setup() {
    DDRB = 32;
}

void loop() {
    volatile byte* sam = (volatile byte*) 0x25;
    *sam = 32;
    for (long i = 0; i < 1000000; i++) { *sam = 32; }
    *sam = 0;
    for (long i = 0; i < 1000000; i++) { *sam = 0; }
}
```

4. **Do it in a single line without creating a pointer variable:**
```cpp
*( (volatile byte*) 0x25 ) = 32;
```

5. **Full blink test using the one-liner:**
```cpp
void setup() {
    DDRB = 32;
}

void loop() {
    *( (volatile byte*) 0x25 ) = 32;
    for (long i = 0; i < 1000000; i++) { *( (volatile byte*) 0x25 ) = 32; }

    *( (volatile byte*) 0x25 ) = 0;
    for (long i = 0; i < 1000000; i++) { *( (volatile byte*) 0x25 ) = 0; }
}
```

6. **Use `#define` to give that ugly one-liner a clean name (just like Arduino does!):**
```cpp
#define SAMB *( (volatile byte*) 0x25 )

void setup() {
    DDRB = 32;
}

void loop() {
    SAMB = 32;
    for (long i = 0; i < 1000000; i++) { SAMB = 32; }
    SAMB = 0;
    for (long i = 0; i < 1000000; i++) { SAMB = 0; }
}
```

7. **Define both `PORTB` (`0x25`) and `DDRB` (`0x24`) ourselves—zero Arduino register names needed:**
```cpp
#define SAMB    *( (volatile byte*) 0x25 )
#define SAMDIRB *( (volatile byte*) 0x24 )

void setup() {
    SAMDIRB = 32;
}

void loop() {
    SAMB = 32;
    for (long i = 0; i < 1000000; i++) { SAMB = 32; }
    SAMB = 0;
    for (long i = 0; i < 1000000; i++) { SAMB = 0; }
}
```
