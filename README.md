# rhythm game 1 (ninew rhythm game!)

A small rhythm game project where you hit notes in time with the music using the arrow keys. The game features **three levels**.

## Demo

[**Play Rhythm Game**](https://uuukye.github.io/rhythm-game-1)

## How to Play

Use the arrow keys to hit the notes in the matching lanes:

| Key | Lane |
|---|---|
| Left Arrow (←) | Left lane |
| Down Arrow (↓) | Center lane |
| Up Arrow (↑) | Right lane |

Press the corresponding arrow key at the right time the note goes to the bottom (the gray rectangle)!

## Development Challenges

One of the most challenging parts of this project was coding **hold notes**.

Unlike regular notes, hold notes require three separate actions to work:

1. **Hit:** Detect when the player first presses the correct key.
2. **Hold:** Track whether the key is being held for the required duration.
3. **Release:** Detect when the player lets go of the key at the correct time.

The release detection was especially difficult to get working. At first, releasing the key wasn't registering properly, but I eventually managed to fix it.

I also made the hold mechanic more forgiving! :D If the player accidentally releases the key for a very short moment during a hold note, it can still count as a successful hold.


## Music Credits

- **First song:** Sourced from a copyright-free music website.
- **Level 3 song:** Created by a friend.

## Screenshot

![Rhythm Game Screenshot](https://github.com/user-attachments/assets/8d0a80a5-9cc5-48ce-b1c6-7e3f417dec81)

---

Thanks for checking out my project!
