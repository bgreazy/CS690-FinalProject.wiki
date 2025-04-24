# 🔧 Power Usage App Development Environment Setup

This document outlines the steps required to replicate the development environment for the **Power Usage App**.

##  Prerequisites
Before setting up the project, ensure you have the following installed:
- **Operating System:** Windows 10/11, macOS, or Linux
- **.NET SDK:** [Download here](https://dotnet.microsoft.com/en-us/download/dotnet)
- **Visual Studio Code / Visual Studio** (or another preferred IDE)
- **Git:** [Download here](https://git-scm.com/downloads)
- **PowerShell / Bash** (for running commands)

---

##  Clone the Repository
To get the latest source code, run:

```sh
git clone https://github.com/bgreazy/CS690-FinalProject
cd PowerUsageApp
```

## Testing
* Cd into the solution folder
   * cd FinalProject
* Run the test command
   * dotnet test
* If you see the test has passed, you have the development environment.

## Running
* Go into the project directory
   * cd FinalProject CD into solution
   * cd PowerUsageApp CD into project
   * dotnet run

## Development
This Repository is protected so you can not directly commit to the main branch. Please follow these steps to contribute to the project.
* create a branch
* Do your changes
* Test Locally ensure that the test pass
* Commit/Push your branch
* Create a Pull Request

## Make a Release
* inside the solution directory
   * ``` dotnet publish ```
   * ``` zip -r FinalProject.zip * ```
* Create a new release in GitHub with the appropriate versioning and notes






