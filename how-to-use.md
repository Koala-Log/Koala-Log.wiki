# FTC Auto Logger – How To Use


## 📦 Prerequisites

Before logging can begin, you need to make a few changes to your OpMode:

1. **Initialize the Logger**  
   Add the following line inside your OpMode's `init()` method:

   ```java
   WpiLog.setup(hardwareMap);
   ```

2. **Enable Periodic Logging**  
   Add this line inside your `loop()` or `run()` method:

   ```java
   AutoLogManager.periodic();
   ```

   > This call logs all data from classes marked with `@AutoLog`.

---

## 🔁 Auto Logging with `@AutoLog`

The `@AutoLog` annotation allows you to automatically log and publish supported data types from any public fields or methods.

### ✅ Supported Features

- Automatically logs **public fields** of supported types.
- Logs **methods or suppliers** returning supported types when they are called.
- Publishes data to both `.wpilog` and the [FTC Dashboard](https://acmerobotics.github.io/ftc-dashboard/).

### 🧪 Example Usage

Annotate your class with `@AutoLog`:

```java
@AutoLog
public class ExampleSubsystem {
    public double encoderPosition;
    public boolean isBusy() {
        return someCondition;
    }
}
```

### 🏷️ Accessing the Logged Version

When using an auto-logged class, use the generated `<ClassName>AutoLogged` instead of your original class:

```java
// Instead of this:
ExampleSubsystem example = new ExampleSubsystem();

// Use this:
ExampleSubsystemAutoLogged example = new ExampleSubsystemAutoLogged();
```

---

## ✍️ Manual Logging

You can also log values manually using the `WpiLog.log()` function.

### 🧾 Usage

```java
WpiLog.log("BatteryVoltage", voltageSensor.getVoltage(), true);
```

### Parameters

- **Name** (`String`): The label for the log entry.
- **Value**: A supported data type (e.g., `double`, `boolean`, etc.).
- **Post to Dashboard** (`boolean`): Whether to also publish the value to FTC Dashboard.