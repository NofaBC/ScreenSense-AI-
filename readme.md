ScreenSense AI™

Your Eyes for the Digital World

ScreenSense AI™ is an interactive accessibility prototype designed to demonstrate how AI could help blind and visually impaired users understand digital screens, identify important information, detect urgency or suspicious content, hear clear explanations, and receive step-by-step guidance through common online tasks.

It is designed as the digital-world companion to VisionWing™, creating a broader accessibility ecosystem:

VisionWing™ helps users understand the physical world.

ScreenSense AI™ helps users understand the digital world.

Together, they represent One Guardian Across Two Worlds.

Interactive Prototype: Screen analysis, alerts, memory, risk detection, and guided actions are simulated for demonstration purposes.

Product Vision

Digital information is often visually complex, time-sensitive, and difficult to interpret quickly. Bills, healthcare messages, government notices, financial alerts, forms, email, and account portals can contain important details that are easy to miss.

ScreenSense AI™ demonstrates a future accessibility assistant that could:

Understand the purpose of a webpage or digital screen

Identify important dates, amounts, notices, and required actions

Explain information in clear, plain language

Detect possible scam or phishing indicators

Prioritize bills, deadlines, health messages, and account issues

Speak summaries through browser-based voice synthesis

Guide users through forms and digital tasks

Remember non-sensitive preferences and trusted portals

Personalize guidance based on the selected user profile

Complement physical-world accessibility tools such as VisionWing™

Prototype Features

Screen Assistant

The main Screen Assistant allows users to select and analyze realistic simulated digital screens.

Each analysis can identify:

Page type

Source and demo domain

Trust status

Important information

Due dates

Currency amounts

Urgency level

Possible risks

Missing or unclear information

Recommended next actions

Simulated Screen Library

The prototype includes ten demonstration experiences:

Utility bill

Health portal message

Suspicious email

Government benefits portal

Login page

Complex online form

Email inbox

Online banking alert

School portal

Video or media page

Users can also paste sample text into the analysis area to test the deterministic classification and extraction engine.

Deterministic Analysis Engine

The prototype uses JavaScript-based rules to identify common patterns such as:

Bills and payment notices

Health-related messages

Government notices

Forms and validation errors

Banking alerts

School deadlines

Login pages

Suspicious or high-pressure language

Dates and deadlines

Currency amounts

Required actions

No external AI API is required.

Voice Interaction

ScreenSense AI™ uses the browser's native speech capabilities where available.

Supported functions include:

Speak screen summaries

Read important information

Stop, pause, resume, or repeat speech

Adjust speech speed and volume

Run typed voice-style commands

Use browser speech recognition where supported

Example commands:

“What is on this screen?”

“What is important?”

“Read the due date.”

“Is this suspicious?”

“What should I do next?”

“Save this deadline.”

“Guide me.”

“Stop.”

Important Alerts

The alerts system demonstrates how ScreenSense AI™ could prioritize:

Bills

Deadlines

Health messages

Government notices

Financial alerts

Security risks

Education-related actions

Personal reminders

Alerts can be reviewed, completed, dismissed, read aloud, saved to memory, or reopened in the related simulated screen.

Scam and Risk Warnings

Suspicious content can trigger a calm, accessible warning that explains:

Why the sender or domain may be suspicious

Whether the message creates artificial urgency

Whether passwords, payments, gift cards, or sensitive information are requested

Whether a link appears unrelated to the organization

What safer action the user should take next

The prototype uses cautious language and does not claim certainty unless the evidence is conclusive.

Guided Tasks

The Guided Tasks area includes step-by-step workflows for:

Reviewing and paying a bill

Understanding a health portal message

Completing an online form

Reviewing important emails

Checking a suspicious message

Finding a government-benefits deadline

The prototype does not submit forms, make payments, or perform real transactions.

Memory

ScreenSense AI™ can store non-sensitive demonstration information in the browser, including:

Important contacts

Trusted websites and portals

Saved deadlines

Account nicknames

Speech preferences

Summary detail preferences

Alert priorities

Frequently used tasks

The prototype does not store passwords, Social Security numbers, payment-card numbers, medical diagnoses, or authentication codes.

Demo Profiles

The prototype includes fictional profiles that change recommendations and personalization:

Maria — older adult with low vision

David — blind professional who prefers concise summaries

Jamal — college student with a visual impairment

Custom Profile — user-created demonstration profile

Profile changes can affect:

Greeting

Speech style

Suggested screens

Trusted portals

Alert priorities

Remembered contacts

Recommended actions

Accessibility

ScreenSense AI™ was designed to demonstrate serious accessibility principles, including:

Semantic HTML

High-contrast interface

Large readable text

Adjustable text size

Strong keyboard focus indicators

Large touch targets

Screen-reader-friendly labels

ARIA live regions

Keyboard shortcuts

Skip-to-content navigation

