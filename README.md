# Group 8 Farm Dashboard – CS 420 Term Project

A JavaFX dashboard for setting up items on a farm. It implements the Singleton pattern (one dashboard) and the Composite pattern (items and item-containers), draws the farm on an 800 x 600 visualization, and animates a drone that can visit an item or scan the whole farm.

## Team
- Paul-Davis Gachie – Composite model (`FarmComponent`, `Item`, `ItemContainer`)
- Ava Daniels – `Main` and `FarmDashboard` (Singleton, UI, commands)
- Alan Liu – `FarmVisualizer`
- Jack Brough – `DroneAnimator`

## Repository
https://github.com/ikuirak/farm-dashboard

## Requirements
- JDK 27
- JavaFX SDK 27
- Eclipse IDE

## Project structure

src/dashboard/
├── app/     Main.java, FarmDashboard.java        (start-up, Singleton dashboard window)
├── model/   FarmComponent.java, Item.java,       (Composite pattern)
│            ItemContainer.java
└── ui/      FarmVisualizer.java, DroneAnimator.java  (drawing and drone animation)


## How to run
1. Clone the repository:
   
   git clone https://github.com/ikuirak/farm-dashboard.git
   
2. In Eclipse: File → Import → General → Existing Projects into Workspace,     select the cloned folder, and click Finish.
3. Make sure the JavaFX library is on the Modulepath:
   right-click the project → Build Path → Configure Build Path → Libraries.
4. Open Run → Run Configurations → Java Application, create or select a configuration with main class `dashboard.app.Main`, and add these VM arguments (use the path to your own JavaFX SDK):
   
   --module-path "C:\path\to\javafx-sdk-27\lib" --add-modules javafx.controls,javafx.fxml --enable-native-access=javafx.graphics
   
5. Click Run. The Farm Dashboard window opens.

## Using the dashboard
- Add Item / Add Container: select a container in the tree (start with Farm) and enter name, price, location (x, y) and size (length, width, height).
- Edit: select an item or container to change any of its seven values.
- Delete: removes the selected item or container (and everything inside it).
- Go to Item: select an item or container; the drone flies to it and back.
- Scan Farm: the drone flies back and forth over the whole farm.

The drone needs an item named **Drone** on the farm. Add a **Command center** container to the farm and a **Drone** item inside it; that is the drone's starting position.

Coordinates use the screen system: (0, 0) is the top-left corner and y increases downward.
Every object must fit inside the 800 x 600 farm.
