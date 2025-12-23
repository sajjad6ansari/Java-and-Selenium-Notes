# Software Testing & Selenium Notes



## 1. Introduction to Software Testing

### What is Software Testing?

Software testing is the process of evaluating a software application to identify bugs or defects.

**Main Goal:**

* To find defects and ensure the release of a **quality product** to the customer or client.

**Approaches:**
There are two main ways to perform testing:

1. **Manual Testing** – Testing without tools.
2. **Automation Testing** – Testing with the help of tools.



## 2. Manual Testing & Its Challenges

**Definition:**
Manual testing is the process where a tester manually executes test steps on the application software without the help of any automation tools.

### Challenges in Manual Testing

Manual testing becomes time-consuming and inefficient, especially during **Retesting** and **Regression Testing**.

### A. Retesting

**Definition:**
Executing the same test case or test steps multiple times with different sets of data.

**Example (Login Screen):**

* Valid username + valid password
* Valid username + invalid password
* Blank username and password

**Challenge:**

* Repeating the same steps for hundreds of users manually requires a huge amount of **time** and **effort**.



### B. Regression Testing

**Definition:**
Regression testing ensures that recent code changes (bug fixes or new features) have not affected existing functionality.

**Development Cycle Concept:**

* Software is released in **builds** or **cycles**.

**Cycle 1:**

* Tester tests the application and reports bugs.

**Cycle 2:**

* Developer fixes the bugs and may add new features.

**Tester’s Responsibilities in Cycle 2:**

1. Verify the bug fix (**Retesting**).
2. Test **dependent or impacted functionalities** to ensure existing features are not broken.

**Challenge:**

* As the application grows, the number of regression test cases increases.
* Executing all these test cases manually within short deadlines becomes impractical.



## 3. Automation Testing

**Definition:**
Automation testing is the process of performing testing activities with the help of automation tools to execute test cases.

### How Automation Testing Works

1. Start with a **manual test case** written in English.
2. Convert the manual steps into an **automation test script**.
3. Automation tools cannot understand English instructions.
4. Tools understand only **programming languages**.
5. Testers write instructions using supported languages such as **Java, Python, or C#**.
6. The automation tool reads the script and performs actions automatically on the **Application Under Test (AUT)**.

**Important Note:**

* You do not need to be a software developer.
* However, learning a programming language (commonly **Java**) is mandatory to work with automation tools effectively.



### How Automation Solves Manual Testing Challenges

| Manual Testing Challenge | Automation Solution                                                                                                                                                                 |
|  | -- |
| **Retesting**            | Test data is stored in external sources like Excel or databases. Scripts loop through multiple data sets automatically without manual effort.                                       |
| **Regression Testing**   | Previously passed test cases are automated. On every new build, scripts are executed quickly to validate existing functionality, while manual testing focuses only on new features. |



## 4. Introduction to Selenium

### What is Selenium?

Selenium is a **web-based automation tool** (technically, a library) used to automate web applications.

**Key Points:**

* Developed by **Jason Huggins** in 2004 at ThoughtWorks.
* It is **open source** and free to use.
* Community-driven and highly customizable.
* Supports **only web applications**.



### Types of Applications in the Market

1. **Web Applications**

   * Accessed through a web browser.
   * Requires an internet connection.
   * Examples: Amazon, Gmail, Facebook.
   * **Selenium supports ONLY this type.**

2. **Desktop Applications**

   * Installed directly on the operating system.
   * Examples: MS Word, Notepad, Calculator.
   * **Not supported by Selenium.**

3. **Mobile Applications**

   * Installed on mobile devices.
   * Examples: WhatsApp, Instagram.
   * **Not supported by Selenium.**



## 5. Selenium Advantages & Limitations

### Advantages of Selenium

1. **Open Source & Free** – No license cost.
2. **Cross-Platform Support** – Works on Windows, macOS, Linux, and Unix.
3. **Cross-Browser Testing** – Supports Chrome, Firefox, Edge, Safari, and Opera.
4. **Multiple Programming Languages** – Java, Python, C#, Ruby, JavaScript.
5. **Third-Party Integrations** – Easily integrates with testing frameworks and tools.



### Selenium Limitations & Solutions

| Limitation                    | Solution                                                   |
| -- | - |
| No desktop automation support | Use **AutoIT**, **Sikuli**, or **Robot API**               |
| No built-in reporting         | Use **TestNG** or **Extent Reports**                       |
| No Excel support              | Use **Apache POI** for Excel handling                      |
| Captchas & Graphs             | Cannot be automated; usually disabled in test environments |



## 6. Selenium Components & Versions

### Selenium Components

1. **Selenium IDE**

   * Record-and-playback tool.
   * Mainly used for learning and prototyping.

2. **Selenium WebDriver**

   * Core component for automation.
   * Used for writing robust, code-based test scripts.
   * **Primary focus in real-time projects and training.**

3. **Selenium Grid**

   * Used for parallel execution.
   * Executes tests on multiple browsers and machines simultaneously.

4. **Selenium RC (Remote Control)**

   * Deprecated and no longer used.



### Selenium Versions

* **Selenium 1.x** – IDE and RC (Firefox only).
* **Selenium 2.x** – Introduction of WebDriver.
* **Selenium 3.x** – Improved stability and IDE support for Chrome.
* **Selenium 4.x** – Latest version with W3C standardization, enhanced Grid, and relative locators.



## Next Steps

* Learn **core Java concepts** required for Selenium.
* Practice manual test cases before automating them.
* Move towards Selenium WebDriver hands-on practice.
