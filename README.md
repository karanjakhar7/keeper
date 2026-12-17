# Keeper

A small React app for composing and deleting notes. It stores the notes in component state. Reloading the page clears them.

## Try it locally

The original project uses React 16, Material UI 4 and react-scripts 3.2. With a compatible Node environment, run `npm ci` and then `npm start`.

Create two notes with different titles, delete the first and confirm the second is still visible. Reload to check the in-memory behavior. See `src/components/App.jsx` for the add and delete handlers and `src/components/CreateArea.jsx` for the composer.
