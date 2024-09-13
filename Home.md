UHF Farms Mobile App README
Overview
The UHF Farms mobile app is a React Native application designed to manage orders, tasks, and inventory for a farm. The app consists of four main screens: Client, Worker, Admin, and Form. The Client screen allows clients to submit orders, the Worker screen displays tasks for workers, the Admin screen manages inventory, and the Form screen collects additional information from clients.

Technical Requirements
React Native (version 0.63.4)
PHP (version 7.4)
MySQL (version 8.0)
Installation
Clone the repository: git clone https://github.com/dominictembo/uhf-farms-mobile-app.git
Install dependencies: npm install or yarn install
Set up the PHP backend:
Create a new MySQL database and update the orders.php, tasks.php, inventory.php, and form.php files with your database credentials.
Upload the PHP files to your server.
Configure the React Native app:
Update the App.js file with the URL of your PHP backend.
Run npx react-native start to start the development server.
Run npx react-native run-android or npx react-native run-ios to build and run the app on a physical device or emulator.
Screens
Client Screen
Displays a form for clients to submit orders
Submits order data to the PHP backend
Worker Screen
Displays a list of tasks for workers
Retrieves task data from the PHP backend
Admin Screen
Displays a list of inventory items
Retrieves inventory data from the PHP backend
Form Screen
Displays a form for clients to provide additional information
Submits form data to the PHP backend
PHP Backend
The PHP backend consists of four files: orders.php, tasks.php, inventory.php, and form.php. These files handle API requests from the React Native app and interact with the MySQL database.

License
This project is licensed under the MIT License. See the LICENSE file for details.

Contributing
Contributions are welcome! If you'd like to contribute to the project, please fork the repository and submit a pull request.

Issues
If you encounter any issues with the project, please file an issue on the GitHub repository.