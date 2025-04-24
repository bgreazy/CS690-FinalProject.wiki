This is to show how to run and use the application

## Rune The application
* please follow the steps in the [Deployment Document](https://github.com/bgreazy/CS690-FinalProject/wiki/Deployment-Document) to run it in your local

## Usage
* You will be given the option to select what you want to do
   * Select Add Energy data By entering 1
   ```
   ================================
   Welcome to Power Usage App
   ================================
   Please select an option:
   1. Add Energy Data
   2. View Insights
   3. Set Energy Goals
   4. View Recommendations
   5. View Energy Goals
   6. Delete Energy goal
   7. Exit
   Enter your choice: _ 
   ```
* Add Energy Data
   * Then enter the date in the format YYYY-MM-DD
   * Followed By the amount of energy for that day
   * Now enter the cost per kWh for that day
   ```
   ================================
   Add Energy Data
   ================================
   Enter the date (yyyy-MM-dd): _
   Enter the energy usage (kWh): _
   Enter the cost ($): _
   Data added successfully!
   ```
* View Insights
  * by selecting option 2 it will display  each record you have entered with the total cost per day
   ``` 
   ================================
   📊 Insights:
   ================================
   📌 Number of records: 2
   📅 Date: 01/01/2025, ⚡ Usage: 50 kWh, 💲 Cost: $0.60, 📈 Total: $30.00
   📅 Date: 01/02/2025, ⚡ Usage: 5000 kWh, 💲 Cost: $0.20, 📈 Total: $1000.00
   ``` 

* Set Energy Goals
   * enter your reduction goal eg. 10
   * to set an energy goal enter the start date YYYY-MM-DD
   * Enter end date YYYY-MM-DD
   ```
   ================================
   Set Energy Goals
   ================================
   Enter reduction goal (e.g., 10% or 100 kWh): _
   Enter start date (yyyy-MM-dd): _
   Enter end date (yyyy-MM-dd): _
   Goal set successfully!
   ```
* View Recommendations
   * Select Either Custom or general savings tips by selecting 1 or 2
   ```
   ================================
   View Recommendations
   ================================
   Select a category:
   1. General Energy Saving Tips
   2. Custom Tips Based on Usage
   Enter your choice: _
   ```

* Delete An Energy Goal
   * Delete an energy goal by entering the End date for the goal YYYY-MM-DD

* Exit the Application
   * to exit the application Enter The corresponding Number 7















