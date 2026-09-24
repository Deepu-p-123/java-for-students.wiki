Welcome to the java-for-students wiki!
# Welcome to Java for Students 🎓

New here? Start with this page. It walks you through installing Java and
setting it up so you can compile and run programs from the command line.

**Next pages:** Running your first program · Setting up MySQL for JDBC

---

## 1. What you need

- **JDK 17 or newer.** The JDK (Java Development Kit) includes `javac`
  (the compiler) and `java` (the runner). A JRE alone is not enough.
- A code editor: VS Code, IntelliJ IDEA, or Eclipse.

## 2. Check whether Java is already installed

Open **PowerShell** (or Command Prompt) and run:

```powershell
java -version
javac -version
```

If both show a version of 17 or higher, skip to [Section 5](#5-verify-your-setup).
If you see `'java' is not recognized`, or `javac` is missing, continue below.

## 3. Install the JDK (Windows)

1. Download a JDK 17 or newer from **https://adoptium.net** (Temurin,
   recommended) or **https://www.oracle.com/java/technologies/downloads/**
   (Oracle JDK). Choose the Windows installer.
2. Run the installer. If you are using Adoptium, on the **Custom Setup**
   screen enable **Add to PATH** and **Set JAVA_HOME variable**. Oracle's
   installer doesn't have these options, so follow Section 4 to set them.
3. Click **Install**, then **Finish**.
4. **Close and reopen PowerShell**, then run `java -version` again.

If that works, you are done. If not, or if you installed Java some other
way, set the variables manually as shown next.

## 4. Set environment variables manually (Windows)

Two variables matter:

| Variable | Purpose | Example value |
|---|---|---|
| `JAVA_HOME` | Tells tools where the JDK is installed | `C:\Program Files\Eclipse Adoptium\jdk-17.0.x-hotspot` |
| `Path` | Lets you type `java` and `javac` from any folder | add `%JAVA_HOME%\bin` |

### Step 1: Find your JDK folder

Open File Explorer and go to `C:\Program Files\Eclipse Adoptium\` (or
`C:\Program Files\Java\`). Open your JDK folder and check that it contains
a `bin` folder with `javac.exe` inside. Copy the folder path from the
address bar.

### Step 2: Open the Environment Variables window

1. Press **Windows + R**, type `sysdm.cpl`, and press Enter.
2. Open the **Advanced** tab and click **Environment Variables...**

### Step 3: Create JAVA_HOME

1. Under **System variables** (or **User variables** if you don't have
   admin rights), click **New...**
2. Variable name: `JAVA_HOME`
3. Variable value: the JDK folder path you copied. Do **not** include
   `\bin` at the end.
4. Click **OK**.

### Step 4: Add Java to Path

1. In the same list, select **Path** and click **Edit...**
2. Click **New** and type: `%JAVA_HOME%\bin`
3. Click **OK** on every window to save.

> **Tip:** If an older Java entry is already in `Path` (for example
> `C:\Program Files (x86)\Common Files\Oracle\Java\javapath`), select
> `%JAVA_HOME%\bin` and click **Move Up** so it comes first. Otherwise
> Windows may keep using the old version.

### Step 5: Restart your terminal

Environment variables are only read when a terminal starts. **Close all
PowerShell, Command Prompt, and VS Code windows and open a new one.**

## 5. Verify your setup

```powershell
java -version
javac -version
echo $env:JAVA_HOME
```

(In Command Prompt, use `echo %JAVA_HOME%` instead.)

Expected output looks like:

```
openjdk version "17.0.x" ...
javac 17.0.x
C:\Program Files\Eclipse Adoptium\jdk-17.0.x-hotspot
```

## 6. Test with a first program

Create a file named `HelloWorld.java`:

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

Compile and run it from the same folder:

```powershell
javac HelloWorld.java
java HelloWorld
```

You should see `Hello, Java!`. Note that the file name must match the class
name exactly, and `java` takes the class name (no `.java` or `.class`).

## 7. Mac and Linux

**Install:**

```bash
# macOS (Homebrew)
brew install --cask temurin@17

# Ubuntu / Debian
sudo apt update
sudo apt install openjdk-17-jdk
```

**Set JAVA_HOME** (only if `javac` is not found or a tool asks for it).
Add these lines to `~/.zshrc` (macOS) or `~/.bashrc` (Linux):

```bash
# macOS
export JAVA_HOME=$(/usr/libexec/java_home -v 17)

# Linux (path may differ on your system)
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64

export PATH="$JAVA_HOME/bin:$PATH"
```

Then reload the file with `source ~/.zshrc` (or `source ~/.bashrc`) and
run `java -version` to check.

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| `'java' is not recognized` | `Path` is missing `%JAVA_HOME%\bin`, or you did not restart the terminal. |
| `'javac' is not recognized` but `java` works | You installed a JRE, not a JDK. Install the JDK. |
| Wrong version shown (for example Java 8) | An older Java is earlier in `Path`. Move `%JAVA_HOME%\bin` to the top. |
| `JAVA_HOME` points to the wrong place | Edit the variable. It must point to the JDK folder, not to `bin`. |
| Changes have no effect | Close every terminal and editor and open a new one. |
| Path contains spaces and something breaks | Keep the value unquoted in the Environment Variables window. |

## 9. Next steps

- Clone or download this repository and start with `01-Basics`.
- For the database lessons, see the **11-JDBC** folder's README.

Stuck? Open an **Issue** on this repository and include the exact error
message and the output of `java -version`.