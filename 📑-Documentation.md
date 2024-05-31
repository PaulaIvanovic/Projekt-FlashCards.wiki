## WBS - Work Breakdown Structure
![Flash_Cards_1](https://github.com/PaulaIvanovic/Projekt-FlashCards/assets/163010129/a77dc31e-8cf3-4f77-84f1-eee1943e1c9b)

A more detailed Work Breakdown Structure (WBS) will be available upon the completion of the project. Each team member is responsible for documenting a comprehensive WBS for each assigned issue. This method ensures that every element of the project is systematically recorded, enabling a comprehensive review and evaluation at the project's conclusion.


## PERT - Program Evaluation and Review Technique
![PERT - Flash Cards-2](https://github.com/PaulaIvanovic/Projekt-FlashCards/assets/163010129/69d8b8f2-f8c7-4b0d-b119-0333d7d8283d)

The PERT table is subject to modifications throughout the duration of the project.

## Software Architectural Patterns
Using a combination of several software architectural patterns is essential to minimize problems during development.
### 1. Layered Architecture 
>Layered architecture helps separate different aspects of the application into distinct layers, achieving modularity and ease of maintenance.

**Layers:** \
Presentation Layer (GUI) \
Application Layer (Coordination) \
Domain Layer (Application Logic, Models) \
Infrastructure Layer (External API) 

### **2. MVVM (Model, View, View-Model)**
>For easier testing and maintenance. 

**Model:** Data and business logic (all windows, the logic behind them) \
**View:** JavaSwing (GUI that the user interacts with) \
**ViewModel:** Connects the model and the view, handling the logic of interactions between the GUI and the data

### **3. Master-Slave**
>For performing operations in parallel. 

Simultaneously, the master component manages question generation, while the slave components handle document and text processing.


