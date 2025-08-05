<img width="1672" height="636" alt="image" src="https://github.com/user-attachments/assets/40f386fe-82ce-4519-97ee-5470a9725355" />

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