# Customizing Colors

If you want to change the default color scheme on the Planet Sheet, you can edit the values and then regenerate the PDF.

1. Clone this repo
2. Open `planet_sheet/config.tex` 
3. Replace hex values for the colors you want to change.
4. `xelatex planet_sheet.tex`

Example: If you want to change the happiness color from yellow:

```
% Happiness
\definecolor{happiness}{HTML}{FEFFB0}
```

to blue, change the above hex code like below:

```
% Happiness
\definecolor{happiness}{HTML}{6f76f7}
```
Use a [hex color picker](https://www.google.com/search?q=color+picker) to find the precise color you want.

# Customizing The Planet

> You can also modify the planet's colors in the same `config.tex` file, but this will cover how to create your own terrain and nebula vs. stars.

1. Clone this repo
2. Open `planet_sheet/config.tex` 
3. (optionally) Replace hex values for the colors you want to change
4. Adjust the numbers and labels for what you want to see (this will best be understood with some examples)

## Modifying land and space

If you want to add some more water to the top part of the planet, replace this default line

```
\hspace*{10em}\spc{8}\lnd{2}\wtr{2}\spc{8}\newline
```

![default](https://user-images.githubusercontent.com/3843505/94979298-8fb6a400-04e7-11eb-85f5-3689602271ca.png)

with something like this:

```
\hspace*{10em}\spc{8}\wtr{4}\spc{8}\newline
```

![default](https://user-images.githubusercontent.com/3843505/94979297-8f1e0d80-04e7-11eb-8e8b-ee2aa8ec4870.png)

Instead of two land and two water, you replaced it with four water.

Following this pattern, you can replace any of these lines to put whatever you want into place.  The rows should always add up to 20.,

### Here are some more examples

**Add more nebula to the top of the map**

```
\hspace*{10em}\spc{4}\nbla{5}\spc{11}\newline
\hspace*{10em}\spc{3}\nbla{6}\spc{11}\newline
\hspace*{10em}\spc{2}\nbla{4}\spc{14}\newline
% % The planet starts here
```

![default](https://user-images.githubusercontent.com/3843505/94979460-677b7500-04e8-11eb-9167-790b03990f54.png)

could become:

```
\hspace*{10em}\nbla{9}\spc{11}\newline
\hspace*{10em}\nbla{9}\spc{11}\newline
\hspace*{10em}\nbla{6}\spc{14}\newline
% % The planet starts here
```

![default](https://user-images.githubusercontent.com/3843505/94979462-68140b80-04e8-11eb-8b82-01c5617e7eb3.png)

There are also instructions in the code for you to reference.