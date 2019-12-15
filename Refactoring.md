# Pure Functions
A pure function is defined by 2 things
- "It returns the same result if given the same arguments (it is also referred to as deterministic)"
- "It does not cause any observable side effects"
[source article](https://medium.com/the-renaissance-developer/concepts-of-functional-programming-in-javascript-6bc84220d2aa)

The first description means that you basically shouldn't rely on global variables, they can change if someone wants them to change thus affecting your function inadvertently. Alternatively, if you only pass in variables as parameters, then it will be a more 'Pure' function.
the second description is pretty coherent, don't cause unobservable consequences. I think we all know the feeling of looking through lines and lines of code trying to decipher what is happening. You will have an easier time if you write your functions with this rule in mind.

The benefit of writing pure functions is that it's easier to test because there is less data to 'mock'.
