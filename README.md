# Call Log System 📞

A comprehensive console-based application for managing contacts and call logs, developed as a semester project for a Data Structures course. This system provides a robust command-line interface to perform various contact management operations efficiently.

## ✨ Features

* **Contact Management**: Add, update, and delete contacts with details like name, gender, email, address, and phone number.
* **Efficient Search**: Utilizes **Hashing** with chaining to provide fast, near-constant time complexity `O(1)` searching for contacts by name.
* **Sorted Display**: View all contacts sorted in both **ascending (A-Z)** and **descending (Z-A)** order, implemented using a **Binary Search Tree (BST)**.
* **Persistent Storage**: All contact information is saved to and loaded from a `Contacts.csv` file, ensuring data is not lost between sessions.
* **Formatted Console UI**: Uses Windows-specific functions (`gotoxy`, `SetConsoleTextAttribute`) to create a clean and organized user interface in the console.

## 🛠️ Data Structures Used

This project was built to demonstrate the practical application of several key data structures:

* **Hashing with Chaining**: The core mechanism for the `search` and `update` functionalities. A hash function converts the contact's name into an index in an array, and collisions are handled using linked lists (chaining).
* **Binary Search Tree (BST)**: Used for sorting contacts. Contacts are inserted into a BST, and an in-order traversal is performed to display them in ascending or descending alphabetical order.
* **Singly Linked List**: Implemented for reading the entire list of contacts from the file for operations like `deleteContact` and `displayallContacts`.

## 🚀 How to Compile and Run

This project is designed for a Windows environment due to its use of the `windows.h` and `conio.h` libraries.

### Prerequisites

* A C++ compiler that supports C++11 or later (e.g., MinGW for g++).

### Steps

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    ```

2.  **Navigate to the project directory:**
    ```bash
    cd <repository-name>
    ```

3.  **Compile the source code:**
    Open a terminal or command prompt and run the following command:
    ```bash
    g++ "Call Log System.cpp" -o CallLogSystem.exe
    ```

4.  **Run the application:**
    Execute the compiled file.
    ```bash
    ./CallLogSystem.exe
    ```
    The program will create and use a `Contacts.csv` file in the same directory to store contact data.

## 🔮 Future Improvements

* **Implement Call Log**: Fully implement the `EnterCallLog` and `seeCallLogs` features, potentially using a **Stack** to manage call history (Last-In, First-Out).
* **Cross-Platform Compatibility**: Refactor the code to remove Windows-specific dependencies like `windows.h` and `conio.h` to make it runnable on macOS and Linux.
* **Backup & Restore**: Add a feature to create a backup of the `Contacts.csv` file and restore from it.
* **Enhanced Input Validation**: Improve input handling to prevent crashes from invalid data types.