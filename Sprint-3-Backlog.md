# Sprint 3 Planning

## Sprint Goal

- Deliver a functional product by finishing the core features of the app and web. 
    - Finish ongoing tasks from Sprint 2.
    - Address missing features from Web platform.
- Focus on data connectivity, interface design upgrade, and preparing for future enhancements.

## Sprint Backlog

This section outlines the backlog for Sprint 3, focusing on items relevant to the established sprint goal. The backlog is organized by platform (App and Web) and further categorized based on progress and priority.

### 📱 App Backlog
<details>
<summary>

#### Homepage Screen
</summary>

- **Priority**: High, first user impression when opening the app, and essential for user experience.
- **Status**: In progress from Sprint 2, needs database connection, potential design refactor, and implementation of features.
- **Assignee**: Eric López
- **Description**: 

    The home screen is the first thing users see when opening the app. It should provide a clear overview of the user's financial status and important actions they can take. It needs to be visually appealing and provide easy access to key features. Should have important information and actions at a glance.

- **Tasks**:
    - Refactor design to improve the user experience.
    - Connect to the database.
    - Implement a welcome message personalized with the user's name.
    - Redesign the net cash flow component to be more visually engaging.
    - Implement Quick Actions functionality.
    - Instead of showing all challenges, display only active challenges that are close to ending.

- **Related Issues**:
</details>

<details>
<summary>

#### Finances Screen</summary>

- **Priority**: High, core functionality of the app related to managing user finances.
- **Status**: In progress from Sprint 2, requires completion of remaining features and database connection.
- **Assignee**: Mihaela Buturuga
- **Description**:
    
    The Finances screen is where users can track their income, expenses, and overall budget.

    It should provide a fast direct display of the user's current financial status. But should also provide more detailed information, such as a breakdown of expenses by category, insights into spending habits, and tips on how to save money.

    For this purpose, the screen is divided into two main sections: Budget Overview and Budget Details.

- **Tasks**:
    - **Budget Overview Section**:
        - Complete the design implementation.
        - Connect to the database.

    - **Budget Details**:
        - Connect to the database.
        - Implement CRUD operations for income and expense entries.
        - Add functionality to switch between different months.
        - Design and implement a user-friendly flow for adding income and expenses for the first time.

    - **Data Input**:
        - Develop a system for prompting users to update their income and expenses each month.
        - Create a user-friendly system for first-time input of income and expenses, possibly as part of the onboarding process for a smoother initial user experience.

    - **Expenses Statistics**:
        - Implement a screen to display statistics about expenses.

- **Related Issues**:
</details>

<details>
<summary>

#### Saving Goals Screen
</summary>

- **Priority**: Medium, important feature for user engagement and achieving saving objectives. Not higher because we focus on finishing ongoing tasks first.
- **Status**: Initially planned for Sprint 2, but only a basic screen has been created so far. Requires design, planning, and implementation.

- **Assignee**: No one assigned yet.

- **Description**: 

    The Saving Goals Screen allows users to set saving goals and track their progress. Adds a gamification aspect to the app, encouraging users to save money by setting goals and win points by achieving them.

    To further engage users, it was divided into personal user goals and sponsored challenges by companies. Users can set their own saving goals and participate in challenges sponsored by companies.

- **Tasks**:
    - Redesign the layout and components. Currently, the screen is not visually appealing, it's just a list of goals with no other information.

    - Consider the use of two tabs to distinguish between personal goals and sponsored challenges.

    - Implement CRUD operations for saving goals.

    - Develop a system for tracking progress towards goals.

    - Integrate sponsored challenges (goals sponsored by companies) into the Goals screen.

    - Refactor the authentication mechanism to fix laggy performance.
    
- **Features**:
    - Allow users to set a title, total amount to save, brief description, and deadline for each goal.

    - Calculate and display the amount of money a user needs to save per month to reach their goal.

    - Calculate and display the required monthly savings for users to achieve their goals.

    - Provide a way for users to manually add money to their goals.

    - Implement a feature for adding recurring payments towards goals.

    - Connect the Goals screen with the Finances screen to:
        
        - Subtract goal contributions from the user's available funds.
            
        - Display a separate category for goals in the expenses section, showing active goal payments.
            
        - Prevent users from adding goals if they don't have enough funds.

