# 🧠 **Zombie AI Example: Autonomous Decision-Making with KLEP**

---

### **Overview:**  

In this example, we will demonstrate how KLEP can enable **autonomous decisions** by an **AI agent**, showcasing the use of **routers**, **goals**, and **dynamic actions**. The setup builds upon the **character controller example**, transitioning from **user-controlled input** to **full AI autonomy**.  

The **Zombie AI** will:  
- **Detect nearby mobs** using a **sensor**.  
- **Process the detected data** through a **router** to generate **mock input**.  
- **Move towards the target** using the **same movement action** from the **character controller setup**.  
- **Attempt to "attack"** if **within range**, changing the **mob's color** to indicate the **attack state**.  

---

## ⚙️ **Setup Steps:**  

### 1. **Create the AI Agent:**  
- **Duplicate** the **character controller setup** from the **previous example**.  
- **Disable user input:**  
   - **Remove or disable** the **Input Sensor**.  
   - The **zombie** should **no longer respond** to **keyboard and mouse events**.  

---

### 2. **Add a Sensor:**  
- Attach a **mob detection sensor** to the **zombie**:  
   - This sensor will generate a **Mob_KEY** for **any detected target** within a **specified radius**.  
   - The **Mob_KEY** will **carry data** about the **target's transform**, which is **necessary for both movement and attack actions**.  

---

### 3. **Set Up the Router:**  
- Create a **Router Executable** that **listens** for the **Mob_KEY**.  
- The **router** will then **emit mock input keys** such as **W_Hold**, **A_Hold**, and **MouseData_KEY**:  
   - **W_Hold** for **forward movement**.  
   - **MouseData_KEY** to **simulate looking at the target**.  

- The **movement action** will **interpret these keys** as if they were **real player input**, driving the **zombie towards the target**.  

---

### 4. **Create a Goal:**  
- Add a **goal executable** to manage **layered behavior**:  

#### 🔍 **Layer 1: Movement Router:**  
- The **first layer** will be the **movement router**:  
   - As long as a **Mob_KEY** exists, the **router will provide mock input** to **move towards the target**.  

#### 💥 **Layer 2: Attack Action:**  
- The **second layer** will contain the **AttackPlayerAction**:  
   - When the **target is within attack range**, the **attack action will fire**.  
   - The **mob's renderer** will **change color to red**, indicating an **attack state**.  
   - If the **mob moves out of range**, the **renderer will revert** to its **default color**.  

---

## 🎬 **Visual Demonstration:**  

- **Gif 1:** The **zombie detects the target** and **begins moving** towards it.  
- **Gif 2:** The **router generates mock input**, and the **zombie navigates the environment** autonomously.  
- **Gif 3:** The **zombie reaches attack range**, and the **target turns red** to **visualize the attack state**.  
- **Gif 4:** The **target moves away**, and the **renderer resets**, showing the **dynamic decision-making process** of the **goal system**.  

---

## ✅ **Key Takeaways:**  

- **Routers convert data** into **meaningful input** for **other executables**.  
- **Goals manage complex behavior**, allowing **layered decision-making**.  
- The **AI agent** can **seamlessly transition** from **navigation to attacking** using the **KLEP framework**.  

---

## 💡 **Next Steps:**  

- **Experiment with different routers** to **introduce behaviors** like **fleeing**, **seeking cover**, or **forming groups**.  
- **Integrate more complex goals**, allowing the **zombie to prioritize actions** based on **dynamic conditions**.  

---

By leveraging **KLEP's modular structure**, you can **quickly iterate on AI behaviors**, introducing **new conditions**, **responses**, and **interactions** with **minimal code changes**. This **example** demonstrates the **power of symbolic reasoning** in creating **adaptive, intelligent systems** for **games and simulations**.