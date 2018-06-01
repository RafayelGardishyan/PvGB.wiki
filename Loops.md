Net zoals in vele andere programmeertalen heb je in Python 2 soorten loops. De While loop en de For loop. Ze zijn net zo makkelijk als de if/elif/else statements.
### While loop
Hier is een voorbeeld met uitleg:
```python
x = 0
while x <= 10:
    print("X is gelijk aan " + str(x) + " en kleiner dan 11")
    x = x + 1
```
Wat dit programma doet is waarschijnlijk makkelijk te raden. Het print 10 keer “X is gelijk aan (waarde van x) en kleiner dan 11” en na elke herhaling maakt het x groter met 1.
Dit is het while loop.
### For loop
Er is ook een for loop. Bij een for loop krijg je een variabele die elke herhaling veranderd. Hier is hetzelfde programma als hierboven maar dan met een for loop:
```python
for x in range(11):
    print("X is gelijk aan" + str(x) + " en kleiner dan 11")
```

(Opdracht: Opdracht 2)
(Tip: Tip 1)