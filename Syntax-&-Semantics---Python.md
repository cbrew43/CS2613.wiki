## Some writing tips for Python

1. When working on inheritance, the proper syntax follows this paradigm:
> *Define the parent
> *Add functions of the parent
> *Override the outcome of the Parent Classes by defining a child with the parent as the object.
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
---
Now this function will have the ability to get the name regardless of parent or child, but given the child definition was called, it will apply a discount on the price of rent.

See my journal entry on "Invoking functions" to see how this can be used. **Insert Link!**

[Useful Resource](https://www.geeksforgeeks.org/inheritance-in-python/)