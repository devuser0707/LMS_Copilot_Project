# Deployment — Java Console Application

This document explains how to compile, package, and run the Java console application in this repository.

## Prerequisites

- JDK 11 or later installed and `java` / `javac` available on `PATH`.
- Optional: `jar` (bundled with the JDK) and PowerShell for the Windows commands below.
- Optional build tools: Maven or Gradle if you prefer automated dependency management and packaging.

Verify JDK:

```powershell
java -version
javac -version
```

## Project layout (relevant paths)

- Source: `src/`
  - `src/model/`
  - `src/service/`
  - `src/utility/` (contains `Main.java`)
- Output classes: `bin/` (created by the compiler)

See the entry point at [src/utility/Main.java](src/utility/Main.java).

## Compilation (produce `.class` files)

1. Remove or recreate `bin/` to ensure a clean build:

```powershell
Remove-Item -Recurse -Force bin -ErrorAction SilentlyContinue
New-Item -ItemType Directory bin
```

2. Compile sources into `bin` (Windows PowerShell):

```powershell
javac -d bin src\model\*.java src\service\*.java src\utility\*.java
```

Alternative (recursive compile) in PowerShell:

```powershell
(Get-ChildItem -Path src -Recurse -Filter *.java).FullName | ForEach-Object { $_ } | % { javac -d bin $_ }
```

Notes:

- The `-d bin` flag tells `javac` to place `.class` files under `bin` following package structure defined in each source file.
- If sources use packages (they should), compiling all sources at once prevents ordering issues.

## Create a runnable JAR

Option A — Create JAR and set main class on the command line:

```powershell
jar cfe app.jar utility.Main -C bin .
```

Option B — Use an explicit manifest file. Create `manifest.txt` with:

```
Manifest-Version: 1.0
Main-Class: utility.Main

```

Then run:

```powershell
jar cfm app.jar manifest.txt -C bin .
```

What these do:

- `c` create archive, `f` specify file, `e` main class (sets `Main-Class`), `m` use provided manifest.
- `-C bin .` changes to `bin` and includes all compiled classes and directories.

## Run the application

- Run the JAR directly:

```powershell
java -jar app.jar
```

- Run from compiled classes (no JAR):

```powershell
java -cp bin utility.Main
```

- If you have external libraries in `lib\`, run with classpath (use `;` on Windows):

```powershell
java -cp "bin;lib\some-lib.jar" utility.Main
```

Or include multiple jars:

```powershell
java -cp "bin;lib\*" utility.Main
```

## Inspecting and updating the JAR

- List contents: `jar tf app.jar`
- Extract: `jar xf app.jar`
- Update jar: `jar uf app.jar path\to\UpdatedClass.class`

## Troubleshooting

- NoClassDefFoundError / ClassNotFoundException:
  - Ensure `-cp` or `-C bin .` included all classes and any external JARs.
  - Verify `Main-Class` in the manifest matches the fully-qualified class name `utility.Main`.
- `NoMainClassException` when using `java -jar`: check `Manifest` `Main-Class` entry.
- Compilation errors (cannot find symbol / package):
  - Ensure you compiled all sources together and that package statements in `.java` files match directory structure.
  - Use `javac -d bin` and include every `.java` file under `src`.
- Version mismatch errors: verify `java -version` and `javac -version` are compatible with the bytecode target of the source.
- Windows classpath gotchas: use `;` between entries and wrap the entire classpath in quotes when paths contain spaces.

## When you should use Maven/Gradle

- For dependency management, reproducible builds, tests, and producing a fat/uber JAR, add a `pom.xml` (Maven) or `build.gradle` (Gradle).
- Typical commands:

```powershell
#maven
mvn package

#gradle (with shadow plugin)
gradle shadowJar
```

## Quick checklist (copy & paste)

```powershell
# clean
Remove-Item -Recurse -Force bin -ErrorAction SilentlyContinue
New-Item -ItemType Directory bin

# compile
javac -d bin src\model\*.java src\service\*.java src\utility\*.java

# create jar
jar cfe app.jar utility.Main -C bin .

# run
java -jar app.jar
```

---

If you want, I can run the compile and jar commands in this workspace and confirm the generated `app.jar`. Would you like me to proceed?
