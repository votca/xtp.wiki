1. Do not comment out code, if you do not use it delete it.

2. Variables should have clear and explicit names.

3. Do not duplicate code.

4. One class, one header

5. make functions short.

6. functions should have not more than 3 arguments. Otherwise create a class.

7. Positions should be tools::vec, 3x3 matrices tools::matrix, larger matrices ublas, vectors of doubles should be ublas::vector. Most other things can be stored in std::vectors. 

8. readability is more important the elegant design

9. leave the code better than you found it

10. Use pointers sparingly and especially try not to pass them around objects. Prefer references

11. Functions should not have more than one use. So use boolean arguments sparingly.

12. Do not write code, which you may use in the future. Only write code you will use now. Write code, you need later, later. This avoids cluttering the codebase with unused "at some point we will need this functions". 