<img width="898" height="718" alt="image" src="https://github.com/user-attachments/assets/d535e58a-061e-4e85-9d79-86be9da63bd6" />

### Notes:
- **BattleScreen.jsx** is the central UI component responsible for rendering the battle interface and capturing user actions (like selecting a move).
- When a move is selected, the frontend sends a request to the Flask backend (typically via `fetch()` or `axios`) to resolve the battle logic.
- **battle_engine.py** handles the core battle mechanics: damage calculation, status effects, and turn resolution.
- The backend responses with updated game state -- such as remaining HP, status messages, and animations to display.
- The frontend **does not** calculate battle results. It only renders what the backend decides, ensuring consistency and security.
- Consider using a standardized response format (e.g. JSON with keys: `new_hp`, `message_log`, `status_flags`) to make integration more predictable.
- Future extensions ideas:
	- Add animations before and after the turn resolution.
	- Include turn queue logic or multi-player synchronization in `battle_engine.py`.