- **Related Issues**:

</details>

<details>
<summary>

#### Marketplace Screen
</summary>

- **Priority**: Medium, main income system and crucial for user engagement. Not higher because we focus on finishing ongoing tasks first.

- **Status**: Initially planned for Sprint 2, but only a basic screen has been created so far. Requires design, planning, and implementation.

- **Assignee**: No one assigned yet.

- **Description**:

    The Marketplace screen will show users a variety of offers they can redeem using points earned through the app. It's a key component for user engagement and the app's revenue model.

    The screen should be visually appealing, easy to navigate, and provide clear information about available offers. Offers should be well-organized by categories, and users should be able to search, filter, and view offer details easily.

    Users should also be able to see their available points for redeeming offers. 

- **Tasks**:
    - Redesign layout and components.
    - Refactor the authentication mechanism to fix laggy performance.
    - Define offer categories.
    
- **Features**:
    - Search bar and filters on top.
    - Display a list of categories to filter offers faster.
    - Display a list of offers with key details.
    - No need for a detailed view of the offer (at least for now). Show offer details directly on the list. Use a "show more" button for long descriptions.
    - Show the user's available points in a visible location.
    - Each offer should have at least:
        - Title.
        - Description.
        - Points needed.
        - Redeem button.
    - Show a message if the user doesn't have enough points to redeem an offer after clicking the button.
    
- **Related Issues**:

</details>

<details>
<summary>

#### Chatbot Screen
</summary>

- **Priority**: Low, needs further research and definition before development can start. It's an extra feature, not a core one. Will get to it if time allows this sprint.

- **Status**: Pulled from the backlog, scheduled for Sprint 3. Basic screen implemented with write box and send button but no functionality. AI API research started. Will be further discussed in a future meeting.

- **Assignee**: No one assigned yet.

- **Description**:

    The Chatbot screen will provide users with an interactive chat interface to ask questions and receive automated responses. It's a feature that can enhance user engagement and provide quick access to information.

    We need to define the scope and features of the chatbot, to provide a clear direction for development. Need to decide types of queries it can handle, how it interacts with users, and how it integrates with other app features.

- **Tasks**:
    - Research to determine the scope, features, and user needs for the chatbot functionality.
    - Design the chatbot interface.

