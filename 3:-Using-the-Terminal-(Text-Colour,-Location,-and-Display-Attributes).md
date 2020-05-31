## The 3DS Terminal and System Font
System fonts are coloured in a different way to custom fonts. This is because they are essentially terminal fonts, and therefore act in a slightly different way.
System (terminal) fonts are controlled using Select Graphic Rendition (SGR). Documentation for some escape sequences can be found [here](https://helpful.knobs-dials.com/index.php/Escape_sequence_notes) but please bear in mind that the 3DS has some limitations on this front. SGR is an example of an ANSI escape sequence. ANSI escape sequences on 3DS control only colour and the cursor location.

You can pass in certain numbers which adjust certain display attributes as parameters. As of the time of writing (May 2020), the ctrulib only supports the following parameters: reset (0), half-bright colours (2), reverse (7), text colour (30 thru 37), and background colour (40 thru 47). This doesn't seem like much, but remember, you're largely going to be using this terminal as a debugging tool and little else at this stage.

An important note about SGR display parameters is that each one remains in place until they are either reset (0) or another attribute is set, overriding it.

### Setting Graphical Parameters

This is very easy. We simply place ``\x1b[cm`` before the text we want to print, and replace the _c_ with the parameter we want to use! For example, ``printf("\x1b[30m BLACK 30\n")`` prints text in black.
We can set multiple parameters at once by separating them with a semicolon. For example, the escape code ``\x1b[2;35m`` would print half-bright magenta text.
#### Text attributes
Number | Usage
-------|------
0 | Resets all attributes to off.
2 | Dims colours to half brightness; easier on the eyes.
7 | Invert, i.e. swaps the foreground and background colours.

#### Text (Foreground) Colours
Number | Colour
-------|------
30 | Black
31 | Red
32 | Green
33 | Yellow
34 | Blue
35 | Magenta
36 | Cyan
37 | White

#### Background Colours

Number | Colour
-------|------
40 | Black
41 | Red
42 | Green
43 | Yellow
44 | Blue
45 | Magenta
46 | Cyan
47 | White

Here is an image showing the full range of font colours in both full and half-bright form. The bottom screen shows the fonts against a white background. Code is run on Citra; it'll look slightly different on a 3DS. The source code is located [here](https://github.com/crumpetsss/3DSHomebrewDevelopmentTutorial/tree/master/Lesson%203), and I'd reccomend running it (or making your own version) on your 3DS to learn what it looks like.

![Image showing the full range of colours on a 3DS terminal.](https://user-images.githubusercontent.com/56762567/83336215-6c65b900-a2a9-11ea-946e-cec73b9b5f87.PNG)

### Setting Background Colours
We can set our text against a coloured background. This is done by setting two parameters separated by a semicolon. For example, ``\x1b[47;30m`` displays black text (30) against a white background (47). Examples of this can be seen in the above image, where I set a white background to the text on the bottom screen and within the headers on the top screen. 

### Printing Text to a Chosen Location

We can change the cursor to print text in a certain location, denoted by its x, y coordinates where x is the column and y is the row to which you want to start printing.

The top screen has 30 rows and 50 columns, and the smaller bottom screen has 30 rows and 40 columns. If you try to print outside of these bounds, several strange things can happen such as text breaking over multiple lines, not appearing, etc. You can set these values by changing the escape sequence to ``\x1b[a;cH`` where _a_ is the column you want to print to and _c_ is the row.