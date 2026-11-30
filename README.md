# JARVIS for laptop

JARVIS is a free voice assistant for phone and laptop. **This repo is the laptop version**: the web app with the dashboard layout. The phone version is [jarvis](https://github.com/shivangandhi777-source/jarvis). The Windows helper that can work with files on your laptop is [jarvis-companion](https://github.com/shivangandhi777-source/jarvis-companion).

## Laptop layout and looks

On a wide screen (1000 px or more) the app shows a dashboard: a left sidebar (Home, Chat, Apps, Files, Music, Memory, Agents, Skills, Models, Accounts, Connections, Projects, Activity, Settings), a mountain banner with a greeting, and cards. The real JARVIS panels open inside it.

There are six calm, nature-style looks: Fuji Dawn, Swiss Meadow, Iceland Dusk, NZ Still Lake, Japan Autumn and Swiss Winter. A look changes the whole theme (colours, fonts, banner). The look changes daily. The look bar has Next look, Keep this look, pick a look, and All / Light only / Dark only. Your choice is saved in the browser.

## Use it

Open `index.html` in Chrome (or serve this folder over HTTPS). Add your own AI key in Settings. Everything is free and nothing is sent anywhere except to the AI provider you choose.

## Known limits

- Tested in headless Chrome only, not yet on a real laptop.
- Voice, camera, hand tracking and real AI replies need a key and browser permissions on your device, and were not tested here.
- The Windows companion (approvals, files) is a separate app and is not connected to this page yet.

## Screenshots

Home (Swiss Meadow), Apps (Iceland Dusk), Home (Japan Autumn):

![Home, Swiss Meadow](https://github.com/user-attachments/assets/e01f361a-93ff-4eba-97d7-92eb12314420)

![Apps, Iceland Dusk](https://github.com/user-attachments/assets/c4bf7db0-4377-4ce6-bb8c-b050482305db)

![Home, Japan Autumn](https://github.com/user-attachments/assets/3610dfae-3cbe-403e-bfdf-04c2157d8934)

## Files

- `index.html` - the whole app (same file as the phone repo)
- `sw.js` - offline cache
