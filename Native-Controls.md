## Handling file pickers - eg 'Choose Files' button




### Why not use AutoIt, Sikuli, or something that interacts with the file browser dialog instead?

Running locally, on your machine, with your config etc, a number of solutions may work perfectly well. However, the main problems come when you want to ramp things up - what about:
- running tests in parallel?
- other browsers - does it behave the same?
- other OSs - mac dialogs are very different to windows etc
- on a grid - more dependencies required (eg AutoIt must be present on all your grid nodes)

We want to try & keep our test pack as scalable and multi-platform as possible - javascript executor, although a little hacky, will work regardless of the browser or OS so is the best solution.
