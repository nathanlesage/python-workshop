# Worksheet Python Syntax

This worksheet is intended to provide you with some easy exercises to improve your understanding of Python. Over the course of it, you will slowly build together  small little program that demonstrates some important concepts in writing Python code.

## Before You Begin

You will only need to use the Python REPL (Read-Eval-Print-Loop) for this exercise. To open it, open your terminal (on macOS or Linux) or the command prompt (Windows). In there, type `python3` (or just `python`) and press enter. You should see something similar to this:

![Example for the Python REPL in the terminal.](./assets/example_python_repl.png "Example for the Python REPL in the terminal.")

Note the three `>>>`, which indicate that you can type Python code in this line.

I expect that you will need to google most of the solutions for this worksheet, and this is fine! Writing (Python) code always involves asking the internet for how you should solve some problem you face, because you are never the first to have the issue!

Some helpful resources that can be faster than googling:

* Easy introduction to Python syntax: https://learnxinyminutes.com/python/
* Python’s built-in “standard library” (read: modules that you can use without installing anything): https://docs.python.org/3/library/index.html

> Note: Today, if you need a library to solve a problem, I will tell you which one. But in the future: Whenever you face a problem, try to see if there is a library that already solves the issue, instead of trying to re-invent the wheel! Typically, someone has already solved the issue you are facing, and instead of writing dozens of lines of code yourself, you can just use a library and a single line of code.

Have fun!

## Variable Assignment

1. Create two variables called `name` and `age` and assign them your name and age respectively.
2. Use a “format-string” to make Python print out these variables in the following format: “Hello Python, my name is Hendrik, and I am 36 years old.”

## Functions

Next, let us write a function. Write a function that takes in an age value and that returns the number of days in that amount of years. Please just assume that each year has 365 days, don’t bother with leap years and other oddities.[^1] In other words, the function should just multiply the value with 365.

As a reminder, this is how functions are defined:

```python
def my_function (my_variable):
    pass # Function body
```

Test your function by calling it with some easy numbers (such as `1` or `10`). Then, try to provide the `age` variable from earlier to it. It should print out your age, but in days.

> Note: To write a function in the Python terminal, type `def function (variable):` and then press Enter. The colon (`:`) at the end tells Python that you need to write a block of code. Python will then ask you to continue typing by giving you a line that starts with `...` instead of `>>>`. Make sure to type two spaces, followed by the code of that second line. Press enter again. Now, Python will offer you again to continue typing the function. This way you can add as many lines of code to this function as you want (always add two spaces — remember that the correct indentation is important for Python!). Once you are done, do not type anything on the line and simply hit Enter again. This way, you tell Python that you are done typing your function. Python should show you `>>>` again, indicating that you can start entering something entirely new.

## Using Built-in Modules

Let us now learn how to use built-in modules. Please import the `date` object from the `datetime` module. You can find this module’s documentation here: <https://docs.python.org/3/library/datetime.html#datetime.date>.

> Reminder: Built-in modules contain core functionality for Python which are always available. You don’t have to install anything, you only need to `import` them.

Using this module, let us retrieve the current year. Please read the documentation and find out how to get the current year. As a hint, in Python you usually need to get today’s date, and that offers you a `year` variable (such as, e.g., `some_date.year`).

## Functions, part 2

Next, let us write another function called `get_year_for_age` that takes in a number representing years (such as your age), and returns which year this corresponds to. In other words, write a function that, when it receives the number 36, returns 1990 (36 years prior to today). Use the knowledge from the previous tasks to solve this. Test the function by providing your `age` from the beginning. It should print out your birth year.

> Bonus question: For some of you, this may print out a wrong birth year. Why is that?

## Function Output and Format Strings

As a quick refresher, write another print-statement with a format-string that should take in both your `name` and `age` as well as the output from the two functions you wrote. It should print out the following text (adjusted for you, of course): “Hello Python, my name is Hendrik, and I am 36 years old. I was born in 1990, which was 13140 days ago.”

## For-Loops

Next, let us learn a bit about for-loops. With a for-loop we can iterate over values, for example: list or set items, dictionary keys, or simply a range of numbers. In R, you may be familiar with the function `seq` which generates numbers from X to Y. In Python, the equivalent function is `range`. Using this function, write a for loop that prints out the numbers from `0` to `9`.

> Feel free to use Google to learn how to make `range` produce this range of values. Also, feel free to play around with various values of the function’s parameters. Furthermore, writing “for-loops” in Python works like writing functions, where you have to use indentation and confirm the end of your loop by pressing Enter twice.

Numbers in for-loops usually count start at zero. But oftentimes we want to print some information to the console in the loop, and we want to see numbers that start at one instead. Modify the for-loop so that it still receives the numbers 0-9, but that it prints out the numbers 1-10.

## Bonus Task: Calculating Factorials

As a final task for this quick exercise, I want you to introduce you to creative problem-solving. I want you to realize that we can use the `range`-function to calculate a factorial. The factorial of 10, for example, is defined as following:

$$
10! = 10 * 9 * 8 * 7 * 6 * 5 * 4 * 3 * 2 * 1 = 3,628,800
$$

Let us write a function using what we know now to calculate the factorial “by hand.” For this, follow the following reasoning steps:

1. A factorial of a number is just that number multiplied with all numbers smaller than itself (excluding 0), which means it is a range of numbers.
2. The `range`-function can produce such a range (albeit in reverse – but remember that multiplication is commutative).
3. You will need a variable that you preset with `1`.
4. Then, you need to multiply this number with the correct range of numbers, one by one.
5. At the end, the function should return the factorial.

Write the function, and verify that it works correctly by providing it with the number 10. It should return 3628800.

If you feel stuck, here is the full function code (try it yourself first before peeking!):

```python
def factorial (number):
    fact = 1
    for i in range(1, number+1):
        fact = fact * i
    return fact
```

Do you understand what this code does? Try to answer why we have to provide `number+1` to the `range`-function.

[^1]: If you have ten minutes time after this workshop, have fun with this video: <https://www.youtube.com/watch?v=-5wpm-gesOY>.