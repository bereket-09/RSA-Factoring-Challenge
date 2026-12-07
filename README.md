# RSA-Factoring-Challenge

**A small Bash script that factors the numbers in a file into two factors, for the ALX Software Engineering programme "RSA Factoring Challenge" (factoring semiprimes, the idea behind breaking RSA keys).**

## What it does

`rsa` takes one argument, a file with one natural number per line. For each number it calls the system `factor` command, then prints the number as a product of two factors, largest factor first, in the form `n=p*q`. If `factor` returns more than two prime factors, the extra primes are multiplied together so the output is still two factors.

For a file containing:

```
15
91
```

the script prints:

```
15=5*3
91=13*7
```

It uses the coreutils `factor` command and `bc`, so both must be installed. It only does trial factoring through `factor`, so it is practical for small numbers, not for real RSA-sized moduli.

## Files

| File | Description |
| --- | --- |
| `rsa` | The Bash script |

## Run it

```sh
bash rsa numbers.txt
```

Or make it executable and run it directly:

```sh
chmod +x rsa
./rsa numbers.txt
```

Without exactly one argument it prints `Usage: rsa <file>` and exits with status 1.

## Author

Bereket Zelalem
