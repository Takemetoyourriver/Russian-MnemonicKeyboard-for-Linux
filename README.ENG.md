[English](README.ENG.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md)

# Russian Mnemonic Input Method for Linux (RU-Mnemonic for m17n)

## Project Overview

I recently switched from Windows to Linux (Ubuntu). I initially assumed most core features I was used to on Windows would already have straightforward equivalents, but in practice, familiar tools and layouts differ quite a bit — especially the Russian Mnemonic input method I am accustomed to using. The built-in and common Russian layouts in Linux differ significantly from my previous typing habits, so I created `ru-mnemonic-ms.mim` based on `m17n` to replicate the Microsoft Windows Russian Mnemonic typing experience on Linux as closely as possible.

## Environment

- Linux / Ubuntu + `ibus-m17n`

## Installation and Setup

1. First, verify that `ibus-m17n` and the `m17n` database are installed in your environment:
   ```bash
   dpkg -l | grep -E 'ibus-m17n|m17n-db' || true
   ```
   
2. Create and check whether the user-level configuration directory ~/.m17n.d exists:
   ```Bash
   mkdir -p ~/.m17n.d && ls -ld ~/.m17n.d
   ```
   
3. Place the ru-mnemonic-ms.mim file (choose one option):

    - Option 1 (for a single user): Place the .mim file in your home directory at ~/.m17n.d/ru-mnemonic-ms.mim (no sudo privileges required).
   
    - Option 2 (system-wide): Place the file in the system directory at /usr/share/m17n/ru-mnemonic-ms.mim (sudo privileges required).

4. Restart IBus so the new configuration takes effect:
   ```Bash
   ibus restart
   ```

5. Then add the input source in your system settings (in my OS environment, it appears as: Russian (ru-mnemonic-ms(m17n))).

## Key Mappings and Special Combinations

The overall key mapping was written with reference to Microsoft's official documentation:
https://learn.microsoft.com/zh-cn/globalization/keyboards/kbdrum#main

## Usage Notes

There is one difference from the Microsoft Russian Mnemonic input method: the right AltGr key. In Microsoft's official layout, after pressing [Right AltGr] + `` ` `` (VK_OEM_3) to trigger the state and releasing "Right AltGr", pressing e outputs ё, pressing Space should output ¨, and pressing `` `` `` should output `` ` ``. 
However, in the m17n (trans ...) table, "ordinary characters or multi-key sequences" refers to entering two characters/keys consecutively (for example, pressing a character once to enter a waiting state, then pressing e), rather than holding down the AltGr modifier key. 
When I tested (((G-) "e") "ё"), it did not work, and it took me a while to figure out that m17n has limited support for multi-step sequences with modifier keys. 
As a workaround, I switched to pressing the equals key twice (==) to achieve the corresponding input.

Note: In the ibus-m17n implementation of m17n, whether a combination sequence with a modifier prefix such as (((G-) "e") "ё") can continue waiting for the next key after releasing Right Alt depends on how the current m17n-lib / ibus-m17n version parses multi-key combinations.

In addition, I am practically a beginner in Russian and still at a novice stage with typing Russian. Even back when I used the Microsoft Russian Mnemonic input method on Windows, I could not find many special symbols on the keyboard and had to switch back to my familiar Chinese input method to find them, then switch back to the Microsoft Russian Mnemonic input method. If native Russian speakers are willing to offer suggestions for improvement, I would be very grateful.
