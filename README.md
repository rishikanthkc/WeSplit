WeSplit 💰

WeSplit is a simple tip calculator app built with SwiftUI. It helps you easily split a check among multiple people, including a tip.

Features

- Calculate tip: Choose from a list of common tip percentages or select 0% for no tip.
- Split the bill: Divide the final amount (check + tip) evenly among your group.
- Currency formatting: Automatically formats the currency based on your device’s locale.
- Keyboard toolbar: A “Done” button appears on the keyboard to easily dismiss it after entering the amount.

How it works

1. Enter the total amount of the check.
2. Select the number of people to split the bill with.
3. Choose the tip percentage you’d like to leave.
4. The app instantly calculates the total amount per person, making it easy to see what everyone owes.

Technical Details

- SwiftUI: The app’s user interface is built entirely with SwiftUI, Apple’s declarative framework.
- @State and @FocusState: Used to manage the app’s state, such as the check amount, number of people, and tip percentage, and to control keyboard focus.
- Form and Section: The UI is organised into logical sections using Form and Section views for a clean, settings-like layout.
- Picker: Used for selecting the number of people and the tip percentage.
- Text and TextField: Handle the display of the final amount and the input for the check amount.

Future Enhancements

- Allow users to enter a custom tip percentage.
- Add an option to round the total up or down.
- A toggle to show the total amount before splitting.
