## Switch case
```swift
switch myVariable {
    case 1:
    print.Serial("One")
    break
    case 2:
    print.Serial("Two")
    break
    default:
    print.Serial("Unknown")
    break
    }
```
## Switch case с множеством значений
```swift
switch myVariable {
    case 1, 2, 3:
    print.Serial("One, Two or Three")
    break
    default:
    print.Serial("Unknown")
    break
```
## Switch case с диапазоном значений
```swift
switch myVariable {
case 1...3:
print.Serial("One, Two or Three")
break
default:
print.Serial("Unknown")
break
```
## Switch case с шаблоном
```python
switch myVariable {
    case let x where x > 10:
        print.Serial("Greater than 10")
        break
    default:
    print.Serial("Unknown")
    break
```
## Switch case с шаблоном и диапазоном
```swift
switch myVariable {
    case let x where x > 10 && x < 20:
    print.Serial("Between 10 and 20")
    break
```
## Switch case с шаблоном и множеством значений
```swift
switch myVariable {
    case let x where x == 1 || x == 2:
    print.Serial("One or Two")
    break
```
## Switch case с шаблоном, диапазоном и множеством значений
```swift
switch myVariable {
    case let x where x == 1 || x == 2 || x > 10 &&
    x < 20:
    print.Serial("One, Two or Between 10 and 20")
    break
```
## Switch case с шаблоном, диапазоном, множеством значений
```swift
switch myVariable {
    case let x where x == 1 || x == 2 || x > 10 &&
    x < 20 || x == 5:
    print.Serial("One, Two, Between 10 and 20 or Five")
    break
```