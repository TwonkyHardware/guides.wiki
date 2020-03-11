# How to make a plot using matplotlib

`matplotlib` is a powerful but often non-intuitive Python library for creating charts and graphs.

## The two matplotlibs
The creators of `matplotlib` designed it to have two different modes of use, which we'll call 'pyplot' and 'object-oriented'.  This division is one of the first difficulties most people have in understanding `matplotlib`, since it's often unclear which mode that support forums and educational blogs are referring to when giving examples or offering advice.  Even the `matplotlib` documentation doesn't clearly distinguish them, and in fact the most typical usage of `matplotlib` -- including that of examples given in the official documentation -- inartfully and unnecessarily combines them in perhaps the most confusing possible manner.  This is one of many severe weaknesses in the `matplotlib` documentation that we'll encounter.  We should probably start a list.

We discuss the two modes below.  We'll only touch on 'pyplot' briefly, because the 'object-oriented' mode is generally superior.

## pyplot
`pyplot` is, essentially, a "sub-library" of `matplotlib` dedicated to a very specific and very simple form of graphing.  It's conventionally imported as

    import matplotlib.pyplot as plt

Here's an example of a simple plot creating using `pyplot`:

```
import matplotlib.pyplot as plt

xdata = [-5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5]
ydata = [1, 3, -3, 7, -5, 1, -4, -1, -4, 2, 1]

plt.plot(xdata, ydata)
plt.show()
```

Here, we define a List of x-coordinates and a List of y-coordinates to be plotted as (x,y) pairs on a scatter plot.  These lines aren't specific to `pyplot`, we just need some test data.  We then call `pyplot` itself, passing it our lists of x-values and y-values as the first and second argument.  If we're running this code from a terminal, we then have to call the `show()` function to tell `pyplot` that we're ready to render the graph (if we're running code from a Jupyter Notebook instead, this line isn't necessary -- Jupyter will automatically output a plot when a cell that includes the `plot()` function is run).

That's it.  One or two calls to `pyplot` proper, with a fairly intuitive way to pass data, and we've got ourselves a decent-looking graph.  Seems simple enough, right?  Taking a look at a slightly more complex graph will reveal what's wrong with `pyplot`, though.

```
import matplotlib.pyplot as plt

xdata = [-5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5]
ydata = [1, 3, -3, 7, -5, 1, -4, -1, -4, 2, 1]

plt.xlabel("Foot size")
plt.ylabel("Bigfoot sightings")
plt.plot(xdata, ydata)
plt.show()
```
Here, we've added lines of code to put labels on the 'x' and 'y' axes.  Does anything appear odd about it?  If you're mentally registering `plt` as an Object, as is natural for anyone who's used to reading Python, then this seems perfectly normal -- we're using Class methods to add label values to a Plot Object.  Remember, though, `plt` isn't an object, its our abbreviation for the `matplotlib.pyplot` namespace.  When we run the code above, we're really running

```
matplotlib.pyplot.xlabel("Foot size")
matplotlib.pyplot.ylabel("Bigfoot sightings")
matplotlib.pyplot.plot(xdata, ydata)
```

There's no Object here!  So, when we run `matplotlib.pyplot.xlabel("Foot size")`, we're not specifying *what plot* to add this label to.  We're just calling the library's `xlabel()` function with a string argument.  Then, randomly, we call the library's `ylabel()` function.  Nevertheless, these labels show up on the plot created by a subsequent, and apparently unrelated, call to the library's `plot()` function.  Why is this?

Secretly, `matplotlib` is keeping a hidden object that represents the plot.  Every call to a `pyplot` method implicitly affects that hidden object, so that all `plt.something()` calls end up creating a single, coherent plot in the end.

