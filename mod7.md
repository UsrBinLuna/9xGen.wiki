# The `mod7` Algo Inner Workings
`mod7` is a really simple algorithm used by Windows 95, NT 4.0 and Office 97 to verify keys used on the software.

## 10-Key mod7
This is the most basic form of the mod7 algorithm.

The keys are formatted as `XXX-YYYYYYY`.

XXX represents a random 3-digit number from 000 to 999, excluding 333, 444, 555, 666, 777, 888 and 999.

YYYYYYY represents a 7-digit randomly generated number. The sum of all its digits must be divisible by 7 with no remainder or decimal point.

## 11-Key mod7
This form of the mod7 algorithm is used exclusively for Office 97 CD Keys.

The keys are formatted as `XXXX-YYYYYYY`.

XXXX represents a random 4-digit number from 0001 to 9991. It's last digit **must** be the 3rd digit + 1 or 2 (in this repo I exclusively add 1). If it overflows (`>=10`), the 4th digit is 0 or 1 depending on if its 10 or 11.

YYYYYY is the same as in the 10-digit mod7 algorithm.

## OEM mod7
This is the most complex algorithm by far. Used only for NT 4.0 and Windows 95 OEM keys.

The keys are formatted as `AAABB-OEM-XXXXXXX-YYYYY`.

AAA represents a 3-digit number between 001 and 366. This is the day it was registered, and neither W95 or NT 4.0 check if the year is leap to verify 366.

BB represents a 2-digit number, which is the year. In the case of Windows 95, it can be from 95 to 02 (or 03 in NT4.0, but this repo uses 02).

XXXXXXX represents a 7-digit number, of which its sum must be equal to a number divisible by 7. The first digit must be 0, so its 0XXXXXX.

YYYYY represents a randomly generated 5-digit number. It can be anything and is not checked.


***
###### _As always, all credit is due to [Daniel Gurney](https://gurney.dev/posts/mod7/) for their amazing post on the mod7 algorithm._