# Starter Projects
* Add line item comments [**Yuanhao** is working on this]
* Add string literals
* Change the num type to support JS floats
* Add primitive if [**Hannah** is working on this]
* Insert the right number of commas when you press `(` on a hole of tuple type [**Qiran** is working on this]
* Renumber holes when you go through complete states
* Simple undo/redo support
* Save/load dialog
* Simple line numbers

# Semester/Summer Projects
* Improve the Hazel interpreter in various ways
  * use environments instead of substitution
  * put the interpreter in a web worker rather than in the main UI thread
  * implement the fill-and-resume operation from our POPL 2019 paper
* Improve the UI for working with hole closures
  * use closest hole closure / most recent hole closure to provide feedback even when the cursor isn't on a hole directly
  * show values inline instead of strictly in the sidebar
  * provide feedback from function tracing to provide similar feedback when there isn't a hole closure available
* Improve pattern matching
  * add type annotations to patterns
  * exhaustiveness checking
  * redundancy checking
  * duplicate variable checking
  * better visualization of failed matches
  * better visualization of indeterminate matches
  * boolean pattern guards
  * allow speculative execution beyond pattern holes, keeping track of fill constraints
  * add an edit action that automatically generates cases from the type of the scrutinee
* Improve the Hazel lab notebook interface
  * Allow cells to refer to variables bound in previous cells
  * Allow fast update of cells by using the fill-and-resume operation
  * Allow fast update of cells by using a dependency analysis
* Line numbers and outliner features
* Simple UI improvements
  * Parenthesis/bracket matching (or maybe even colored parentheses)
* Edit action history
  * List recent edit actions
  * Record provenance information for each edit action, so you can see which pieces of code were touched
  * Edit action macros?
* Variable renaming UI
* Hazel in education
  * develop a tutorial system that is able to provide feedback on intermediate steps of an editing task, using the research we've done previously on reasoning about and running incomplete programs
* Hazel to Reason/OCaml compiler (which can be the foundation for a future Hazel-in-Hazel effort)
* Hazel server similar to the Jupyter server
* Implement Hazel libraries
  * Hazel for music production
  * Hazel for vector graphics
  * Hazel for animations
  * any other application domain that you might be interested in!

# Year-Long Projects
* Structured search / semantic search (structure editing for the search box, with support for wildcards and other structured regexps) -- this could be a shorter project as well if you only consider structural things but no semantics. https://twitter.com/missingfaktor/status/1180518873910665219?s=19
* Monadic I/O and do notation in Hazel, with support for live stepping between commands
* Module system for Hazel, possibly with support for modular implicits (similar to type classes in Haskell)
* Compiling incomplete programs using thunks (similar to how laziness is compiled in Haskell)
* A system for defining new high-level edit actions

# PhD Topics
* Develop an intelligent Hazel Assistant that synthesizes the most likely edit actions from all of the information that Hazel tracks (PL + AI, a very promising area)
* Develop a Hazel Wiki, a "computational wiki" where programs are documents and documents are programs (replace LaTeX, Jupyter, etc., and support a Google Docs style collaboration model)
* Turn Hazel into an interactive proof assistant
* Develop and thoroughly evaluate a Hazel Tutor for students learning programming and other STEM topics
* Add support for probabilistic programming to Hazel
* Add support for parallel and distributed programming to Hazel
* Develop a state-of-the-art live compiler / run-time system to support Hazel
* (also very open to your ideas!)