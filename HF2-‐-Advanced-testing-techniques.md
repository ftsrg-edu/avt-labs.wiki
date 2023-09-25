The goal of this homework is to try out advanced testing techniques:
1. combinatorial testing,
1. and integration testing.

# Environment setup

Setup a VM with Ubuntu 22.04. If you do not want to install the OS yourself, there are ready-made VMs available to download on [OSboxes](https://www.osboxes.org/ubuntu/).

This homework will require Java 17, and an IDE to edit the code. These can be installed via:

```
sudo apt update
sudo apt install openjdk-17-jdk
sudo snap install intellij-idea-community --classic
```

# Combinatorial testing

We will try out combinatorial testing by creating a test input set satisfying n-wise coverage.

## Tools

You can use one of the following tools:
* [ACTS](http://csrc.nist.gov/groups/SNS/acts/index.html): Java program, has a GUI; free, but registration required,
* [PICT](https://github.com/microsoft/pict): C++ program (can be built on Windows/Linux/Mac), only CLI; open source.

ACTS can be downloaded from the Moodle repository of this course.

Both tools have detailed user guides.

## Exercises

The method to test is the following:

```csharp
int calculateEngineInput( GearMode g, bool economyMode, int acceleration )
```

 * the domain of `GearMode` is `{Backward, None, Parking, Drive}`,
 * `acceleration` can have values between 0-3.

We want to test the combinations of the parameters, but do not want to try all the 32 possible combinations. We first check only the combinations of any two parameters (2-wise or pairwise coverage).

1. How many tests are needed for pairwise coverage? Try to create such a test input set!

1. Create a new model in the tool, and define the above parameters.

1. Generate a pairwise test set! How many combinations did the tool select?

1. After refining the requirements of the system it turns out that not all combinations are possible: `economyMode` could not be true in case of `Backward`. Add this constraint to the tool, and generate a new test set! What changed?
   1. ACTS uses similar syntax for constraints (see [user guide](http://csrc.nist.gov/groups/SNS/acts/documents/acts_user_guide_2.92.pdf) for details): 
    
      `(OS = "Windows") => (Browser = "IE" || Browser = "FireFox")`

   1. PICT uses similar syntax for constraints (see [user guide](https://github.com/Microsoft/pict/blob/master/doc/pict.md) for details): 

      `IF [File system] = "FAT32" THEN [Size] <= 32000;`

1. In a new version of the system a new parameter was introduced: `BrakeStatus` with values `{Pressing, Releasing, None}`. Modify the model and create a new test set!

1. Modify the configuration of the tool to create a test set with 3-wise coverage! How many combinations were selected?

**CHECK** Create a screenshot about the last test suite.

This simple example showed how combinatorial testing can be used in practice. The tools and techniques are even more useful when the system under test has many more parameters. Each tool comes with larger sample models, try to load them and generate test sets for them.