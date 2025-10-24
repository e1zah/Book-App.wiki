BookApp Wiki
# Overview

BookApp is a Java application that uses Swing GUI components to manage basic book order information. The app demonstrates how to create a user-friendly interface for collecting input and handling simple actions with buttons. It’s ideal for beginners learning Java GUI programming, event-driven design, and component layout management.

## Features

Input fields for:

* Order Number

* Order Line

* Buttons to:

* Add Order

* Remove Order

* Organized layout using panels, borders, and layout managers.

* Scrollable interface ready for future expansion of order tracking.

## How It Works

> Entering Information: Users type the order number and order line in the text fields.

> Adding Orders: Clicking Add Order simulates adding the order to a collection or system (currently a placeholder for future functionality).

> Removing Orders: Clicking Remove Order simulates removing an order (currently a placeholder).

> Layout Structure: The app uses two main panels:

> Top Panel (Order Header) contains the input fields.

> Bottom Panel contains the action buttons.

> Scroll Pane: The text area is scrollable, allowing multiple orders to be displayed clearly.

> Components Explained

> JTextField: For entering order number and line.

> JButton: Triggers actions like adding or removing orders.

> JPanel: Groups related components together.

> Borders: Use TitledBorder and EtchedBorder to improve readability and structure.

> Layout Managers: FlowLayout for panels, BorderLayout for the frame to organize components efficiently.

Purpose and Learning Outcomes

## This project teaches:

1. How to build interactive GUIs with Java Swing.

1. How to organize components using panels, borders, and layouts.

1. How to handle user actions through buttons.

1. How to create a structured, user-friendly interface suitable for data input applications.


**### BookApp Input Flow Diagram**
+-------------------+
|   User Interface  |
+-------------------+
|                   |
|  Order Number     | <-- JTextField (input)
|  Order Line       | <-- JTextField (input)
|                   |
+-------------------+
        |
        v
+-------------------+
|   Action Buttons  |
+-------------------+
| Add Order         | --> (Simulates adding order)
| Remove Order      | --> (Simulates removing order)
+-------------------+
        |
        v
+-------------------+
|  Scrollable Area  |
+-------------------+
|   JTextArea       | <-- Displays added orders
+-------------------+
