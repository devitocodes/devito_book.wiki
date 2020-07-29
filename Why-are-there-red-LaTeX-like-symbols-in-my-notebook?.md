The [original textbook](https://github.com/hplgit/fdm-book) that the Devito Book is based upon was originally written in a markup language called [DocOnce](https://github.com/hplgit/doconce). DocOnce has a lot of custom LaTeX commands, which do not translate well to Jupyter notebooks. 

For this reason, there is a script in the root directory called `formatLatex.sh`, which uses the `sed` command to find and replace the DocOnce commands with their pure LaTeX counterparts, which Jupyter notebooks can display correctly. 

If you find a red symbol that has not yet been formatted, feel free to correct it in all notebooks in the following way:

1. Navigate to `formatLatex.sh`.
2. Add the custom DocOnce command (i.e., the one that is showing up in red in the Jupyter notebook) to the end of the `DOCONCE` array.
3. Add the equivalent pure LaTeX command to the end of the `PURE_LATEX` array.
4. Run the following in the terminal from the root directory:

```
./formatLatex.sh
```

If you now rerun the Jupyter notebook that was showing the red symbols (and, indeed, any others that had the same formatting issue), it should be displayed correctly.

For examples of DocOnce commands and their pure LaTeX counterparts, see pages 8 and 9 of the [DocOnce documentation](http://hplgit.github.io/setup4book-doconce/doc/pub/book.pdf). If the command you are trying to replace is not in this documentation, take a look at the corresponding section in the [original book pdf](https://github.com/devitocodes/devito_book/blob/master/doc/pub/book/pdf/fdm-book-4screen.pdf) to see what it should look like.

### Things to keep in mind

* The `sed` command requires **three** backslashes in a string to recognise one. See `formatLatex.sh` for examples
* If you are unsure of what the pure LaTeX equivalent of a DocOnce command is, and it is not in the [DocOnce documentation](http://hplgit.github.io/setup4book-doconce/doc/pub/book.pdf), take a look at the [original book pdf](https://github.com/devitocodes/devito_book/blob/master/doc/pub/book/pdf/fdm-book-4screen.pdf) under `doc/pub` for an idea of what it should look like