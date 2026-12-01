# Graph

Traces one exported function and draws what it calls.

![Graph: the calls made inside CreateFileW](https://raw.githubusercontent.com/watson0x90/Fermion/master/Images/fermion-graph.png)

1. Enter a **module** and one of its **exported functions**. Both boxes suggest names from the attached process. The module can be left empty to look the function up across all modules.
2. Press **Trace**. Each time the function runs, the calls made inside it are drawn as a graph: a node is a function (`module!symbol`), an arrow is a call, and `×3` on an arrow means it happened three times. The traced function is green and the last function called is red.
3. Press **Stop** to end the trace.

Things to know:

- **Tracing replaces your script.** While a trace runs, the script from the Editor is unloaded and Fermion's tracer is loaded in its place. Stop reloads the Editor's script.
- A trace follows the thread that entered the function until it returns. Work the function hands to another thread is not shown, and two runs of the same function can produce different graphs.
- A function that is called very often is sampled (at most one graph every 0.75 seconds) rather than traced on every call, and a graph is cut off at 400 distinct calls and says so.
- Zoom with − and +, or press **Fit** to shrink the whole graph into the pane. **Save** writes the graph as an SVG file.
- Tracing uses Frida's Stalker, which is heavy. It can slow the target noticeably and, as with any tracing, can destabilise it.

---

Next: **[Remote &amp; USB Devices](Remote-and-USB-Devices)** to reach a `frida-server` over USB or the network.
