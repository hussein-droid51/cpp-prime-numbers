# Listing prime numbers

A C++ trial division exercise that lists prime candidates up to a user-supplied limit.

**Learning project** · C++

## Run locally

Install Visual Studio with Desktop development with C++. Download and extract the source ZIP. Create an empty C++ console project in Visual Studio. Copy les 2/proplem 2.txt into main.cpp and add #include <cmath> and #include <string> above the existing code. Press Ctrl+F5.

## Try it

Enter 10. The correct list is 2, 3, 5, 7. The current loop also reports 1 because the divisor loop never runs for that value.

## Known limitations

Reject numbers below 2 before trial division. Check input conversion and the short integer range. Testing divisors through the square root is sufficient.