Accessible modal behavior

Reduced-motion support

Dark mode

Responsive mobile layout

Text paired with icons

Voice feedback where supported

Keyboard Shortcuts

Alt + H — Home

Alt + S — Screen Assistant

Alt + A — Important Alerts

Alt + T — Guided Tasks

Alt + M — Memory

Alt + V — Voice Center

Alt + R — Read current summary

Escape — Stop speech or close an open modal

VisionWing™ Integration

ScreenSense AI™ is positioned as the digital accessibility companion to VisionWing™.

VisionWing™

Physical-world assistance:

Objects

Signs

Hazards

Surroundings

Navigation context

Printed information

ScreenSense AI™

Digital-world assistance:

Websites

Forms

Emails

Portals

Bills

Alerts

Online tasks

One Guardian Across Two Worlds

A future connected ecosystem could allow a user to move between physical and digital information more seamlessly.

Examples:

VisionWing™ reads a printed medical letter, and ScreenSense AI™ helps explain the related online portal.

VisionWing™ identifies a utility bill in the mail, and ScreenSense AI™ reviews the online account and due date.

VisionWing™ identifies a government-office sign, and ScreenSense AI™ guides the user through the related online form.

This integration is conceptual and is not active in the prototype.

Technology

The prototype is built as one self-contained file:

index.html

Technologies used:

HTML5

CSS3

Vanilla JavaScript

Browser Speech Synthesis API

Optional browser Speech Recognition API

Local Storage

The prototype does not require:

A backend

A database

Firebase

Authentication

An API key

Node.js

npm

A build process

Browser-extension permissions

Operating-system screen-capture permissions

Run Locally

Download or clone the repository.

Open index.html in a modern browser.

Use Chrome or Edge for the best voice-feature support.

No installation or configuration is required.

git clone <repository-url>
cd <repository-folder>

Then open:

index.html

Data Persistence

The prototype uses localStorage to preserve demonstration settings and activity after refresh.

Stored data may include:

Selected profile

Accessibility settings

Speech preferences

Saved alerts

Alert statuses

Memory items

Completed guided tasks

Current demo screen

Conversation history

Trusted portals

Users can reset the demo, clear saved memory, export data, or import previously exported demonstration data.

Privacy and Safety

This prototype:

Does not capture the user's real screen

Does not access private email

Does not log in to websites

Does not collect account credentials

Does not store passwords

Does not submit forms

Does not send messages

Does not make payments

Does not perform financial transactions

Does not provide medical interpretation

Does not diagnose scams with certainty

Does not replace a screen reader

Does not replace human assistance

ScreenSense AI™ supports understanding and navigation. It does not replace professional, financial, medical, legal, security, emergency, or accessibility assistance.

Important information should always be independently confirmed before action is taken.

Prototype Limitations

The current prototype uses fictional screens and deterministic JavaScript rules. It does not monitor or control the user's actual operating system, browser, applications, email, financial accounts, or online portals.

A production version may require carefully reviewed integrations with:

Approved browser accessibility technologies

Screen-capture systems

OCR and computer vision

AI language and reasoning models

Secure user authentication

Permission-based browser or operating-system services

Privacy and consent controls

Encrypted storage

Human escalation and trusted-contact workflows

Any future implementation should undergo accessibility, privacy, security, legal, and platform review.

Intended Audience

ScreenSense AI™ may be relevant to:

Blind users

People with low vision

Older adults with visual limitations

People with cognitive or reading difficulties

Caregivers

Accessibility specialists

Healthcare organizations

Educational institutions

Government agencies

Financial institutions

Nonprofits serving visually impaired communities

Technology companies developing inclusive digital services

Product Positioning

ScreenSense AI™ — Your Eyes for the Digital World

ScreenSense AI™ demonstrates how AI could help make digital information more understandable, actionable, and accessible.

It is not intended to replace existing assistive technologies. Its purpose is to show how future AI systems could add contextual understanding, prioritization, plain-language explanation, memory, risk awareness, and task-level guidance to the accessibility experience.

About NOFA AI Factory

ScreenSense AI™ is a prototype developed as part of the NOFA AI Factory, an innovation ecosystem focused on designing practical AI solutions, tools, assistants, and digital experiences for businesses, organizations, and real-world human needs.

Learn more:

NOFA AI Factory: https://nofaaifactory.com

NOFA Business Consulting: https://nofabusinessconsulting.com

Status

Current stage: Interactive prototype

The prototype is intended for:

Product demonstrations

User-experience validation

Accessibility discussions

Partnership conversations

Stakeholder feedback

Future product planning

It is not a production accessibility service.

Trademark Notice

ScreenSense AI™, VisionWing™, NOFA AI Factory™, and related product names are trademarks or claimed marks of their respective owner.

License

All rights reserved unless a separate license is added to this repository.

Copyright © 2026 NOFA Business Consulting, LLC.
