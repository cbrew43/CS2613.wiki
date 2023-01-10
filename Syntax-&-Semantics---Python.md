## Some writing tips for Python

1. When working on inheritance, the proper syntax follows this idiom:
>* Define the parent
>* Add functions of the parent
>* Override the outcome of the Parent Classes by defining a child with the parent as the object.
```
class Parent(object):
  def __init__(self, name):
    self.name = "Bob"
  def get_name(self):
    name = self.name
    return name
  def rent(name):
    per_night = 119.00*1.15
    return per_night
class Child(Parent):
  def rent(name)
    per_night = 119.00*1.15*0.3
    return per_night
```
Now this function will have the ability to get the name regardless of parent or child, but given the child definition was called, it will apply a discount on the price of rent.
See my journal entry on "Invoking functions" to see how this can be used. **Insert Link!**

---


2. Embed parameters into strings by using the formatter f string literals.
>This will enable you to add in variables to your string without having to break up the literal as so:
```
HeadHall = [["Engineering", "Choice 1"], ["CS", "Choice 2"]]
for i, package in enumerate(p_choices):
    print(f"{i}: {HeadHall[0]} is {HeadHall[1]}")
```
The output of the above would be:
```
0: CS is Choice 1
1: Engineering is Choice 2
```
* [_Inheritance_](https://www.geeksforgeeks.org/inheritance-in-python/)
* [_Formatting Strings_](https://stackoverflow.com/questions/58233423/what-does-f-mean-before-a-string-in-python)