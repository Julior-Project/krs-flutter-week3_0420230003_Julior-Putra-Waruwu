C.1 Thinking Questions

1. Why does each Flutter screen usually use Scaffold?

Each Flutter screen usually uses Scaffold because it makes building a screen much easier. Scaffold acts like a ready-made layout that already knows where common things like the app bar, main content, menu drawer, and floating button should go. Instead of setting everything up by ourself, Scaffold handles it for us. This helps the screen look clean, organized, and consistent with Material Design, while also saving time and reducing extra code.

2. What happens if Navigator.pop(context) is called in HomeScreen?

If Navigator.pop(context) is called in HomeScreen, Flutter tries to go back by removing the current screen from the navigation stack. Since HomeScreen is usually the first (root) screen, there is no previous screen to return to. Because of this, the app may close or do nothing, and in some cases it can cause an error depending on the platform and how navigation is set up.

3. Are these two MaterialPageRoute implementations equivalent? Why?

Yes, both MaterialPageRoute implementations are equivalent because they do the same job. In both cases, a new route is created and a widget is returned using the builder function. The underscore _ is just a naming convention in Dart to show that the parameter is not being used. It does not change how the code works and is only there to keep the code clean and clear.

4. When should a screen use StatefulWidget instead of StatelessWidget?

A screen should use StatefulWidget when the data on the screen can change over time. This includes things like user input in a form, data coming from an API, counters, loading indicators, or any interaction that updates what the user sees. Since StatelessWidget cannot change once it is built, StatefulWidget is needed whenever the UI must update based on changing data or user actions.


C.2 Debugging Challenge

code
---
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (_) => KrsScreen,
  ),
);

ERROR:
type 'Type' is not a subtype of type 'Widget'

Why it happened?
KrsScreen is a class reference, not a widget instance. Flutter expects a widget, so the constructor must be called.
How to fix?
fixed code
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (_) => KrsScreen(),
  ),
);

Explanation:
by adding () creates an instance of KrsScreen, which satisfies Flutter’s widget requirement.

C.3 Design Decision Task — Profile Screen
The Widget Used
CircleAvatar – shows user profile icon
Text (Student Name) – displays the student’s name
Text (Student ID) – shows identification information
ElevatedButton – navigates to the KRS screen

Why I used them?

I used CircleAvatar to show the student profile so the screen feels more personal and familiar, and I used Text widgets to display the student’s information clearly and neatly. The ElevatedButton makes it easy to navigate to the KRS screen, while the Column layout keeps everything organized from top to bottom so the screen stays clean and readable. I chose these widgets because they are essential components commonly used in profile screens, and in a real KRS system, this page could later be expanded to display GPA, enrolled courses, or other data fetched from an API.

Why I arranged them that way?

I arranged the components that way to make the screen simple, intuitive, and easy to use, starting with the profile at the top so users can immediately recognize whose account they are viewing, followed by the student information displayed clearly underneath. Placing everything in a vertical order using a Column helps guide the user’s eyes naturally from top to bottom, while the ElevatedButton is positioned where it’s easy to reach so navigation feels straightforward. This layout follows common profile screen patterns, making it feel familiar to users and helping them understand the interface without needing extra explanation.

How this profile screen could evolve in a real KRS system?

In a real KRS system, this screen could evolve into a more dynamic and functional dashboard by displaying real-time academic data such as GPA, current semester status, enrolled courses, and credit totals fetched directly from an API. It could also include features like course history, notifications for registration deadlines, or quick actions for adding and dropping courses. As the system grows, the layout could be enhanced with sections, cards, or tabs while still keeping the same structure, allowing the profile screen to scale without losing clarity or usability.


### Reflection
Hardest part this week
The hardest part for this week is to fix and integrate the error and all the code to make it flow as the required.
Errors encountered
The errors encountered by analyzing the code and debug it and with the errors warning occurred, solving it by the logic.

3. How I fixed them
I fixed them after analyzed the error, I used my logic to fix it, but honestly I also use the internet to help me to find and fix the error

 