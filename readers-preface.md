# A Reader’s Preface

There is a question in Chapter 34 of *Thinking in DNN Kernels* that I would like to put to you before you read any further.

Suppose you give a decoder the first word of a sentence, then the first two words, and so on until you have given it the whole sentence. Each time, you check the output at the last position. Every answer agrees with a reference you trust. How much evidence do you now have that the decoder cannot look ahead?

What makes this test so appealing to me is the trouble somebody has taken to be thorough. They have checked every possible prefix. And every single time, just before asking the decoder whether it can see the future, they have carefully removed the future.

I would keep the whole sentence on the page, change the ending, and see what happens to the output at the first word.

That was where I wanted to put the book down for a minute. I had a test to try. Then I came across a passage in Chapter 23 of *DNN Networks* that made me want to pick up a pencil again.

This time we are generating one token. There are four entries in the cache, up to and including the current position. The query gives them equal scores. Their values in one coordinate are 2, 4, 6 and 8. I can do the arithmetic in my head. The answer is 5.

Now comes a perfectly reasonable line of code. The decoder is causal, so we set `is_causal=True`. Under the upper-left mask convention in the book’s PyTorch example, the answer is 2.

Draw the mask on paper. One row, four squares. The library starts its triangle in the top left corner. The person writing the decoder knows that the one row on the page is the *fourth* word of the sentence. Where did we tell the library that?

I like these two passages even better together. In one, I could let the decoder see too much and still pass my test. In the other, I could take away three words it needs simply by describing the model accurately. The word *causal* had seemed clear enough to carry from a paper into a program. Somewhere along the way I owed the program a position.

There is a particular pleasure in finding a question small enough to take with you into a very large reference book. When I open the tables of attention kernels in *TensorRT Kernel Programming* now, I have a reason to linger over the entries for masks and offsets. I want to know what became of those four squares.

I hope you find a page in this series that makes you stop reading for a while. And if you lend the book to a colleague, leave the drawing in the margin.
