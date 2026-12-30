# ChatApp build plan

A simple chat web app for college students. React + Vite + Tailwind. No backend: sample data comes from a JSON file and changes are saved in localStorage, so messages do not travel between devices.

## Pages

| Page | Path | What it does |
|---|---|---|
| Login | `/login` | Enter a name (demo login, no password) |
| Chat List | `/` | Recent chats with last message |
| Chat Window | `/chat/:id` | Read and send messages |
| Contacts | `/contacts` | Search contacts and open a chat |
| Profile | `/profile` | View and edit your name |
| Settings | `/settings` | Clear chats and log out |

## Folder structure

```
src/
  components/   reusable parts
  pages/        one file per page
  data/         seed.json
  utils/        storage.js
  App.jsx       routes
  main.jsx      entry point
  index.css     Tailwind
docs/
  wireframes/
```

## Component list

- `Navbar`: links between pages
- `SearchBar`: filters contacts
- `ContactItem`: one contact row
- `ChatItem`: one row in the chat list
- `MessageBubble`: one message
- `MessageInput`: text box and send icon button
- `EmptyState`: shown when there is nothing to list

## Data model

```json
{
  "contacts": [{ "id": "c1", "name": "Priya" }],
  "messages": [
    { "id": "m1", "contactId": "c1", "from": "them", "text": "Hi!", "time": "2026-12-30T10:00:00Z" }
  ]
}
```

localStorage keys: `chatapp_user` and `chatapp_messages`.

## Build order (3 hours a week)

| Week | Task |
|---|---|
| 1 | Setup and GitHub |
| 2 | Plan and wireframes |
| 3 | Install Tailwind and React Router |
| 4 | Page layouts and Navbar |
| 5 | Sample data and Contacts page |
| 6 | Contact search |
| 7 | Chat List page |
| 8 | Chat Window and message bubbles |
| 9 | Send messages |
| 10 | Save history in localStorage |
| 11 | Demo login and logout |
| 12 | Profile and Settings |
| 13 | Mobile layout and accessibility |
| 14 | Testing and bug fixes |
| 15 | README, deployment and demo |

## Risks

| Risk | What to do |
|---|---|
| Adding too many features | No group chat, calls or file sharing |
| Expecting real messaging | Call it a demo; a backend is future work |
| Chats lost when browser data is cleared | Accept for this version |
| Broken data in localStorage | Show an error message with a Reset button |
| Falling behind | Do Profile and Settings last or simplify them |

## Decisions

| Topic | Decision |
|---|---|
| After sending | An automatic sample reply appears after a second or two |
| Empty message | Show the warning "Please type a message first." |
| Phone layout | Chat list and chat window stay side by side; the list shows initials only |
| Clear chats | Ask "Are you sure?" first |
| Sending | Send icon button only, with aria-label "Send message" |
| Damaged saved data | Show an error message with a Reset button |
