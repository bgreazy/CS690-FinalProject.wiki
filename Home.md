Welcome to the CS690-FinalProject wiki!

### Scenario
![image](https://github.com/user-attachments/assets/ae3560b2-33f5-49e3-8070-9fccbac3e5a6)



### Business Requirement
we develop an Energy Tracker and Advisor console application aimed at helping users monitor, analyze, and reduce energy consumption. The application will reduce energy consumption based on real data of the user.


# Use Cases and Functional Requirements

## **(UC1): Data Entry**
**Description:** Users need to input energy consumption (kWh), cost ($), and the date for tracking purposes.

- **FR1:** [The system must allow users to input energy usage (kWh), cost ($), and date.](https://github.com/bgreazy/CS690-FinalProject/issues/1)
- **FR2:** [The system must validate user input for correctness, such as proper numerical format for kWh and cost, and a valid date format.](https://github.com/bgreazy/CS690-FinalProject/issues/2)

---

## **(UC2): Data Analysis**
**Description:** Users need to view insights about their energy consumption trends and costs.

- **FR3:** [The system must calculate and display average daily and monthly energy usage.](https://github.com/bgreazy/CS690-FinalProject/issues/3)
- **FR4:** [The system must calculate and display total energy consumption and cost over a selected period.](https://github.com/bgreazy/CS690-FinalProject/issues/4)
- **FR5:** [The system must calculate and display cost per kWh based on user input.](https://github.com/bgreazy/CS690-FinalProject/issues/5)

---

## **(UC3): Goal Management**
**Description:** Users can set energy consumption goals and track their progress.

- **FR6:** [The system must allow users to set energy consumption or cost reduction goals (e.g., decrease by 10% in a month).](https://github.com/bgreazy/CS690-FinalProject/issues/6)
- **FR7:** [The system must track progress and notify users if they are on target or exceeding their goals.](https://github.com/bgreazy/CS690-FinalProject/issues/7)

---

## **(UC4): Recommendations**
**Description:** Users need tips to optimize energy usage and reduce costs.

- **FR8:** [The system must generate general energy-saving recommendations, such as:](https://github.com/bgreazy/CS690-FinalProject/issues/8)
  - Switching to energy-efficient appliances.
  - Turning off unused devices.
  - Using smart plugs.
- **FR9:** [The system must customize recommendations based on user-entered data, if applicable.](https://github.com/bgreazy/CS690-FinalProject/issues/9)

---

## **(UC5): User-Friendly Console Menu**
**Description:** Users need an easy-to-navigate menu interface to interact with the application.

- **FR10:** [The system must provide a menu-driven interface for tasks such as:](https://github.com/bgreazy/CS690-FinalProject/issues/10)
  - Adding energy data.
  - Viewing insights and reports.
  - Setting/modifying goals.
  - Accessing recommendations.
- **FR11:** [The menu must support shortcuts for quick navigation (e.g., pressing "1" for adding data).](https://github.com/bgreazy/CS690-FinalProject/issues/11)

---

## **(UC6): Data Storage**
**Description:** Energy consumption data must be stored persistently for future analysis.

- **FR12:** [The system must store energy consumption data locally in a JSON file or database.](https://github.com/bgreazy/CS690-FinalProject/issues/12)
- **FR13:** [The system must retrieve stored data for analysis and reporting.](https://github.com/bgreazy/CS690-FinalProject/issues/13)

---

## **(UC7): Error Handling**
**Description:** The system must ensure robust error handling to prevent invalid operations and data entry.

- **FR14:** [The system must validate user input and reject invalid entries with an appropriate error message.](https://github.com/bgreazy/CS690-FinalProject/issues/14)
- **FR15:** [The system must display user-friendly error messages for invalid operations (e.g., trying to analyze data with no entries).](https://github.com/bgreazy/CS690-FinalProject/issues/15)

--- 
# Non-functional Requirements
## **Usability**
- **NFR1:** [The console interface must be simple and intuitive to use for non-technical users.](https://github.com/bgreazy/CS690-FinalProject/issues/16)

--- 
# Constraints
- must use .NET version 8
- must produce a console project as the user interface

