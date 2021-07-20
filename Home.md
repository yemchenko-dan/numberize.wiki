Welcome to the numberize wiki!
# How to install it?

```pip install numberize```

# How to use it?

In the current version there's only one function available.
```
from numberize import numberizer

print(
    numberizer.replace_numerals_with_numbers(
        """
        "сто" - очень простое слово. пятьсот девяносто два миллиона долларов.
        девять-восемь, тридцати шести и пяти  
        """
    )
)

Output:
>>> "100" - очень простое слово. 592000000 долларов.
        9-8, 36 и 5 
```
It's that simple