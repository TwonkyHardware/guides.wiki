# How to make a plot using matplotlib

`matplotlib` is a powerful but often non-intuitive Python library for creating charts and graphs.

## The two matplotlibs
The creators of `matplotlib` designed it to have two different modes of use, which we'll call 'pyplot' and 'object-oriented'.  This division is one of the first difficulties most people have in understanding `matplotlib`, since it's often unclear which mode that support forums and educational blogs are referring to when giving examples or offering advice.  Even the `matplotlib` documentation doesn't clearly distinguish them -- you'll notice I used the phrase "which we'll call" when I first cited them, which is necessary because the official docs don't even provide a standard semantics for the modes.  This is one of many severe weaknesses in the `matplotlib` documentation that we'll encounter.  We should probably start a list.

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

To sum up, you should use the `pyplot` mode of `matplotlib` if and only if:

1. You need a super-fast way to plot some basic data, typically as a quick self-check to make sure it looks the way you expect, or
2. You really, really like MATLAB in particular and are unwilling to learn a better method for creating plots.

## object-oriented