Welcome to the comp-phys wiki!

We made this nice function.


```python
def lucky7(test_number):
  """ check if the input number is equal to 7 (and between 1 and 10)  """
  if (test_number > 10):
    print("your value is too high, must be between 1 and 10")
    return 99
  # if number is less than 1, then reject input
  elif (test_number < 1):
    print("your value is too low, must be between 1 and 10")
    return -99
  # if the user enters 7, print "lucky guess"
  elif (test_number == 7):
    print("lucky guess!")
    return 1
  # for all other numbers, print "not correct - better luck next time!"
  else:
    print("not correct - better luck next time!")
    return 0
```