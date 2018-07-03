# Usage During Development

As `aide_design` is being developed, you may run into errors due to discrepancies between the `master` branch (which is the code that is installed onto your computer when you run `pip install aide_design`) and the `filter_design` branch (which is the code that is currently being written and will be completed soon). If you're experiencing problems when using `aide_design`, follow the steps in this guide to change to the development version.

**Note**: While this may resolve some issues, the development version is not perfect. If errors persist, first check your own code, then open an [issue](https://github.com/AguaClara/aide_design/issues/new).

## Switching to Development

If you haven't already, clone `aide_design` to your computer and switch to the `filter_design` branch:

```
$ git clone https://github.com/AguaClara/aide_design.git
$ cd aide_design
$ git checkout filter_design
```

Once you're in the top-level (home) directory of , install the code as a `pip` package to override your old installation of `aide_design`:

```
$ pip install .
```

Now, when you `import aide_design` in your Python code, it should be running the newer development code. Note that modules and their functions are organized differently than in the stable version, under the following folders:
1. `designs`: classes that can be instantiated, correspond to each main plant assembly.
2. `functions`: functions that cannot be instantiated, correspond to each main plant component.
3. `shared`: functions that cannot be instantiated, represent commonly used hydraulic equations and constants.

## Switching back to Stable

If the development version has persistent errors when you try to use it, or development for the next iteration has been completed, uninstall the development version and then reinstall the latest version of `aide_design`:

```
pip uninstall aide_design
pip install aide_design
```