- **Features**:
    - Display a personalized welcome message when the user first interacts with the chatbot (1st message won't use AI).
    - Offer a set of predefined query options to guide users' interactions.
    - Show profile picture and name in the chat interface, for both the chatbot and the user.

- **Related Issues**:

</details>

<details>
<summary>

#### Onboarding
</summary>

- **Priority**: Low, important for user experience but not a core feature. Will get to it if time allows this sprint.

- **Status**: Not started. Requires planning, design, and database changes.

- **Assignee**: No one assigned yet.

- **Description**:

    The Onboarding process will be an initial questionnaire shown to users after they first register. It will guide users through setting up their income and expenses for the first time and ask questions to understand their financial situation and goals.

    The goal is to provide a smooth and user-friendly experience for new users, helping them understand the app's value proposition and how to use it effectively.

- **Tasks**:
    - Plan and design the onboarding process - what questions to ask, how to guide users through the setup, and what information to collect, flow, etc.
    - Define the database changes needed to support the onboarding process.

- **Features**:
    - For this sprint, only focus on guiding users through adding their income and expenses for the first time in a user-friendly way. No need to implement the full onboarding process yet.

- **Related Issues**:

</details>


<details>
<summary>

#### Language Localization
</summary>

- **Priority**: Low, can be addressed after core functionalities are stable.
- **Status**: 'In Review' after fixing issues from Sprint 2. Needs review to check it works correctly.

- **Assignee**: Hao Yang

- **Description**:

    Language Localization provides support for multiple languages in the app. 

    Our goal is to provide English and Spanish language options initially.

- **Related Issues**:

</details>


<details>
<summary>

#### Profile & Settings
</summary>

- **Priority**: Very low, will be addressed in the next sprint.
- **Status**: Modal to access profile and settings exists but not functional. Only language selection is implemented.

- **Assignee**: Hao Yang

- **Description**:

    The Profile & Settings screen will allow users to view and edit their profile information and app settings.

    It will include options to change user details, manage notifications, and adjust app preferences.

- **Tasks**:
    - Define the scope and determine features.

- **Related Issues**:
</details>

<details>
<summary>

#### Points, Levels, Reward System
</summary>

- **Priority**: Low, other features can still work with basic points system. 

- **Status**: Not started. Will be discussed in a future meeting.

- **Assignee**: No one assigned yet.

- **Description**:

    The Points, Levels, and Reward System will provide users with a gamified experience, rewarding them for using the app and completing tasks.

    Users will earn points for various actions, such as adding income, saving money, completing challenges, and redeeming offers.

</details>

<details>
<summary>

#### Notifications and Reminders
</summary>

- **Priority**: Very low, can be deferred to Sprint 4. No immediate need for this feature.

- **Status**: Not started. Scheduled for Sprint 4.

- **Assignee**: No one assigned yet.


</details>


### 💻 Web Backlog

<details>
<summary>

#### Admin Management

</summary>

- **Priority**: High, one of the last missing features for the web platform.

- **Status**: Was started in Sprint 1 but not completed. Need to check current status and plan for completion.

- **Assignee**: Hao Yang

- **Description**:

    The Admin Management feature allows the platform's administrators to manage newly registered companies. It includes functionalities to list and manage (accept/reject) company registrations.

- **Tasks**:
    - Check the implementation status and database schema for creating and logging in admins. Dependency needed for the Admin Dashboard.
    - Prioritize creating the Admin Dashboard to manage company registrations. Only focus for now.
    
</details>


<details>
<summary>

#### Offers and Challenges Pages
</summary>

- **Priority**: Medium, only needs design which is not a priority.

- **Status**: Finished basic functionality. Missing design.

- **Assignee**: Hao Yang

- **Description**:

    The Offers and Challenges pages allow companies to create offers and challenges for users to engage with.

    Offers are rewards users can redeem with points, while challenges are sponsored goals users can participate in.

- **Tasks**:
    - Refactor design and color scheme to match overall project theme.

- **Related Issues**:
</details>

<details>
<summary>

#### Tracking Clicks, Views, Redemptions/Joins for Offers and Challenges
</summary>

- **Priority**: Medium, important to attract companies to the platform and finish off the web platform.

- **Status**: Not started. Requires work on both app and web.

- **Assignee**: No one assigned yet.

- **Description**:

    Tracking Clicks, Views, Redemptions/Joins for Offers and Challenges is a way to monitor the performance of offers and challenges on the platform. This data can be used to show statistics to companies.

- **Tasks**:
    - Implement system to track performance for offers and challenges in the mobile app first. Maybe refactor database schema.
    - Then, display this data on the web platform.

- **Related Issues**:
</details>


<details>
<summary>

#### Profile & Settings
</summary>

- **Priority**: Very low. Not a priority now, doesn't add much to the platform.

- **Status**: Worked on in Sprint 1, some funcionalities implemented. Need to check missing features. Will be deferred to next sprint.

- **Assignee**: No one assigned yet.
</details>

### 🔗 Integration Backlog

<details>
<summary>

#### Setup SonarQube
</summary>

- **Priority**: To be determined based on team's decision and sprint capacity.

- **Status**: Not started. Need to research and plan.

- **Assignee**: Mihaela Buturuga

- **Related Issues**:

</details>

<details>
<summary>

#### Setup CI/CD
</summary>

- **Priority**: To be determined based on team's decision and sprint capacity.

- **Status**: Not started. Requires research, planning, and likely needs to be done before SonarQube setup.

- **Assignee**: Mihaela Buturuga

- **Related Issues**:

</details>