# Number Base Converter

## Overview
An interactive web-based tool for converting numbers between Decimal, Binary, Octal, and Hexadecimal - the four number systems most commonly used in digital electronics and VLSI design (binary for logic states, hex for compact register/memory addressing). Type into any one field and the other three update instantly.

## Live Demo
Try it here: https://khajeenusrath007-dev.github.io/NumberConverter/
(Link active once GitHub Pages is enabled on this repo)

## How It Works
Each input field has a live 'input' event listener. Whenever the user types, the value is parsed using JavaScript's parseInt() with the appropriate base (2, 8, 10, or 16), converted to a decimal number internally, then re-formatted into the other three bases using toString(base). Invalid characters for a given base are caught and shown as an error message.

## Features
- Real-time, bidirectional conversion between all 4 bases
- Input validation with clear error messaging
- Dark, terminal-inspired UI matching a hardware/electronics aesthetic

## Files
- index.html - complete single-file application (HTML, CSS, and JavaScript)
- converter_screenshot.png - screenshot of the tool in use

## How to Run
Open index.html directly in any browser, or visit the live demo link above.

## Tools Used
- HTML5, CSS3, vanilla JavaScript (no frameworks or libraries)
