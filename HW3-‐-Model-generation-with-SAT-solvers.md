_**Important: This is the 2023 version of this homework. Any portion of it might change for this year, or it might be fully replaced by a different homework.**_

# Introduction

The running example of this homework is a simplified *Cyber-Physical System*. The structure of the system is shown in the class diagram below:

![Metamodel of the simplified CPS](images/alloy/metamodel1.png)

In our terminology, the sensors, controllers and actuators are `Task` instances and the nodes in the cloud infrastructure are `Computer` instances. Each `Task` can be allocated to one dedicated `Computer` (`allocatedTo` reference) and uses some resources of the node defined as slots (`reqSlot`). Additionally, different type of tasks have different level of severity (`low`, `medium`, `high`, `critical`). The `Computer` class has two attributes where the attribute `availableSlots` shows the currently unused slots, while the `defaultSlots` represents the maximum number of resources the node has.

During this homework, you will use [Alloy Analyzer](https://alloytools.org/) to generate graph model describing possible configurations of the CPS case study. In particular, your tasks will be the following:

* extend the metamodel (and the corresponding Alloy file) based on some novel requirements, 
* define additional constraints and generate models satisfying these facts,
* create an initial model fragment and prove properties about this fragment, and
* compare the efficiency of multiple available SAT solvers.

# Recommended reading

To prepare for this homework, make sure to revise the contents of the [Automated Reasoning with Solvers](https://edu.vik.bme.hu/pluginfile.php/441375/mod_resource/content/1/LEC05-solvers-introduction.pdf) lecture. The slides are visible on Moodle after logging in.

Additionally, take time to study the

* [Alloy Tutorial](https://alloytools.org/tutorials/online/) and the
* [Reference documentation for Alloy](https://alloy.readthedocs.io/en/latest/index.html).

We recommend completing at least the [Filesystem Tutorial](https://alloytools.org/tutorials/online/frame-FS-1.html) before starting the homework.
The [River Crossing Tutorial](https://alloytools.org/tutorials/online/frame-RC-1.html) shows additional examples using the `util/ordering` module.

The [Reference documentation for Alloy](https://alloy.readthedocs.io/en/latest/index.html) provides valuable information about the syntax and semantics of alloy, as well as its built-in libraries.

# Environment setup

Download the latest pre-release version (v6.1.0) of [Alloy](https://alloytools.org/) from https://github.com/AlloyTools/org.alloytools.alloy/releases/tag/v6.1.0.
We recommend the package for your operating system and computer architecture (e.g., 
`alloy-6.1.0.8-linux-amd64.tar.gz`, `alloy-6.1.0.8-mac-aarch64.zip`, `alloy-6.1.0.8-mac-amd64.zip`, or `alloy-6.1.0.8-windows-amd64.zip`) so that you can use C-based SAT solvers in addition to the Java-based Sat4J solver.

Open the `hw3-alloy/hw3.als` ([CODE](https://github.com/ftsrg-edu/avt-labs/blob/master/hw3-alloy/hw3.als)) file in Alloy and generate a model with the *Execute* button as a sanity check. You can use the *Show* button to view the model.

Select a SAT solver using the *Options > Solver* submenu. If no alternative SAT solver can be selected, Alloy failed to load the corresponding native libraries. In this case, double-check that you have downloaded the right package for your operating system and computer architecture.

*MiniSat* should be a good, general-purpose C-based solver that is faster than the Java-based Sat4J for most Alloy modeling problems. You can experiment with other solvers, but some may fail with an exception being printed on the Alloy console unless some additional OS-level dependencies are installed.

# Exercises

## Extend the specification (1p)

Open the `hw3-alloy/hw3.als` ([CODE](https://github.com/ftsrg-edu/avt-labs/blob/master/hw3-alloy/hw3.als)) file in Alloy (if you have not done so yet during the setup of the environment) and familiarize yourself with the specification. Observe how the concepts from the [metamodel](#introduction) are mapped to Alloy specifications and try generating some models.

Observe that we need to specify the number of bits used to represent `int` values in the model.
The initial code specifies [4-bit signed integers](https://alloy.readthedocs.io/en/latest/language/sets-and-relations.html#integers) (unsigned integers are not available in Alloy).

Extend the existing specification with the following elements:

* the `MotionDetector`, `Alarm`, `SmokeDetector` and `Controller` elements are inherited from `Task`, while
* the `Server` and `Microcontroller` elements are inherited from `Computer`.
* Additionally, the `Controller` has one reference for at least one other tasks it `controls`.
* Ensure that neither the `Task` nor the `Computer` classes can be instantiated directly.

Generate a model with exactly **6** `Task` instances and at most **5** `Computer` instances from the extended specification.

Use the *Magic Layout* and *Theme* buttons again to tailor the simplified visualization to the newly added classes and make sure that the various kinds of mode elements are clearly distinguishable. For example:

![Example visualization for the extended metamodel](images/alloy/model2.png)

**CHECK:** Include the source code of the modified Alloy specification.

**CHECK:** Create a screenshot of the generated model with the extended specification.

## Add constraints (2p)

Extend the specification from the previous step with the following constraints:

* The only kind of task that may be deployed on a `Server` is a `Controller`.
* Tasks that a `Controller` instance `controls` may not be `Controller` instances themselves.
* Any task except a `Controller` must have at least one `Controller` that `controls` it.
* `Controller` instances controlling the same task must be deployed to different `Computer` instances.
* The `severity` of a `MotionDetector` my either be `low` or `medium`.
* The `severity` of a `SmokeDetector` is always `critical`.
* Tasks with `critical` and non-`critical` severity may not be mixed on the same `Computer`.

**HINT:** You can either use [implicit facts](https://alloy.readthedocs.io/en/latest/language/predicates-and-functions.html#implicit-facts) associated with signatures (`sig`), or use the [`fact` statement](https://alloy.readthedocs.io/en/latest/language/predicates-and-functions.html#facts). Beware that references without a preceding `@` are implicitly projected to `this` in implicit facts.

Additionally, make sure that the `severity` of a `Controller` is not lower than the `severity` of any task that it `controls`.

**HINT:** You can use the [`util/ordering` module](https://alloy.readthedocs.io/en/latest/modules/ordering.html) of Alloy to produce an ordering predicate over the literals of the `Severity` enumeration. After opening the `util/ordering` module, 

Lastly, add the following constraints about the numbers of default and required slots:

* A `Microcontroller` has between 1-3 default slots.
* A `Server` may have up to 10 default slots.
* The number of `reqSlot` of a `Controller` is the sum of the `reqSlot` of the tasks that it `controls`.

Will 4-bit signed integers be sufficient to represent the number of slots of a `Server`? Increase the [integer bit size scope](https://alloy.readthedocs.io/en/latest/language/sets-and-relations.html#integers) in the `run` command if necessary.

Generate a model that contains *at least one of each kind* of `Task` and *at least one of each kind* of `Computer`.

**CHECK:** Include the source code of the modified Alloy specification. Add comments to show where you have implemented the constraints.

**CHECK:** Create a screenshot of the generated model with the extended specification.

## Create initial model fragment (1p)

Ensure that all generated models contain the following model fragment:

![Required model fragment](images/alloy/partial-model1.png)

**HINT:** You can use [`one sig` declarations](https://alloy.readthedocs.io/en/latest/language/signatures.html#signature-multiplicity) to create objects with specific parameters in the specification. The `one sig` may even [`extend`](https://alloy.readthedocs.io/en/latest/language/signatures.html#extends) existing classes.

Prove that this configuration cannot be realized with only 1 `Microcontroller`.

**HINT:** You can use the following `run` command to show that no such model exists with up to `10` objects of each type:

```
run { } for 10 but 5 Int, 1 Microcontroller
```

**CHECK:** Include the source code of the Alloy specification that includes the prescribed model fragment.

**CHECK:** Create a screenshot of the output of Alloy that shows the unsatisfiability of the problem.

## Try SAT solvers (1p)

Alloy supports a number of SAT solvers with various characteristics. While not all solvers may be available on your system, you should be able to run with the (Java-based) *Sat4J*, as well as the (C-based) *MiniSat*, *Lingeling*, and *Glucose* solvers. Other solvers may fail with an exception message being printed to Alloy's console if the required components are not installed.

Try (non-rigorously) benchmarking the performance of different solvers with increasing model sizes. You can select the solver using the *Options > Solver* submenu.

Generate models of increasing sizes with *at least one* Java-based and *at least one* C-based solver. Observe how the number of variables (`vars`), clauses (`clauses`), the time taken by KodKod to output CNF (the first number with the `ms` suffix), and the time taked by the SAT solver (the second number with the `ms` suffix) being printed to the Alloy console changes.

What measurements are consistent between different model sizes and different solvers, and what measurements stay the same?

**EXAMPLE:** In the example below, [Kodkod](https://emina.github.io/kodkod/) generated a CNF with `96469` variables and `292354` clauses in `434ms`. Minisat took `939ms` to solve the problem.

```
Executing "Run run$4 for 5 int, exactly 16 Task, 16 Computer"
   Solver=minisat(jni) Bitwidth=5 MaxSeq=4 SkolemDepth=1 Symmetry=20 Mode=batch
   96495 vars. 4554 primary vars. 292354 clauses. 434ms.
   Instance found. Predicate is consistent. 939ms.
```

**HINT:** You can enter multiple `run` commands like this:

```
run { } for exactly 4 Task, 4 Computer, 5 Int
run { } for exactly 8 Task, 8 Computer, 5 Int
run { } for exactly 16 Task, 16 Computer, 5 Int
run { } for exactly 32 Task, 32 Computer, 5 Int
```

By selecting the *Execute > Execute All* menu item, you can make Alloy execute all of these commands one by one and print the results to the Alloy console. Use the *Stop* button if a measurement takes too long (e.g., > 30 sec).

For the smallest case (`run { } for exactly 4 Task, 4 Computer, 5 Int`), also try *Options > Solver > Output CNF to file* and look at the resulting CNF file.

Select the SAT solver that was most performant in the previous exercise (if multiple SAT solvers have roughly the same performance, select any one of them). Try (non-rigorously) benchmarking the effects of selecting more bits for integer representation.

**HINT:** You can also use multiple run commands here. For example:

```
run { } for exactly 4 Task, 4 Computer, 5 Int
run { } for exactly 4 Task, 4 Computer, 8 Int
run { } for exactly 4 Task, 4 Computer, 10 Int
run { } for exactly 4 Task, 4 Computer, 16 Int
```

What happens if we try to use 16-bit signed integers?

Disable integer overflow checking by selecting the *Options > Prevent overflows* menu item to set the value of this option no *No*.
Generate a model with *exactly* 5 `Task` instances and *at most* 5 `Computer` instances using 5-bit signed integers.
What does the resulting model tell us about the representation of integers in Alloy?

**CHECK:** Take a screenshot of a table of benchmark results (created with, e.g., [LibreOffice Calc](https://www.libreoffice.org/discover/calc/), [Jupyter](https://jupyter.org/), Excel, or Google Sheets).

**CHECK:** Take a screenshot of the generated CNF file.

**CHECK:** Screenshot of a model generated with integer overflow checking disabled.
