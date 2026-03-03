# Number Theory: Subtraction

In this lab you've learned the basics of number theory as it relates to subtraction.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Names
Thomas Herrera & Aslan Aliyev

## Summary

## Lab Questions

### 1 - Explain the differences between our Half Adder from last lab and the Half Subtractor from this lab.

The main difference is the half adder in last lab uses carry and sum whereas the half subtractor from this lab uses difference and borrow.

### 2 - What about the end around carry of One’s Complement makes it hard to use and implement?
Because the carry out of a ones complement must be implemented into the addition process, where as the two's complement on the other hand can ignore the carry out. In the case of the ones complement the carry out must go from being the MSB to the LSB.

### 3 - What is the edge case and problem with Two’s Complement number representation?

The edgecase with twos complement number is the "most negative" number, for example in the case of an 8 bit addition it would be -128. This is a problem because that most negative number cannot be repersented without overflow and arithmetic errors.
