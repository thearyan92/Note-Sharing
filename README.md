# NoteShare - Share Your Notes!

NoteShare is a web application that allows users to share their notes with others and interact with fellow users through a built-in chat feature. With NoteShare, you can easily create, manage, and share your notes while **connecting with like-minded individuals**.

## Features

- **User Profiles:** Every user gets their own profile where they can view and manage their notes, as well as see their activity and engagement on the platform.

- **Note Sharing:** Share your notes with the community to help others learn more about the topic.

- **React on Notes:** Like and comment on shared notes to engage with the community.

- **Note Management:** Organize your notes with titles and descriptions for easy retrieval.

- **Chat with Other Users:** Engage in **real-time conversations** with other users through the built-in chat feature.

- **Privacy and Security:** All user data is encrypted and handled with strict confidentiality.

## How to Use NoteShare

1. **Sign Up / Log In:** Create an account or log in using your email and password.

2. **Create a Note:** On the home page, click "Upload Note." Enter your note, description, title, and upload URL.

3. **Explore Shared Notes:** Browse and search for notes shared by other users using filters like tags, categories, or popularity.

4. **Chat with Users:** Click the "Chat" button, search for a user, and start a one-on-one conversation.

5. **Manage Your Notes:** Edit, delete, or update your notes from your profile.

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript, React.js  
- **Backend:** Node.js, Express.js  
- **Database:** MongoDB  
- **Real-time Communication:** WebSockets

## Installation

To run NoteSharing locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/notesharing.git
Install dependencies:

bash
Copy
Edit
# Frontend
cd NoteSharing/frontend
npm install

# Backend
cd ../backend
npm install

# Socket
cd ../socket
npm install
Set up your MongoDB database and update the .env file in the backend directory.

Update the following:

BASE_URL in frontend/src/requestMethods.js

Socket EndPoint in frontend/src/pages/messenger/messenger.jsx

Start the development servers:

bash
Copy
Edit
# Backend
npm start

# Socket
cd ../socket
npm start

# Frontend
cd ../frontend
npm start
Open http://localhost:3000 in your browser to use NoteShare.