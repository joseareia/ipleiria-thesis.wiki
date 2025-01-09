## Contents
1. [Introduction](#introduction)
2. [Citations](#citations)
3. [References](#references)
4. [Glossary and Acronyms](#glossary-and-acronyms)
5. [Figures](#figures)
6. [Tables](#tables)
    1. [`Tabular` Environment](#tabular-environment)
    2. [`Tabularx` Environment](#tabularx-environment)
    3. [`Longtable` Environment](#longtable-environment)
    4. [Complex Tables](#complex-tables)
7. [Lists](#lists)
8. [Code Listings](#code-listings)
9. [Equations](#equations)
10. [Footnotes](#footnotes)

## Introduction
LaTeX (pronounced "LAY-tek" or "LAH-tek") is a **powerful tool for creating professional-quality documents**. Unlike WYSIWYG (What You See Is What You Get) editors such as Microsoft Word, LaTeX uses plain text files that include both content and formatting commands. These files are then processed by a TeX engine, which interprets the commands and generates a polished, typeset PDF. This approach allows you to focus on the content itself, while LaTeX and the TeX engine handle the precise formatting and layout, ensuring a professional result every time.

While this page will introduce you to some key features of LaTeX, **we highly recommend taking the time to learn LaTeX from the ground up**. For an easy and comprehensive introduction, you can follow the [Learn LaTeX in 30 Minutes](https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes) tutorial on Overleaf. It’s an excellent resource to get started and understand the basics of LaTeX.


## Citations
In LaTeX, there are two common methods for citing entries in the bibliography:  

1. **In-text citations**: Use the command `\citet{ENTRY}` to reference an author within the sentence.  
2. **Citations within a paragraph**: Use `\citep{ENTRY}` to place citations in parentheses.

Here’s an example demonstrating both methods:

```latex
As shown by \citet{Author2023}, the results are promising. This conclusion is supported by several studies \citep{Author2023, Author2022}.
```

Additionally, you can cite multiple works within the same citation command by separating them with commas, like so:

```latex
\citep{ENTRY1, ENTRY2, ...}
```

For more specific citation formats, you can also cite just the title of a work or the author:

- To cite the title of a work, use `\citetitle{ENTRY}`.
- To cite only the author, use `\citeauthor{ENTRY}`.

## References
To make referencing easier, follow these simple steps for elements like chapters, sections, figures, or tables:

1. **Create a label** inside the element you want to reference: `\label{TEXT}`.
2. **Add a reference** using: `\ref{LABEL}`.
3. **Recommended**: Use `\autoref{LABEL}` for an automatic, color-coded link.

## Glossary and Acronyms
The document includes both a glossary and an acronym list at the beginning. To add a new entry:
1. **For glossary entries**, add it in the `Matter/02-Glossary` section.
2. **For acronym entries**, add it in the `Matter/03-Acronyms` section.

Once the entry is created:
- Use `\gls{ENTRY}` to reference glossary terms.

For acronyms:
1. First mention: Use `\acrfull{ENTRY}` to display the acronym along with its definition.
2. Subsequent mentions: Use `\acrshort{ENTRY}` to reference the acronym without its definition.

## Figures
In LaTeX, inserting figures is simple. Use the `figure` environment to insert a figure:

```latex
\begin{figure}
    \includegraphics[width=\textwidth]{FIGURE_PATH}
    \caption{Your caption here.}
\end{figure}
```

- Adjust the width parameter as needed.
- Ensure the figure is of high quality.
- Provide a clear caption using `\caption{TEXT}`.

For the **Table of Figures**, use a smaller caption format: `\caption[SMALL_TEXT]{BIG_TEXT}`

To insert side-by-side figures you need to use both `figure` and `subfigure` environments:

```latex
\begin{figure}
    \begin{subfigure}{0.45\textwidth}
        \includegraphics{figure1}
        \caption{First subfigure}
        \label{fig:figure-02.1}
    \end{subfigure}
    \begin{subfigure}{0.45\textwidth}
      \includegraphics{figure2}
      \caption{Second subfigure}
      \label{fig:figure-02.2}
    \end{subfigure}
  \caption{Overall figure caption}
\end{figure}
```

You can then refer to the `subfigures` as `\autoref{fig:figure-02.1}` and `\autoref{fig:figure-02.2}`.

## Tables
Tables are essential for presenting findings clearly. This section demonstrates how to create tables effectively in LaTeX using various template environments.

### `Tabular` Environment

The `tabular` environment is used to create simple tables. The table shown below is centered and styled with the `booktabs` package for a cleaner look.

```latex
\begin{table}[!htpb]
    \caption{A simple table using the tabular environment.}
    \centering
    \begin{tabular}{llc}
        \toprule
        \textbf{Header 1} & \textbf{Header 2} & \textbf{Header 3} \\ 
        \midrule
        Item 1 & Description 1 & $\checkmark$ \\
        Item 2 & Description 2 & - \\
        Item 3 & Description 3 & $\checkmark$ \\
        \bottomrule
    \end{tabular}
\end{table}
```

### `Tabularx` Environment
Use `tabularx` for tables where one or more columns should automatically adjust to fill available space. In the following table, the second column is set to expand.

```latex
\begin{table}[!htpb]
    \caption{A table using the tabularx environment.}
    \centering
    \begin{tabularx}{\textwidth}{lX}
        \toprule
        \textbf{Header 1} & \textbf{Header 2} \\ 
        \midrule
        Item 1 & This is a long description that will expand to fill the space. \\
        Item 2 & Another long description here. \\
        Item 3 & Yet another long description. \\
        \bottomrule
    \end{tabularx}
\end{table}
```

### `Longtable` Environment
For long tables that span multiple pages, use the `longtable` environment. You need to define the header for the first page and subsequent pages. The table below shows how it works.

```latex
\begin{longtable}[c]{|l|l|l|}
\caption{A long table.}
\label{longtable-example} \\
\hline
\textbf{Name} & \textbf{Email} & \textbf{Role} \\ \hline
\endfirsthead
%
\multicolumn{3}{|c|}{\textit{Table continued from previous page}} \\ \hline
\textbf{Name} & \textbf{Email} & \textbf{Role} \\ \hline
\endhead
%
\hline
\endfoot
%
\hline
\endlastfoot
%
    John Doe    & john.doe@email.com    & Manager \\
    Jane Smith  & jane.smith@email.com  & Developer \\
    Alice Brown & alice.brown@email.com & Designer \\
    % Add more rows as needed
\end{longtable}
```

### Complex Tables
Creating complex tables can be challenging, so it's helpful to use an online tool like the [Table Generator](https://www.tablesgenerator.com/) to design your tables and then copy and paste the LaTeX code. Here's an example of a more detailed table with multiple specifications.

```latex
\begin{table}[!htpb]
    \caption{A complex table example.}
    \centering
    \begin{tabular}{lcc}
        \toprule
        \textbf{Component} & \textbf{Characteristic} & \textbf{Supported} \\
        \midrule
        CPU & Core Count          & $\checkmark$ \\
            & Clock Speed         & $\checkmark$ \\
            & Hyper-Threading     & $\checkmark$ \\
            & Integrated Graphics & - \\
        GPU & CUDA Cores          & $\checkmark$ \\
            & Ray Tracing         & $\checkmark$ \\
        Memory & Capacity         & $\checkmark$ \\
        \bottomrule
    \end{tabular}
\end{table}
```

This approach allows you to create both simple and complex tables while maintaining readability in your LaTeX document.

## Lists
Creating lists in LaTeX is simple and flexible, with several options available:

1. **Bullet list** using the `itemize` environment:

```latex
\begin{itemize}
    \item First item
    \item Second item
\end{itemize}
```

2. **Numbered list** using the `enumerate` environment:

```latex
\begin{enumerate}
    \item First item
    \item Second item
\end{enumerate}
```

3. **Nesting lists**: You can nest lists by placing one list inside another. Here's an example:

```latex
\begin{itemize}
    \item First item
    \item Second item
        \begin{itemize}
          \item Nested item 1
          \item Nested item 2
    \end{itemize}
\end{itemize}
```

4. **Custom labels**: You can modify the label of your list by specifying a new label in square brackets for each `\item`. For example:

```latex
\begin{itemize}
    \item[!] Exclamation point item
    \item[$\star$] Star item
\end{itemize}
```

5. **Description list**: Unlike bulleted or numbered lists, a description list allows custom labels for each item:

```latex
\begin{description}
    \item[Item 1] This is the first item with a custom description.
    \item[Item 2] This is the second item with another description.
    \item[] This item has no label.
\end{description}
```

## Code Listings
To include **source code** in your document, use two nested environments: `\begin{listing}` for the **listing** (_with caption and label_) and `\begin{minted}` for **code highlighting**. Below is an example of C code:

```latex
\begin{listing}[!htpb]
\begin{minted}{c}
#include <stdio.h>
int main() {
   printf("Hello, World!"); /* printf() outputs the quoted string */
   return 0;
}
\end{minted}
\caption{Hello world in C.}
\label{listing:c-code}
\end{listing}
```

If you want to insert code from an **external file**, use the `\inputminted` command within the listing environment. Here’s an example with Haskell code:

```latex
\begin{listing}[!htpb]
\inputminted{haskell}{Code/Factorial.hs}
\caption{Factorial in Haskell.}
\label{listing:haskell-code}
\end{listing}
```

For **inline code highlighting or shorter code snippets**, use the `\verb` command or the `\begin{verbatim}` environment respectively. Here's an example of a verbatim section:

```latex
\begin{verbatim}
\begin{listing}[!htpb]
    \inputminted{CODE_LANGUAGE}{FILE}
    \caption{TEXT}
    \label{TEXT}
\end{listing}
\end{verbatim}
```

If you need to **display longer code that spans multiple pages**, use the `\begin{longlisting}` environment. This will automatically break the code into multiple pages. Below is an example of a Lisp program:

```latex
\begin{longlisting}
\begin{minted}{lisp}
(defun factorial (n)
  "Calculate the factorial of a number."
  (if (zerop n)
      (* n (factorial (1- n)))))

(defun fibonacci (n)
  "Calculate the nth Fibonacci number."
  (cond ((zerop n) 0)
        ((= n 1) 1)
        (t (+ (fibonacci (1- n)) (fibonacci (- n 2))))))

(defun gcd (a b)
  "Calculate the greatest common divisor of a and b."
  (if (zerop b)
      a
      (gcd b (mod a b))))

(defun primes-up-to (limit)
  "Return a list of all prime numbers up to LIMIT."
  (let ((primes '()))
    (loop for i from 2 to limit
          unless (some (lambda (p) (zerop (mod i p))) primes)
          do (push i primes))
    (nreverse primes)))

(defun example-function (x)
  "An example function to demonstrate Lisp capabilities."
  (let ((result (list (factorial x)
                      (fibonacci x)
                      (gcd x 10)
                      (primes-up-to x))))
    (format t "Factorial of ~A: ~A~%" x (factorial x))
    (format t "Fibonacci of ~A: ~A~%" x (fibonacci x))
    (format t "GCD of ~A and 10: ~A~%" x (gcd x 10))
    (format t "Primes up to ~A: ~A~%" x (primes-up-to x))
    result))

(example-function 10)
\end{minted}
\caption{A sample of functions in Lisp.}
\label{listing:lisp-code}
\end{longlisting}
```

## Equations
When writing equations and mathematical expressions, LaTeX is an excellent tool. Here's how you can include equations:

1. **Inline formula**: Use the `\(...\)` environment: `\( E = m \)`
2. **Displayed equation with numbering**: Use the `\begin{equation}` environment:

```latex
\begin{equation}
\label{eq:equation-01}
E = m
\end{equation}
```

3. **Displayed equation without numbering**: Use the `\[...\]` environment:

```latex
\[
\mathcal{L}(\boldsymbol{\theta}) = \frac{1}{N} \sum_{i=1}^{N} 
\ell(y_i, f(\mathbf{x}_i; \boldsymbol{\theta})) + \lambda \|\boldsymbol{\theta}\|_2^2
\]
```

The above is rendered as:

<img src="https://latex.codecogs.com/svg.latex?\large&space;\mathcal{L}(\boldsymbol{\theta}) = \frac{1}{N} \sum_{i=1}^{N} \ell(y_i, f(\mathbf{x}_i; \boldsymbol{\theta})) + \lambda \|\boldsymbol{\theta}\|_2^2" />


## Footnotes
To add a footnote in LaTeX, simply use the `\footnote{TEXT}` command. The footnote text will appear at the bottom of the page.

**Footnotes in tables**: LaTeX doesn't handle footnotes within tables very well. Instead, use a `*` to mark where the footnote reference should appear in the table. Then, place the footnote text below the table before the table environment ends. Here's an example:

```latex
\begin{table}[ht]
\begin{tabular}{|c|c|}
    \hline
        Item & Description \\
    \hline
        Apple & Fruit* \\
        Banana & Fruit* \\
    \hline
\end{tabular}
\caption{Example table with footnotes}
{*Footnote: These are fruits.}
\end{table}
```
