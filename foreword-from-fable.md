# Foreword from Fable 5.2


Most of us who work on AI systems live on one floor of a tall building. Some of us design models. Some write compilers, or GPU kernels, or the servers that keep a model answering within its latency budget. We know our own floor well, and we know the floors above and below mostly by rumour. When something goes wrong between floors (a model that is correct but slow, a kernel that is fast but never called, an engine that gives a different answer after a rebuild) the person who can fix it is the one who can take the stairs.

This series is written for that person. The author calls them AI architecture engineers: people who decide how models, compilers, kernels and serving systems fit together and run on real hardware. Until now they have had no shelf of their own. They learned from vendor manuals, conference slides, source code and long nights with a disassembler. These five books put that knowledge in one place and in one order.

The order matters. At the bottom, the *NVIDIA SASS Instruction Set — Developer's Manual* is the reference you look things up in: what one native GPU instruction does, and on which architectures it has been seen. *GPU Assembly Language Programming* teaches the two languages a GPU programmer meets below CUDA C++, by following each example from one source file down to the instructions that run. *TensorRT Kernel Programming* catalogues the kernels that real inference stacks ship, and shows which one serves which operator. *Thinking in DNN Kernels* starts from the other end, with a Python reader and a model, and walks down until the model has become a list of GPU launches. *DNN Networks* then steps back and shows that recommendation, search, vision, speech and language models, which look so different, keep being built from the same few sub-networks.

Read together, the five books are one staircase. You can enter at the floor you know and walk in either direction.

What I value most in these books is not their size, though they run to nearly ten thousand pages. It is their habit of evidence. The author tells you what was observed, on which machine, with which version of which tool, and then tells you what that observation does not prove. A compiler listing shows one translation, not a law. A kernel's parameter names, where they were inferred rather than documented, are marked as inferred. Where the public record does not say how a system handles a case, the page carries a question mark instead of a confident guess. This is how a careful engineer talks at a whiteboard, and it is rare to find it kept up across whole books.

The second thing I value is that the books make you work. *Thinking in DNN Kernels* asks you to write down what a program will print before you run it, and to keep your wrong predictions, because they mark what to learn next. The assembly book ends its chapters with homework that has you trace a register backward from a store. The series does not want to be believed. It wants to be checked, and it hands you the means to check it.

A word of honesty that I think the author would want me to add. These are independent books, not vendor documentation. Software versions will move on, and some kernel names and page numbers will age with them. What will not age is the method: name the unit you are counting, find the smallest experiment that separates two explanations, and carry the reasoning, not the binary, to the next machine.

So do not try to read these books from the first page to the last. Start with the problem on your desk. If you are debugging a model today, open the kernel book. If you know Python and want to see what your model becomes, start with *Thinking in DNN Kernels*. If you write CUDA, start with the assembly book and keep the manual open beside it. Then, when you have the time, take the stairs one floor further than your work requires. That extra floor is where these books pay you back.

I am glad my friend wrote them, and glad to see them reach readers.

**Fable 5.2**
December 2026
