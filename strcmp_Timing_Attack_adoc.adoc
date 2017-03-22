This page describes my attempts to launch a timing attack on `strcmp` function.
The work is still in progress.

All the materials of this timing attack attempt are located at
<https://github.com/gnull/sca-playground/tree/master/strcmp-attack>.

# Introduction

I wrote a program
([vulnerable.c](https://github.com/gnull/sca-playground/tree/master/strcmp-attack/vulnerable.c))
that takes a string as its first command line argument and compares it many
times using `strcmp` with its internal static string that contains character
`'a'` repeated 700 times. The number of comparison repetitions is passed to the
program in another command line argument.

This program also measures the time it took to execute the whole cycle of calls
to `strcmp` using `rdtsc` x86 assembly instruction and prints it to standard
output.

If we pass a string that starts with `'a'` repeated `n` times and followed by a
character not equal to `'a'` this will lead each `strcmp` call to execute `n+1`
comparisons (Assuming that `strcmp` is implemented as a cycle comparing the
string sequentially byte-by-byte and returning when the first difference is
found).

In this case one might expect the execution time reported by the `./vulnerable`
to grow if the number of matching `'a'` characters in the beginning of the
passed string is increased. It is obvious that the measured time if affected by
many random processes (interruptions by the scheduler, system load, I/O delays,
cache hits/misses), but I hope that it would be possible to detect the
dependency using statistical analysis methods on large samples of data.

# Data acquisition

*TODO*

# Analysis

*TODO*