This interface is similar to what MATLAB does when creating plots.  When using that program, it's implicitly understood that all plotting directives apply to a single plot up until that plot is completed.  In fact, this is entirely the point of the `pyplot` mode of `matplotlib`: the creators wanted explicitly to emulate the behavior of MATLAB.  Why they had such a raging boner for this workflow that they had to throw nearly every aspect of the intuitive nature of Python out the window and create a Frankenstein's monstrosity of two completely different language paradigms grafted into a single library is beyond me.

To sum up, you should use the 'pyplot' mode of `matplotlib` if and only if:

1. You need a super-fast way to plot some basic data, typically as a quick self-check to make sure it looks the way you expect, or
2. You really, really like MATLAB in particular and are unwilling to learn a better method for creating plots.

If you do wish to use 'pyplot' mode, [these docs](https://matplotlib.org/api/pyplot_summary.html) provide a comprehensive list of `matplotlib.pyplot` functions you can use.

## object-oriented

The other mode of `matplotlib` is the 'object-oriented' mode.  In this mode, you create explicit objects representing plots and manipulate the plots' content using functions of the plot class.  Since Python is an object-oriented language, and since this is the language we want to use to make plots, some might say that this is the only natural and intuitive way to create a plotting library in Python.  Instead, some other people made `matplotlib`.

The primary objects of `matplotlib`'s 'object-oriented' mode are `Figure` objects and `Axes` objects.  A `Figure` object represents the entirety of a plotting area, something similar to an HTML5 Canvas, if you're familiar with those.  An `Axes` object represents a *specific* chart or plot; a `Figure` might contain multiple individual charts represented by `Axes` objects (imagine two related line graphs displayed next to each other, for example).

The name `Figure` to represent the entire chart area is largely sensible, but the choice of `Axes` to represent a graph is one more non-intuitive aspect of `matplotlib` to get used to.  New users of the library would naturally expect the individual-graph object to be called a `Plot`, or maybe a `Chart` or `Graph`, with an `Axes` object being a sub-property of the `Plot` that represents just the coordinate axes -- their positioning, tick marks, labels, etc.  But no.

But wait, it gets worse.  Naturally, you can create `Figure` and `Axes` objects individually and explicitly:
```
import matplotlib

fig1 = matplotlib.figure.Figure()
plot1 = matplotlib.axes.Axes(fig1, [1,1,1,1])
```

Only no one does this.  I can't even find an example in the official documentation of how to define these objects in the manner shown above; I had to figure out the required arguments to `Axes()` by guessing.  The documentation says only that the 2nd argument is in "Figure coordinates".  No example of what "Figure coordinates" means is given, which is especially unfortunate because they make no goddamned sense.  The only clue the `matplotlib` creators will give us is that these are the "[left, bottom, width, height]" coordinates of the `Axes`, given as fractions of the `Figure` width and height.

Thus far, we've learned that using the 'object-oriented' mode of `matplotlib` is nearly impossible from the get-go, because the creators have declined to share with us the secret of how to define the objects that we're orienting around.  So how do we use the 'object-oriented' mode of `matplotlib`?  We use the 'pyplot' mode.

I wish I were joking, but I'm not.

Specifically, the `pyplot` function `matplotlib.pyplot.subplots()` function returns both a `Figure` and an `Axes` object simultaneously, so this function is most commonly used to instantiate a new plot:
```
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
```
In this example, `fig` is a `Figure` object, and `ax` is an `Axes` object.  We can now use their class methods to define just how we want our plot to look.

(`matplotlib.pyplot.subplots()` is not to be confused with `matplotlib.pyplot.subplot()`, even though it's going to be anyway; the `subplot()` function returns only an `Axes` object.  And neither of these should be confused with the `Figure.subplots()` or `Figure.add_subplot()` functions, nor those two with each other.  It's perfectly understandishable).

An alternative 'object-oriented' method for defining `Figure` and `Axes` objects that you'll see sometimes also starts with `pyplot`:
``` 
import matplotlib.pyplot as plt

fig = plt.figure()
ax = fig.add_axes([1,1,1,1])
```

### Using the object-oriented mode: some examples
