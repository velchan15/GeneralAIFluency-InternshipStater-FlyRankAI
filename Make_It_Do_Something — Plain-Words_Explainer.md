# Make It Do Something — Plain-Words Explainer

**Name:** Evelyn Anastasia  
**Live Feature URL:** https://anstevelynnn.web.app/#contact  
**Dynamic Feature:** Working Contact Form backed by Firebase Cloud Firestore (Free Tier)

---

## What a Backend Is

A static website (HTML, CSS, and basic JavaScript in the browser) is like a printed brochure: visitors can read it, click links, and view photos, but the page itself cannot remember anything or save information sent by visitors.

A **backend** is the behind-the-scenes service running on remote servers that handles things the browser cannot do safely on its own — such as storing data permanently, processing requests, and keeping records accessible to the site owner later. In my portfolio, I use **Firebase Cloud Firestore** (on Firebase's free Spark tier) as a managed backend database instead of building and maintaining a custom server from scratch.

---

## What My Feature Does

My portfolio includes a working **Contact Form** ("Send a Message") where visitors — such as recruiters, collaborators, or fellow students — can enter their name, email, subject, and message directly on the website. Instead of just opening an email app or doing nothing, the form validates the input and saves the submission into my private Firestore database so I can read and reply to it later.

---

## How the Data Flows (Step by Step)

1. **User Input (Frontend / Browser):** A visitor fills out the form fields (`Full Name`, `Email`, `Subject`, `Message`) in `index.html` and clicks **Send Message →**.
2. **Client-Side Validation (`firebase.js`):** Clicking the button runs the `sendMsg()` function. First, it checks that the required fields (`name`, `email`, and `message`) are not empty. If something is missing, it stops and shows an error message immediately without touching the backend.
3. **Sending the Request:** While the data is being sent, the button temporarily disables itself and changes to `"Sending..."` to prevent accidental duplicate submissions. JavaScript then calls Firestore's `addDoc()` function, packaging the form fields together with a server-generated timestamp (`serverTimestamp()`) and a status flag (`isRead: false`).
4. **Storing in the Backend (Cloud Firestore):** Firebase receives the request over HTTPS and writes a new document inside the `messages` collection of my Firestore database (`anstevelynnn`).
5. **Confirmation Back to the User:** Once Firestore confirms the write succeeded, my page displays `"✔ Message sent! Evelyn will reply soon."` and clears the input fields. If the connection fails, the `catch` block shows an error message instead of failing silently.

---

## Evidence of Live Working Test

- **Live URL:** https://anstevelynnn.web.app/#contact
- **Firestore Document ID:** `CJTzOxoqQCqZ2cMSJ3aY` (collection: `messages`, Firebase Spark free tier)
- **Screenshot 1:** Confirmation message displayed on the live site after submitting a real test message.
<img width="1024" height="640" alt="image" src="https://github.com/user-attachments/assets/8deaac57-218a-4619-ac3e-ed3fd8cae372" />

- **Screenshot 2:** The saved test document appearing in Firebase Console → Cloud Firestore → `messages` collection with the submitted fields and server timestamp.
- <img width="1024" height="640" alt="image" src="https://github.com/user-attachments/assets/3c0dd353-a5db-414b-b131-e5e205cc7e84" />
