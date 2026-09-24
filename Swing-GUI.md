# Swing GUI (Desktop Windows in Java) 🖥️

This page explains what Swing is, what its main parts mean, and how to
write and run your first window. The examples live in the `10-GUI` folder.

[[Home]] · **Swing GUI** · Setting up MySQL for JDBC

---

## 1. What is Swing?

**Swing** is Java's built-in toolkit for making desktop programs with
windows, buttons, text boxes, and menus. Its classes live in the
`javax.swing` package. It is built on top of an older toolkit called
**AWT** (`java.awt`), which is why most Swing programs import both.

## 2. Do I need to install anything?

**No.** Swing ships with the JDK. If `javac -version` works (see the Home
page), you already have Swing.

| Situation | What to do |
|---|---|
| Windows or macOS with a JDK installed | Nothing. Just write code and run it. |
| Ubuntu / Debian | Install `openjdk-17-jdk`, **not** `openjdk-17-jdk-headless`. The headless build has no GUI support. |
| Remote server or SSH without a display | GUI windows cannot open. Run GUI programs on your own computer. |
| Error `package javax.swing does not exist` | You have a JRE or a broken JDK. Reinstall the JDK. |

## 3. Your first window

Save as `FirstWindow.java`:

```java
import javax.swing.*;

public class FirstWindow {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("My First Window");
            frame.setSize(400, 250);
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setLocationRelativeTo(null);   // center on screen
            frame.setVisible(true);              // never forget this line
        });
    }
}
```

Compile and run:

```powershell
javac FirstWindow.java
java FirstWindow
```

What each line does:

| Line | Meaning |
|---|---|
| `import javax.swing.*;` | Brings in all Swing classes. |
| `SwingUtilities.invokeLater(...)` | Builds the GUI on the correct thread (the Event Dispatch Thread). Always use it. |
| `new JFrame("title")` | Creates the window with a title. |
| `setSize(w, h)` | Window size in pixels. |
| `setDefaultCloseOperation(EXIT_ON_CLOSE)` | Ends the program when the window is closed. Without it, the program keeps running invisibly. |
| `setLocationRelativeTo(null)` | Centers the window. |
| `setVisible(true)` | Shows the window. Windows are hidden by default. |

## 4. Main components and what they mean

| Component | What it is | Common methods |
|---|---|---|
| `JFrame` | The main window. | `setTitle`, `setSize`, `add`, `setVisible` |
| `JPanel` | An invisible container used to group components. | `add`, `setLayout`, `setBackground` |
| `JLabel` | Non-editable text (or an image). | `setText`, `getText` |
| `JButton` | A clickable button. | `addActionListener`, `setEnabled` |
| `JTextField` | One-line text input. | `getText`, `setText` |
| `JPasswordField` | Text input that hides characters. | `getPassword()` (returns `char[]`) |
| `JTextArea` | Multi-line text input or output. | `append`, `setEditable` |
| `JCheckBox` | A tick box (on or off). | `isSelected` |
| `JRadioButton` | One choice from a group. Put them in a `ButtonGroup`. | `isSelected` |
| `JComboBox` | A drop-down list. | `getSelectedItem`, `addItem` |
| `JList` | A list of items to pick from. | `getSelectedValue` |
| `JTable` | A grid of rows and columns (good for database results). | `getModel`, `getSelectedRow` |
| `JScrollPane` | Adds scroll bars around another component. | Wrap a `JTextArea`, `JList`, or `JTable`. |
| `JOptionPane` | Ready-made pop-up dialogs. | `showMessageDialog`, `showInputDialog`, `showConfirmDialog` |
| `JMenuBar` / `JMenu` / `JMenuItem` | A menu bar at the top of the window. | `add`, `addActionListener` |

Quick pop-up example:

```java
JOptionPane.showMessageDialog(null, "Saved successfully!");
```

## 5. Layout managers (how components are arranged)

A layout manager decides where components go and how they resize.

