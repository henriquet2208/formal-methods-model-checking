# Formal Verification Of Critical Applications (FVOCA)- NuSMV and Petri Nets Exercises

This repository contains exercises and models developed for the study and application of **Formal Methods**, focusing on **Model Checking with NuSMV** and **Petri Nets**.  
The work explores formal verification, system modeling, and behavioral analysis of concurrent and distributed systems.

---

## 👨‍💻 Author
- **Henrique Teixeira- 1200883**

**Instituto Superior de Engenharia do Porto (ISEP), Portugal**
*Master’s Degree in Critical Computing Systems Engineering*

📧 Email: [henriqueteixeira227@gmail.com]  
🔗 LinkedIn: [https://www.linkedin.com/in/henrique-teixeira-032562261](https://www.linkedin.com/in/henrique-teixeira-032562261)

---

## 🧭 Overview

The repository includes two main components:
1. **NuSMV Exercises** — modeling finite-state systems and verifying their properties using Computational Tree Logic (CTL) and Linear Temporal Logic (LTL) logics.  
2. **Petri Nets** — modeling and simulating concurrent systems using token-based representations.

Both areas contribute to the analysis and design of reliable software and hardware systems by providing mathematically rigorous tools for **verification** and **validation**.

---

## 🛠️ Technologies Used

- **NuSMV** — symbolic model checker (CTL/LTL) with BDD/SAT backends.  
- **CTL / LTL** — temporal logics for expressing safety and liveness properties.  
- **Petri Net Tools** — **HPSim tool** for Petri net modeling and simulation.  
- **Shell / Terminal** — for executing NuSMV and analyzing traces.  

---

## ▶️ Installing and Running NuSMV

### Windows, Mac, and Linux

1. **[Download NuSMV](https://nusmv.fbk.eu/downloads.html)**  
   - It’s recommended to download the **64-bit version**.

2. **Unzip** the archive to a folder of your choice.

3. You can run NuSMV in console mode using the binary inside the `bin` folder (`NuSMV.exe` or `NuSMV`).     Supply the path to your `.smv` file as an argument:
   ```bash
   cd /path/to/nusmv/bin
   ./NuSMV /path/to/file.smv
   ```

4. To make the `NuSMV` command available globally from the terminal (so you don’t have to navigate to the folder every time), add the `bin` directory to your system `PATH`.  

5. For a step-by-step introduction, see the [NuSMV tutorial](https://nusmv.fbk.eu/tutorials.html) and the [user manual](https://nusmv.fbk.eu/user-manual.html).

---

## 🔷 Petri Nets

This repository also includes exercises on **Petri Nets**, focusing on the formal modeling of **concurrent and distributed systems**.  
The Petri Net models describe process synchronization, resource management, and event-driven system behavior.  

They are used to:
- Represent **places**, **transitions**, and **tokens** that capture the system state.  
- Analyze **reachability**, **liveness**, and **deadlock-freeness**.  
- Provide a foundation for verifying system properties and translating behavior into **NuSMV** specifications for formal validation.  

**Tools Used:**
- **HPSim** – for Petri net creation and simulation.  

---

## 🔍 Model Checking

The Model Checking component focuses on verifying whether a system model satisfies a given specification expressed in temporal logic.
This method provides a systematic way to explore all possible states and transitions of a system to ensure correctness with respect to defined properties.

- The verification process includes:
   - Model Definition: systems represented as finite-state machines in NuSMV.
   - Property Specification: using CTL (Computation Tree Logic) and LTL (Linear Temporal Logic) to formalize safety and liveness requirements.
   - Automated Verification: checking models against specifications to detect violations or confirm correctness.
   - Counterexample Analysis: interpreting automatically generated traces when properties fail to hold.
- Typical verified properties:
   - Safety: “Something bad never happens” (AG - error)
   - Liveness: “Something good eventually happens” (AF - success)
   - Response: “Whenever A occurs, B eventually follows” (AG(A → AF B))
- Tools and Methods:
   - NuSMV — symbolic model checker supporting CTL and LTL.

---

## ✅ Learning Outcomes

- Develop and verify formal models using **NuSMV**.  
- Represent and analyze **concurrent system behavior** using **Petri Nets**.  
- Express system requirements through **temporal logic properties**.  
- Detect deadlocks, safety violations, or undesired behavior through model checking.


---

*This repository demonstrates practical and theoretical applications of formal verification methods for system modeling, serving as a showcase of experience in formal logic, model checking, and concurrent system design.*
