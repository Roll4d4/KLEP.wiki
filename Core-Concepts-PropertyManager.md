# **PropertyDefinition: Enabling Dynamic Properties in KLEP Keys**  

The **PropertyDefinition** class is a **core component** of **KLEP's dynamic data system**. It allows **keys** to **store and manage any type of data**, from **simple variables** to **complex objects**. This is what makes **KLEP keys** so **powerful**—they can **act as both signals and data containers**, allowing **executables** to **pass data seamlessly**.  

---

## 🧠 **What Does PropertyDefinition Do?**  

A **KLEP key** can hold **dynamic properties**, which are **name-value pairs** of **different data types**. The **PropertyDefinition** class acts as a **universal container**, enabling **keys** to **store data dynamically**.  

### 🔍 **Key Components of PropertyDefinition:**  

1. **Predefined vs. Custom Property Names:**  
    - **propertyNameEnum:** Allows for **predefined property names**, reducing **typos** and **increasing safety**.  
    - **propertyNameCustom:** Supports **custom property names** at **runtime**, providing **flexibility**.  

2. **Supported Data Types:**  
    - Supports **primitive types** (`bool`, `int`, `float`, `string`).  
    - Handles **Unity-specific types** (`Vector2`, `Vector3`, `Transform`, `Quaternion`).  
    - Allows **lists of objects**, such as **lists of transforms**, enabling **advanced behaviors**.  
    - Even supports **complex objects**, like **KLEPNeuron references**, which allow **cross-agent communication**.  

3. **Dynamic Value Storage:**  
    - The **Value property** is a **type-safe getter and setter** that **automatically handles type conversion**.  
    - The **DeterminePropertyType method** **automates the type detection**, ensuring **properties are stored correctly**.  

---

## ⚙️ **How It Works: Dynamic Property Management**  

### 🔋 **1. Setting a Value Dynamically:**  

```csharp
public void SetValue<T>(T value)
{
    this.Value = value; 
}
```
- The SetValue method allows you to assign any data type to a property.
- The DeterminePropertyType method then automatically sets the PropertyType enum to match the assigned data.
- This essentially creates a new variable on the fly, allowing keys to store any type of data needed by executables.

🔍 2. Retrieving a Value Safely:
```csharp
public object Value
{
    get
    {
        switch (type)
        {
            case PropertyType.Bool: return boolValue;
            case PropertyType.Int: return intValue;
            case PropertyType.String: return stringValue;
            // ... Additional cases for all supported types
            default: return null;
        }
    }
    set
    {
        switch (type)
        {
            case PropertyType.Bool:
                boolValue = Convert.ToBoolean(value);
                break;
            case PropertyType.Int:
                intValue = Convert.ToInt32(value);
                break;
            case PropertyType.String:
                stringValue = Convert.ToString(value);
                break;
            // ... Additional cases for all supported types
        }
    }
}
```
- The Value property handles data access and conversion in a type-safe manner.
- It supports all PropertyType enums, ensuring that no matter the data type, the value is stored and retrieved correctly.
🔄 Example Scenario: Using PropertyDefinition in a KLEP Key

Imagine a key needs to pass a target position to an executable:

    Create a Key: KLEPKey moveKey = new KLEPKey();
    Add a Dynamic Property: moveKey.SetProperty("TargetPosition", new Vector3(10, 0, 5));

Access the Property in an Executable:

    Vector3 targetPosition = moveKey.GetProperty<Vector3>("TargetPosition");

This allows the key to carry data from a sensor or router into an action, enabling dynamic behavior without hardcoded variables.

## 🧠 **When to Use Dynamic Properties:**  

### 🔄 **1. Data Transfer Between Executables:**  
- A **sensor** might **detect an object** and **store its transform** in a **key**.  
- A **goal** might **read that transform** to **move towards the object**, enabling **reactive behaviors** without **manual variable passing**.  

---

### 📂 **2. Development Independence:**  

The **flexibility of dynamic properties** in **KLEP keys** allows **different teams** to **work in parallel** on **shared projects** without **stepping on each other's toes**.  

#### **Example Scenario:**  

- **Team A** is working on **Product A**'s **combat system**, while **Team B** is working on **Product A**'s **inventory system**.  
- They **don't need to know** how the **other team's keys are produced**, only **which keys are expected** under **specific conditions**.  
- If **Team A** uses a **"TargetPosition_KEY"** and **Team B** uses **"InventoryState_KEY"**, their **systems can coexist** without **conflict**.  
- This makes it **easy to integrate new features** later, such as adding an **"ElementalDamage_KEY"** **years down the line** without **breaking old systems**.  

---

### 🛠️ **3. Complex Key Data:**  

- **Keys** can **carry lists of objects**, **configuration data**, or **stateful information**.  
- For example, an **inventory system** might use **keys with lists of items**, allowing for **dynamic interactions** without **hardcoding variables**.  
- Imagine a **key** that holds **"AmmoCount"**, **"FireRate"**, and **"Range"**, allowing **different weapons** to **populate this data** **automatically** when **equipped**.  

---

## 🚦 **Best Practices:**  

### 🧠 **Use Predefined Names When Possible:**  

- Utilize **predefined enums** (`PropertyNames`) to **reduce errors** and **improve code readability**.  
- This ensures **consistency** across **multiple teams or projects**, allowing **new developers** to **quickly understand** the **system's expectations**.  

---

### 💡 **Only Use Custom Names When Necessary:**  

- **Custom property names** provide **runtime flexibility**, allowing for **experimental features** or **temporary states**.  
- However, they **require careful management**, as **inconsistent naming** can lead to **hard-to-debug issues**.  

---

### 🔋 **Consider Using Immortal Properties:**  

- **Immortal keys** remain **in the neuron** until **explicitly removed** by an **executable**, offering **stability** for **long-term states**.  
- They are **ideal for persistent properties**, such as:  
    - **Weapon stats** like **"AmmoCount"**, **"FireRate"**, and **"Range"**.  
    - **Character states** like **"TeamID"** or **"IsInCombatMode"**.  

#### 💡 **Example Use Case:**  

When **equipping a weapon**, it **releases an immortal key** with its **stats into the neuron**.  
- These **properties remain available** until the **weapon is unequipped**, at which point an **executable cleans up the key**.  
- This allows **designers to modify weapon stats** through **ScriptableObjects** in **Unity** without **needing to touch code**, supporting **rapid prototyping** and **balancing efforts**.  

---

## ✅ **Conclusion:**  

The **PropertyDefinition system** is what allows **KLEP keys** to act as **dynamic data holders**, supporting **development independence** and **scalability**.  

- Whether you're **storing a simple integer** or **managing complex weapon properties**, **KLEP's PropertyManager** provides the **tools to make it happen**.  
- By **allowing teams to define their own keys**, **avoiding naming conflicts**, and **supporting persistent states**, **KLEP** creates an **ecosystem** where **new features can be added** without **rewriting existing systems**.  


