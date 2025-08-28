# User Registration Form

## 📌 Project Description
This project implements a **semantic HTML5 user registration form**.  
It demonstrates **proper form structure, accessibility, semantic grouping, validation, and repository documentation** as required by the assignment.

The form is divided into **four major sections**:
1. Personal Information  
2. Contact & Address Information  
3. Preferences & Interests  
4. Feedback & Additional Information  

No CSS styling is included since the focus is on semantic HTML and functionality.

---

## 🎯 Purpose of the Form
The form is designed to collect structured information from users in a professional and accessible way.  
It covers:
- Personal details (name, age, gender, profile photo)  
- Contact details (email, phone, address)  
- Preferences & interests (hobbies, education, favourite color, password setup)  
- Feedback & additional info (personal bio, source of referral, resume upload, agreements)  

---

## 📂 Repository Structure
your-repo-name/

└── index.html # Main HTML form implementation

└── README.md # Documentation about the project

---

## 🛠 Implementation Notes
- **HTML5 semantic structure**: Sections grouped with `<fieldset>` and `<legend>`.  
- **Accessibility**: Used `<label>` with `for` attributes linked to input `id`s.  
- **Variety of inputs**:
  - Text inputs (first name, last name, etc.)
  - Number input (age)
  - Radio buttons (gender)
  - File uploads (profile photo & resume)
  - Dropdowns (`<select>` for country, education level, source)
  - Checkboxes (newsletter, terms, privacy policy, interests)
  - Color picker (favourite color)
  - Date input (date of birth)
  - Textarea (about yourself)
- **Validation**:
  - Required fields (e.g., first name, email, age, terms & privacy checkboxes)
  - Password confirmation check with real-time feedback
  - Word count validation for "Tell us about yourself" (minimum 200 words)

---

## 🚀 How to Use
1. Clone/download this repository:
   ```bash
   git clone https://github.com/Nextofkins/semantic-html-form-implementation.git

2. Open index.html in any modern web browser.

3. Fill out the form:
   
- Complete all required fields.
  
- Ensure passwords match.
  
- Write at least 200 words in the "Tell us about yourself" section.
  
- Upload required files if necessary.
  
- Agree to Terms & Privacy policy.

4. Click Register to submit or Clear Form to reset.

---

## ✅ Standards & Best Practices

- Follows HTML5 standards

- Emphasizes semantic structure

- Includes accessibility best practices

- Repository is well-documented with this README file

