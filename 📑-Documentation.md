## WBS - Work Breakdown Structure
![Flash_Cards_1](https://github.com/PaulaIvanovic/Projekt-FlashCards/assets/163010129/a77dc31e-8cf3-4f77-84f1-eee1943e1c9b)

A more detailed Work Breakdown Structure (WBS) will be available upon the completion of the project. Each team member is responsible for documenting a comprehensive WBS for each assigned issue. This method ensures that every element of the project is systematically recorded, enabling a comprehensive review and evaluation at the project's conclusion.


## PERT - Program Evaluation and Review Technique
### This is PERT table:
[PERT - Flash Cards-3.pdf](https://github.com/user-attachments/files/15524949/PERT.-.Flash.Cards-3.pdf)

### PERT diagram for backend:
![Snimka_zaslona_2024-06-02_110718](https://github.com/PaulaIvanovic/Projekt-FlashCards/assets/163010129/72e6f8cb-53cc-41e2-ba34-ecadf971b94a)

### PERT diagram for GUI:
![image](https://github.com/PaulaIvanovic/Projekt-FlashCards/assets/163010129/59109d4a-b14b-45b1-b32b-7203a1ce7f1a)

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


