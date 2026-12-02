# Software Requirements Specification

## 1. Project overview

**Project:** Cybersecurity faculty website  
**Institution:** E|C Engineering College Bishkek  
**Document status:** Initial requirements, based on stakeholder answers  
**Source template:** `docs/SRS-template.md` was not present in the project, so this document uses a standard SRS structure without inventing unavailable requirements.

## 2. Purpose

The website will present the Cybersecurity faculty to prospective students and their parents and encourage eligible visitors to apply to E|C Engineering College Bishkek.

## 3. Target audience and roles

### 3.1 Prospective students

Students in grades 9, 10, and 11 from Kyrgyzstan, Central Asia, and other relevant regions.

### 3.2 Parents

Parents researching the faculty, its opportunities, and the application process for their children.

### 3.3 Website administrators

Not defined yet. No administrator interface is included in the current scope.

## 4. Languages

The website must support:

- Russian;
- Kyrgyz;
- English.

The content will be prepared using AI. The exact translation workflow and content approval process are not defined yet.

## 5. Site structure

The first version should include the following content areas:

1. Introduction to cybersecurity: what it is and why it matters.
2. Career paths, jobs, and opportunities in cybersecurity.
3. Student achievements.
4. What awaits students during the course.
5. Application window/form.

The achievements area should display **“Coming soon”** until real achievement content is available.

## 6. Functional requirements

### 6.1 Application form

The website must provide an application form with these required fields:

- name;
- surname;
- lastname/patronymic;
- age;
- grade/class;
- school;
- email address, including providers such as iCloud or Yahoo;
- phone number;
- region.

All listed fields are required.

### 6.2 Form validation

The form must validate all fields. At minimum, validation must confirm that required fields are not empty and that the email and phone values use valid formats. Exact validation rules are not defined yet.

### 6.3 Successful application state

After a successful application submission, the website must display a confirmation window with the message equivalent to **“You successfully applied.”**

### 6.4 Application delivery

Application data should be delivered through email or another agreed channel and WhatsApp. The exact receiving email address, WhatsApp number, and integration method are not defined yet.

## 7. Content requirements

No final content, photographs, college description, programme details, staff information, or achievement data are currently available.

Content must explain:

- the purpose and value of studying cybersecurity;
- possible jobs and career opportunities;
- what students can expect from the course;
- how to apply.

Until source content is supplied, unavailable facts must not be presented as real information.

## 8. Visual and UX requirements

- Preserve the existing neon, retro-futuristic cybersecurity visual style from `cybersecurity.html`.
- Make the site usable on desktop and mobile screens.
- Provide clear navigation to the cybersecurity information, achievements, course expectations, and application form.
- Make the application call-to-action visible and easy to find.
- Provide a language switcher for Russian, Kyrgyz, and English.

## 9. Out of scope for version 1

The following features are explicitly excluded:

- user profiles;
- payment methods or online payments;
- entrance exams or online testing;
- student schedule;
- news section;
- contacts and contact information;
- learning management or course delivery;
- administrator dashboard, because no administrator requirements were provided.

## 10. Technical requirements

No specific technical restrictions were provided. The implementation technology, hosting, analytics, application backend, storage, and deployment process remain undecided.

## 11. Open questions and unknowns

- What exact email address receives applications?
- What WhatsApp number or integration receives applications?
- Should the email field be collected in the initial form only, or in a separate step after the confirmation window?
- What are the exact college programme facts, duration, tuition, admission requirements, and course outcomes?
- What achievements should be shown when real content is available?
- Who owns the content approval process for AI-generated text?
- What validation rules should apply to age, class, region, phone, and email?
- What technology and hosting environment will be used?

## 12. Acceptance criteria for the initial website

- A visitor can understand that the site promotes the Cybersecurity faculty at E|C Engineering College Bishkek.
- Students and parents can find information about cybersecurity, jobs, opportunities, and the course experience.
- The site is available in Russian, Kyrgyz, and English.
- The achievements area shows “Coming soon” when no real achievements are available.
- A visitor can complete the application form using all required fields.
- Invalid or empty required fields are identified before submission.
- A successful submission displays the agreed confirmation message.
- The excluded features are not presented as available functionality.
