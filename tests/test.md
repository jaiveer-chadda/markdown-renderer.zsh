# Top Level Header

regular text
continuation line

separate line

## Inline Text Formatting
note that this text should be on its own line

this is some **bold** text

along with some *italic* text

and a piece of _underlined_ text

another way to __underline__ text

and then some ~~stricken~~ text

there's also ==highlighted== text

however, there are also \*escaped\* chars

and formatting chars _ with_ spaces

or formatting chars ~~without pairs

finally, this should be<br/>on two different lines

this spacing should be no
    <br     />
different to the one above

actually, a line can also be ended if it ends with two spaces  <!-- -->
this should behave exactly like \<br/>

### Block Formatting

> this is a block quote
> which should continue on this line
>
> and start a new line here
>
> quote blocks also support *form***atting**
>
> > they can also be nested, which I can't
> > imagine being easy to implement
>
> lmao
>
>

<!-- a block comment, which shouldn't be rendered at all -->

<!--that should be true
  over any number of lines
-->

#### Code Blocks

there are also `inline code blocks`

also, double struck ``code ` blocks suport ` inline `backtick`s  ``

actually, you can ```````any number of backticks```````

given ````` `n` backticks (5), they support ````n-1```` inline backticks `````

```sh
the first type of code block
this should be a new line
```

```js
// blocks should always be rendered in the
//  specified language/extension
console.log('hi')
```

``````
these also support any number of backticks
``````

    also, anything that is indented by 4 spaces / 1 tab is a code block

    they end after something w <= 3 spaces, or 0 tabs

  this ends a code block

##### Lists

There are three types of lists - ordered, task and unordered lists

  - if the first character on a line (after spaces) is a hyphen
  - then it's an unordered list

    - lists can also be indented, by being at least 2
      - spaces or 1 tab ahead of the previous indentation level
    - I'll also need to keep track of previus indentation levels,
        - to handle things like this

  * note that any of
    - hyphens,
    + plus signs, or
    * asterisks
  + can be used to define lists

  - finally, lists only end when we see another type of token




  - so this is still the same list

x

  - but this isn't

x

  - [x] Task lists are essentially the same as unordered lists
  - [ ] but they have checkboxes next to them

x

  1. there are also ordered lists
  2. which can be correctly numbered
  3. but don't necessarily have
 1.  to be correctly numbered
     1. when indented, they should then use roman numerals
        1. on following indentations, they should use letters
     2. the numbers/items should also always be right-aligned

x

  9. ordered lists should always start from the first number
 10. they're given

x

  - ordered and unordered lists should also be able to nest
    1. for example, this should be a `1.` indented from a bullet
       - if further indented, numbereing/bulleting should
       - always restart from the beginning

x

    - also note that indented code blocks will alway
    start after 4 spaces,

  - except if
    - a list is already active

###### Miscellaneous

Tables are a whole nother behemoth, which I'll handle later

| Name | Role |
| ---- | ---- |
| Ada  | Dev  |


| Syntax | Description |
| ----------- | ----------- |
| Header | Title |
| Paragraph | Text |

| Syntax    | Description | Test Text     |
| :---      |    :----:   |          ---: |
| Header    | Title       | Here's this   |
| Paragraph | Text        | And more      |

---

Dividing lines should be rendered if 3 or more
hyphens appear on a line:

   -------

you can inline emoji?
there's so much to do smh :pensive:

---

a [link](https://target.com) can also be rendered inline

it doesn't even have to be http://abc.xyz bracketed

as can an image:

![alt text](https://picsum.photos/100)

note that an image ![image](https://picsum.photos/20) can also be inlined into text

---

definition lists are also a thing apparently?

term
: definition1
: definition2

---

#### Also, headers can have IDs {#custom-id}

---

And don't forget about footnotes:

Here's a sentence with a footnote. [^1]

[^1]: This is the footnote.

Here's a simple footnote,[^1] and here's a longer one.[^bignote]

[^bignote]: Here's one with multiple paragraphs and code.

    Double indent paragraphs to include them in the footnote.

    `{ my code }`

    Add as many paragraphs as you like.

---

You can also include html character &#124; codes

---

Discord and Github support ||spoiler text||, so that's cool

---

There are also maths (KaTeX) blocks, but I don't think I'll be
  implementing them anytime soon - if at all

There are inline maths $\overbrace{x+⋯+x}^{n\text{ times}}$ blocks

And fenced maths blocks:

$$
  mod_e(N,D) =
  N\ \%_e\ D =
  N - \vert D \vert \lfloor {
    \frac N {\vert D \vert}
  } \rfloor
$$

Inline equation: $E = mc^2$

Block equation:
$$
  \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

(note that block equations don't have to be indented
\- I just like doing them that way)

System of equations:
$$
  \begin{cases}
  x + y = 10 \\
  2x - y = 5
  \end{cases}
$$

Matrix:
$$
  \begin{matrix}
  1 & 2 & 3 \\
  4 & 5 & 6 \\
  7 & 8 & 9
  \end{matrix}
$$

Integral: $\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}$

Limit: $\lim_{x \to \infty} \frac{1}{x} = 0$

Greek symbols: $\alpha + \beta = \gamma$

Summation: $\sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}$

This should also work but it doesn't here: $$\alpha + \beta = \gamma$$

---

And then apparently containers are also a thing?

:::note
This is a note container
Multiple lines supported
:::

---

And finally, 

superscript: X^2^

and subscript: H~2~O

---
---

Note that escapable characters are:
``\ ` * _ {} [] () # + - . ! |``


<!-- spell:ignore infty -->
