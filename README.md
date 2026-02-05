# 🐍 Study of Dictionary in Python



> **Experiment No:** 5  

> **Topic:** Study of Dictionary in Python.



## 🎯 Aim

To study Dictionary in Python.



---



## 📖 Theory: Python Dictionaries

A **Dictionary** in Python is a built-in data structure used to store data in `key:value` pairs. Unlike lists or tuples which use numeric indexes (0, 1, 2...), dictionaries allow you to retrieve data using a custom "key" (like a name, ID, or label).







### Key Characteristics

* **🔑 Key-Value Structure:** Data is stored as an association. You look up a unique **Key** to get its corresponding **Value**.

* **📋 Ordered:**  Dictionaries maintain the specific order in which items were inserted.

* **✏️ Mutable:** You can modify, add, or delete items after the dictionary has been created.

* **🚫 No Duplicate Keys:** Keys must be unique. Adding a duplicate key simply overwrites the old value.

* **🔄 Dynamic Types:** Keys must be immutable (e.g., strings, numbers), but values can be *any* type (lists, integers, other dictionaries).



---



## 🛠️ Function & Method Reference



### **Creation & Basics**

| Function | Description |

| :--- | :--- |

| `{}` | Defines a dictionary using curly braces with `key:value` pairs. |

| `print()` | Outputs the dictionary content to the console. |

| `type()` | Returns the object type (`<class 'dict'>`). |

| `len()` | Returns the total count of key-value pairs. |

| `input()` | Pauses execution to accept user input strings. |



### **Access & Modification**

| Method | Description |

| :--- | :--- |

| `dict[key]` | Retrieves value for a key (Raises error if key missing). |

| `.get(k, d)` | Safely retrieves value; returns default `d` if key is missing. |

| `.update()` | Inserts a new pair or updates an existing key's value. |

| `.pop()` | Removes the item with the specified key and returns its value. |

| `.values()` | Returns a list-like view of all *values* (ignoring keys). |



### **Analysis Operations**

| Function | Description |

| :--- | :--- |

| `max()` | Finds the maximum value. Used with `key=dict.get` to find the key with the highest value. |



---



## 💻 Algorithms & Problem Statements



### 1️⃣ Update Product Price

> **Goal:** Update the price of a specific item in a product inventory.



**Algorithm:**

1.  **Start.**

2.  Initialize dictionary `product` (e.g., `{"Pen": 20, "Scale": 50}`).

3.  Display original prices.

4.  **Update:** Access key `"Pen"` and assign new value `55`.

5.  Display updated dictionary.

6.  **Stop.**



### 2️⃣ Search Student Marks

> **Goal:** Retrieve marks based on user input, handling missing students safely.



**Algorithm:**

1.  **Start.**

2.  Initialize `marks` dictionary with names and scores.

3.  **Input:** User enters a `Student Name`.

4.  **Search:** Use `.get(name, "Student not found")`.

    * *If found:* Return marks.

    * *If missing:* Return error message.

5.  Display the result.

6.  **Stop.**



### 3️⃣ User Login Validation

> **Goal:** Securely check username and password against stored credentials.



**Algorithm:**

1.  **Start.**

2.  Initialize `users` dictionary with `username:password` pairs.

3.  **Input:** User enters `user_name` and `password`.

4.  **Validate:** Check if `users.get(user_name)` matches the entered `password`.

5.  **Decision:**

    * ✅ *Match:* Print "Login Successful".

    * ❌ *No Match:* Print "Invalid username or password".

6.  **Stop.**



### 4️⃣ Find Topper

> **Goal:** Identify the student with the highest marks in the class.



**Algorithm:**

1.  **Start.**

2.  Initialize `marks` dictionary.

3.  **Find Max:** Use `max(marks, key=marks.get)` to compare values instead of keys.

4.  Store the result in variable `topper`.

5.  Display the `topper` name and their corresponding marks.

6.  **Stop.**



---



## ✅ Conclusion

We successfully explored the **Dictionary** data structure in Python. We implemented real-world use cases like **inventory management**, **search systems**, **authentication logic**, and **data analysis** (finding the maximum), proving that dictionaries are essential for handling labeled data efficiently.
