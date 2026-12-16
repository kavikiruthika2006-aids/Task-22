# Task-22
Internship
# ♿ Accessibility Fixes – Student Registration Form

A React-based Student Registration Form developed to identify, verify, and fix web accessibility issues using AI assistance and accessibility testing tools.

This project demonstrates how AI can help identify accessibility problems and how those findings can be verified using axe-core, Lighthouse, and manual accessibility testing.

## 📌 Project Overview

| Details | Description |
|---|---|
| Project Name | Accessibility Fixes |
| Task Number | Task 22 |
| Application | Student Registration Form |
| Frontend | React |
| Programming Language | TypeScript |
| Styling | Tailwind CSS |
| Accessibility Testing | axe-core |
| Audit Tool | Lighthouse |
| Testing Framework | Vitest |
| AI Assistance | ChatGPT |

## 🎯 Objective

The main objective of this project is to develop a sample web application, identify accessibility problems using AI, verify the findings using actual accessibility tools, and implement appropriate fixes.

The project follows five stages:

1. Initial Accessibility Audit
2. Verification of AI Findings
3. Classification of Accessibility Issues
4. Implementation of Accessibility Fixes
5. Final Accessibility Testing

## 📝 Application Description

The Student Registration Form allows students to enter their personal and academic information through a web interface.

The form includes:

- Student Name
- Email Address
- Phone Number
- Date of Birth
- Gender
- Department
- Address
- Submit Button

The application is designed to demonstrate common accessibility issues and their solutions.

## ⚠️ Initial Accessibility Problems

The application initially contains intentionally introduced accessibility issues.

| No. | Accessibility Issue | Description |
|---|---|---|
| 1 | Missing Form Labels | Input fields without proper labels |
| 2 | Poor Colour Contrast | Difficult-to-read text and backgrounds |
| 3 | Missing Alt Text | Images without alternative descriptions |
| 4 | Keyboard Navigation | Some elements are difficult to access using a keyboard |
| 5 | Incorrect Heading Hierarchy | Improper heading structure |
| 6 | Missing Error Messages | Validation errors are not accessible |
| 7 | Poor Focus Indicators | Keyboard focus is difficult to identify |

These issues are included in the initial version to demonstrate the accessibility audit process.

## 🔍 Accessibility Audit Tools

The following tools are used to identify and verify accessibility issues.

### 1. AI Assistance – ChatGPT

- Inspect the application structure.
- Identify potential accessibility problems.
- Suggest appropriate improvements.
- Help classify findings.

### 2. axe-core

- Detect accessibility violations.
- Check form labels.
- Identify contrast issues where supported.
- Detect missing image alternative text.
- Verify accessibility rules.

### 3. Lighthouse

- Perform accessibility audits.
- Generate accessibility scores.
- Identify common accessibility problems.
- Compare initial and final audit results.

### 4. Manual Testing

- Test keyboard navigation using Tab and Shift + Tab.
- Test Enter and Space key interactions.
- Verify visible focus indicators.
- Inspect form labels using screen-reader accessibility tools.

## 🔎 Accessibility Verification

AI findings are checked against actual testing results before classification.

Each finding is documented with:

- AI-suggested issue.
- axe-core verification.
- Lighthouse verification.
- Manual testing results.
- Confirmation status.
- Severity level.
- Recommended correction.

An issue is classified as a false positive only after proper verification.

## 🛠️ Accessibility Improvements

The following improvements are implemented to address confirmed issues.

| Initial Problem | Implemented Fix |
|---|---|
| Missing labels | Added properly associated form labels |
| Poor contrast | Improved text and background contrast |
| Missing alt text | Added meaningful alternative text |
| Keyboard problems | Improved keyboard accessibility |
| Incorrect headings | Used semantic heading hierarchy |
| Missing error messages | Added accessible validation messages |
| Poor focus indicators | Added visible focus styles |

### Accessibility Best Practices

- Use semantic HTML elements.
- Associate labels with form controls.
- Use ARIA attributes only when necessary.
- Provide meaningful image descriptions.
- Maintain visible keyboard focus.
- Ensure accessible colour contrast.
- Provide clear form validation feedback.
- Make interactive elements keyboard accessible.

## 📊 Before and After Audit

The project contains separate reports for the initial and final accessibility audits.

| Audit Stage | Expected Outcome |
|---|---|
| Before Fixes | Accessibility issues identified and recorded |
| AI Audit | Potential issues suggested |
| Verification | Findings checked using tools and manual testing |
| After Fixes | Confirmed issues addressed |
| Final Audit | Remaining issues documented |

**Note:** Actual axe-core violations, Lighthouse scores, and test results must be added after executing the audits. No test results or compliance claims are assumed.

## 📁 Project Structure

```text
Task_22_Accessibility_Fixes/
│
├── README.md
│
├── src/
│   ├── App.tsx
│   └── components/
│       └── RegistrationForm.tsx
│
├── tests/
│   └── accessibility.test.tsx
│
├── docs/
│   ├── initial_audit.md
│   ├── ai_findings.md
│   ├── verified_findings.md
│   ├── accessibility_fixes.md
│   └── final_audit.md
│
├── reports/
│   ├── before_audit.md
│   └── after_audit.md
│
├── learning_notes.md
└── ai_usage.md
```

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd Task_22_Accessibility_Fixes
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Application

```bash
npm run dev
```

Open the local development URL displayed in the terminal.

## 🧪 Testing Instructions

### Run Automated Tests

```bash
npm run test
```

### Run Tests in Watch Mode

```bash
npm run test -- --watch
```

### Run Lighthouse Audit

Start the application and execute:

```bash
npx lighthouse http://localhost:5173 --view
```

### Run axe-core Tests

```bash
npm run test
```

The accessibility test suite should include checks using axe-core.

### Manual Keyboard Testing

1. Open the Student Registration Form.
2. Press Tab to navigate through the fields.
3. Press Shift + Tab to navigate backwards.
4. Check whether every interactive element receives keyboard focus.
5. Verify that focus indicators are clearly visible.
6. Test form submission and validation messages.

## 📚 What I Learned

Through this project, I learned:

1. Fundamentals of web accessibility.
2. Importance of accessible form labels.
3. How to identify colour contrast problems.
4. Importance of alternative text for images.
5. How to improve keyboard navigation.
6. How to use semantic HTML and ARIA attributes.
7. How to perform accessibility testing using axe-core.
8. How to audit applications using Lighthouse.
9. How to test React applications using Vitest.
10. How AI assistance can support accessibility auditing and debugging.
11. Why manual accessibility testing is important.

## 🤖 AI Usage Disclosure

**AI Tool Used:** ChatGPT

AI assistance was used during the development of this project for:

- Identifying potential accessibility issues.
- Reviewing React and TypeScript components.
- Suggesting accessibility improvements.
- Understanding WCAG accessibility principles.
- Generating accessibility test cases.
- Debugging application issues.
- Preparing audit reports and documentation.

AI-generated findings were intended to be verified using axe-core, Lighthouse, and manual testing before being classified as confirmed issues or false positives.

## 🎓 Project Outcome

This project demonstrates a practical approach to identifying and improving web accessibility using AI assistance and established accessibility testing tools.

It highlights the importance of creating inclusive web applications that can be accessed by users with different abilities and interaction methods.

**Final Status:** To be confirmed after successful implementation, automated testing, and manual accessibility verification.

**Important:** Passing automated accessibility tests does not guarantee complete WCAG compliance. Further manual and assistive-technology testing is necessary.

---

⭐ If you find this project useful, consider giving the repository a star!
