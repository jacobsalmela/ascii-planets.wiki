# Customizing Colors

If you want to change the default color scheme on the Planet Sheet, you can edit the values and then regenerate the PDF.

1. Clone this repo
2. Open `planet_sheet/config.tex` 
3. Replace hex values for the colors you want to change.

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