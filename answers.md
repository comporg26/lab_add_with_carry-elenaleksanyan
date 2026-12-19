# Answers — second 6502 lab

Please write your answers below each question.

1. What did the program return when it calculated 255 + 1? Why was the answer not 256?

   Answer: The program returned 0 because the accumulator can only store 8 bits. The lower 8 bits of 256 are zero, while the ninth bit is stored in the carry flag.

2. In the trace of 255 + 1, what was the value of A after `ADC`? Was the carry flag set or clear? How could you tell?

   Answer: After ADC, A contained 0 and the carry flag was set. I could tell because the next instruction's trace showed A=00 and an uppercase C in the flags.

3. How do `i_low` and `i_high` together represent the number 11969? Why do we need two bytes?

   Answer: The low byte is $C1 and the high byte is $2E. Together they form $2EC1, which is 11969 in decimal. We need two bytes because one byte can only represent values from 0 to 255, while two bytes can represent values up to 65535.

4. Why must we **not** clear the carry flag between adding the low bytes and the high bytes?

   Answer: he low-byte addition can produce a carry that represents an extra bit in the result. The high-byte addition must include this carry to calculate the correct 16-bit sum.

5. What values did your program store in `result_low` and `result_high`? What did the trace show about the carry after the low-byte addition?

   Answer: The program stored $58 (88) in result_low and $46 (70) in result_high. The low-byte addition produced a carry, which was set in the carry flag and used by the high-byte addition.

6. What happened when you temporarily inserted `CLC` before the high-byte addition? Why?

   Answer:

7. (Optional) What happened when you added `$00FF` and `$0001`? What were the two result bytes?

   Answer:
