---
title: "How Much Does One Character Weigh? Text Encoding and Homoglyph Attacks" 
tags: [UTF-8, bytes, character encoding, homoglyph attacks, ASCII]
---

# How Much Does One Character Weigh? Text Encoding and Homoglyph Attacks

## Introduction

When typing on a computer keyboard, it is natural to view letters, numbers, and emojis as light, abstract symbols on a display screen. However, every character stored on a device possesses a specific physical weight measured in digital storage, specifically bytes. Understanding how computers represent text and allocate memory for different characters is a foundational concept in computer science and digital systems. While simple English text requires minimal space, international characters, accent marks, and emojis require significantly more data. Beyond memory allocation, text encoding mechanics directly impact web security, creating vulnerabilities known as homoglyp attacks. Homoglyph Attacks occur when threat actor register domains, craft email addresses, or design phishing pages using characters from different alphabets or scripts that visually resemble legitimate ones. 

The core topic of this post is text character encoding, specifically focusing on how systems transitioned from early standard systems like ASCII to modern standards like the UTF-8 standard, memory allocation across different character sets, and how visually identical characters can be exploited to deceive users online. This topic matters because character encoding is the underlying framework for all digital communication, data storage, and web navigation. As the internet becomes increasingly global and multilingual, systems must handle diverse character sets without sacrificing efficiency or security.

This blog post will answer three main questions:
1. How does a computer convert human-readable text into binary bytes using encoding standards like ASCII and UTF-8?
2. Why do different characters consume different amounts of memory?
3. How do cybercriminals exploit look-alike characters (homoglyphs) to execute deceptive domain spoofing attacks, and how can these attacks be identified?

## Experiment and Exploration: Byte Sizes and Homoglyphs

To explore how characters are stored and how look-alike characters can deceive users, I inspected sample characters and domain examples in my browser and text editor using UTF-8 encoding. I checked standard ASCII characters, accented or non-Latin characters, emojis, and look-alike characters (homoglyphs) that resemble standard Latin letters.

|Example / Character | Type / Script | UTF-8 Bytes | What I Noticed | 
| :--- | :--- | :--- | :---
| `A` | Basic Latin (ASCII) | 1 Byte | Uses a single byte, matching standard ASCII encoding. |
| `é` | Latin Extended | 2 Bytes | Requires an extra byte beyond basic ASCII because it is outside the 0-127 range. |
| `a` (Cyrillic Small Letter A) | Cyrillic | 2 bytes | Looks nearly identical to Latin `a` in many fonts, but has a different code point and byte sequence. |
| `🔒` | Emoji | 4 bytes | Takes four bytes in UTF-8, much larger than standard text characters. | 

### Why the Results Came Out This Way 

UTF-8 is a variable-length encoding: common ASCII characters fit in **1 byte** so English text stays compact, while characters outside ASCII **2 to 4 bytes** depending on their Unicode code point. The main pattern with homoglyphs is that visual appearance in a font does not mean the underlying data is the same. An attacker can swap in a look-alike character from another script, such as a Cyrillic letters that looks like a Latin letter, so a link or name looks familiar to a human reader while actually representing a different character to the computer. Since computers rely on numerical code points rather than visual shapes , look-alike domains can be detected by inspecting the underlying encoding behind the text. Modern web browsers and security tools convert internationalized domain names into Punycode (which begins with `xn--`) and flag mixed scripts, such as combining Cyrillic and Latin characters in the same web address, so users can spot suspicious links before entering sensitive information. 
## References 
1. Dhingra, S. (2026, July 28). Same look, different code: The technical reality behind homoglyph attacks. Kratikal Blogs. https://kratikal.com/blog/same-look-different-code-homoglyph-attacks/
2. Khalil, M. (2025, November). What is a homoglyph attack? Unicode spoofing in 2026. DeepStrike. https://deepstrike.io/blog/what-is-a-homoglyph-attack
3. Invicti. (n.d.). HTTP spoofing (IDN homograph attacks). Invicti Learn. Retrieved November 8, 2026, from https://www.invicti.com/learn/mitm-https-spoofing-idn-homograph-attack
4. Node.js. (n.d.). Punycode. Node.Js V26.14.0 Documentation. Retrieved December 6, 2026, from https://nodejs.org/api/punycode.html
5. UTF-8 and Unicode standards. (2024). Utf8.Com. https://www.utf8.com/
6. Homoglyph - fontfabricTM. (2026, September 15). FontfabricTM. https://www.fontfabric.com/typography-terms/homoglyph/