| Layout | Behaviour | Use it for |
|---|---|---|
| `FlowLayout` | Left to right, wraps to the next row. Default for `JPanel`. | Rows of buttons |
| `BorderLayout` | Five zones: NORTH, SOUTH, EAST, WEST, CENTER. Default for `JFrame`. | Whole-window structure |
| `GridLayout(rows, cols)` | Equal-sized cells in a grid. | Forms, calculators |
| `BoxLayout` | One column or row. | Vertical stacks |
| `null` (no layout) | You set exact positions with `setBounds(x, y, w, h)`. | Quick demos only. It does not resize well. |

Example: a frame with a title at the top and a button at the bottom.

```java
frame.setLayout(new BorderLayout());
frame.add(new JLabel("Welcome", SwingConstants.CENTER), BorderLayout.NORTH);
frame.add(new JButton("OK"), BorderLayout.SOUTH);
```

## 6. Events: making buttons do something

A GUI waits for the user. When something happens (a click, a key press),
Swing calls the code you registered. This is called **event handling**.

```java
JButton button = new JButton("Click me");

button.addActionListener(e -> {
    JOptionPane.showMessageDialog(null, "Button clicked!");
});
```

- The **event source** is the component (the button).
- The **listener** is the code that reacts (`ActionListener`).
- `e` is the event object, holding details about what happened.

Older code writes this with an anonymous class:

```java
button.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        // your code
    }
});
```

Both do the same thing. You need `import java.awt.event.*;` for this form.

## 7. Complete example: login form

Save as `LoginDemo.java`:

```java
import javax.swing.*;
import java.awt.*;

public class LoginDemo {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Login");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setSize(320, 180);
            frame.setLocationRelativeTo(null);

            JTextField userField = new JTextField();
            JPasswordField passField = new JPasswordField();
            JButton loginButton = new JButton("Login");
            JLabel status = new JLabel(" ", SwingConstants.CENTER);

            JPanel form = new JPanel(new GridLayout(3, 2, 8, 8));
            form.setBorder(BorderFactory.createEmptyBorder(15, 15, 5, 15));
            form.add(new JLabel("Username:"));
            form.add(userField);
            form.add(new JLabel("Password:"));
            form.add(passField);
            form.add(new JLabel());          // empty cell
            form.add(loginButton);

            loginButton.addActionListener(e -> {
                String user = userField.getText().trim();
                String pass = new String(passField.getPassword());

                if (user.equals("admin") && pass.equals("java123")) {
                    status.setText("Login successful!");
                } else {
                    status.setText("Invalid username or password.");
                }
            });

            frame.add(form, BorderLayout.CENTER);
            frame.add(status, BorderLayout.SOUTH);
            frame.setVisible(true);
        });
    }
}
```

This uses a hard-coded username and password for teaching only. A real
application would check the database (see the JDBC lessons).

## 8. Running GUI programs

- **Command line:** `javac FileName.java` then `java FileName`.
- **VS Code:** install the *Extension Pack for Java*, open the file, and
  click **Run** above `main`.
- **IntelliJ / Eclipse:** right-click the file and choose **Run**.

A window should appear. Closing it ends the program.

## 9. Common problems

| Problem | Fix |
|---|---|
| Program runs but no window appears | You forgot `setVisible(true)`. |
| Window closes but the program keeps running | Add `setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE)`. |
| Components are missing or squashed | You used `null` layout without `setBounds`, or added them after `setVisible`. Add components first, then show the frame. |
| `HeadlessException` | No display available (server or SSH). Run it on your own computer. |
| Text is tiny or blurry on a high-DPI screen | Set the display scaling in Windows, or test at 100%. |
| The window freezes during a long task | Do not run slow work (database calls, loops) inside a listener on the GUI thread. Use `SwingWorker` for that. |

## 10. Where to go next

- Open the programs in the `10-GUI` folder and run them one by one.
- Try turning `LoginFormGUI.java` into a database-backed login using the
  JDBC lesson.
- Next wiki page: **Setting up MySQL for JDBC**.