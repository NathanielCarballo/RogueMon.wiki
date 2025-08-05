# 🖼 Sprite Asset Strategy

**Approach:** Live fetch + local cache

Starter Pokémon sprites are dynamically loaded using the following approach:

## ✅ Strategy Summary
- Sprites are **fetched live from PokeAPI** via:  
  `https://pokeapi.co/api/v2/pokemon/{name}`
- On first load:
  1. Attempt to load the sprite from `/assets/sprites/{pokemon}.png`
  2. If not found, fall back to PokeAPI’s `sprites.front_default`
  3. Convert sprite to base64 and cache in `localStorage`
- This provides flexibility without requiring a local sprite bundle during early development.

## ⚙️ Integration Details
- Used in: `StarterSelect.jsx`
- Sprite logic lives in: `utils/fetchAndCacheSprite.js`
- Uses browser `localStorage` to cache sprites across reloads

## 🔄 Example Logic
```js
const spriteBase64 = localStorage.getItem("sprite_bulbasaur");

if (!spriteBase64) {
  const data = await fetch("https://pokeapi.co/api/v2/pokemon/bulbasaur").then(res => res.json());
  const spriteUrl = data.sprites.front_default;
  const spriteBlob = await fetch(spriteUrl).then(res => res.blob());

  const reader = new FileReader();
  reader.onloadend = () => {
    localStorage.setItem("sprite_bulbasaur", reader.result);
  };
  reader.readAsDataURL(spriteBlob);
}