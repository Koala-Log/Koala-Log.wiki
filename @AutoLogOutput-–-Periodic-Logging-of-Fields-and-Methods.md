### `@AutoLogOutput` – Periodic Logging of Fields and Methods

The `@AutoLogOutput` annotation is used to **periodically log the output of a field or method**.

This is especially useful for:
- Continuously logging the value of a **pose**, variable, or calculation that changes over time.
- Logging **static fields** and **static methods** that are not in an `@AutoLog` class.
- Logging a method **periodically** even if it is already in an `@AutoLog` class.

> 📌 **Key Difference from `@AutoLog`:**  
> When using `@AutoLog`, **fields are logged periodically by default**, but **methods are only logged when explicitly called**.  
> With `@AutoLogOutput`, both fields and methods are logged **automatically at regular intervals**, even if the method is not being called.

This makes `@AutoLogOutput` a powerful tool for continuously tracking critical data points that may not be actively accessed during execution.

![image](https://github.com/user-attachments/assets/02f297e7-10f5-4e71-a00d-e013b2aff4b1)


---

🛠️ **Coming Soon:**  
Support for **automatically logging `double[]` arrays as `Pose2d` values**, enabling native visualization of array-based position data.