# Installing GUnit

This guide walks you through setting up **GUnit** for your project step by step.

---

## Install the GUnit NuGet Package

First, add the GUnit library to your .NET project:

```bash
dotnet add package GUnit
```

---

## Install the GUnit CLI Tool

Install the global CLI tool:

```bash
dotnet tool install --global GUnit.CLI
```

---

### Create a Configuration File

Generate a configuration file for your project:

```bash
gunit config
```

---

### Initialize the Godot Test Runner

Navigate to the root directory of your Godot project and initialize the test runner:

```bash
gunit init
```

---

### Run Tests

Build your project and then run the tests:

```bash
dotnet build
gunit test
```

---

## Done

Your project is now ready to run tests with GUnit.

If something does not work as expected, check the following:

* The CLI tool is installed correctly (`dotnet tool list -g`)
* You are in the correct project directory
* The configuration file exists

---
