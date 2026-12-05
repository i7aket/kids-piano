# Kids Piano

One-hand melodies for kids. Seventeen songs with finger numbers, the song text under
every row of notes, and a Web Audio piano. Single HTML file, no build step.

- Row of note squares, then its line of text, then the next row.
- Words are written whole; the syllable to sing right now turns red.
- Tempo with `-` and `+` buttons, easier than a slider on a phone.
- The keyboard shows exactly the keys the song uses (never fewer than C to G),
  with one shared key size across songs; unused keys are greyed.
- Learn mode: the page listens to a real piano through the microphone. The target
  key blinks, a correct note flashes green and advances, a wrong note lights the
  key you hit in red and says how many keys to move and in which direction.
- Tablets and desktops show two or three full octaves; phones show the song's range.
- Falling snow in the background, skipped under prefers-reduced-motion.
- Keyboard: `1`-`8` or `A S D F G H J K`, space plays and stops.

Songs: Happy Birthday, Little Snowflake, Jingle Bells, We Wish You A Merry
Christmas, Twinkle Twinkle Little Star, Row Row Row Your Boat, Are You Sleeping
Brother John, Rain Rain Go Away, A Ram Sam Sam, The Wheels on the Bus, Itsy
Bitsy Spider, Baa Baa Black Sheep, The Muffin Man, Five Little Ducks, Head
Shoulders Knees and Toes, Three Blind Mice, London Bridge Is Falling Down.

Melodies were checked against published scores (8notes MIDI, makingmusicfun PDF).
Little Snowflake is the right hand of a piano tutorial video
(https://www.youtube.com/watch?v=c84areL8lvM), moved down from D major to C.
Head Shoulders is simplified: F sharp becomes F and the top D becomes C.
We Wish You A Merry Christmas stays in G major as on the piano teacher's sheet:
the black key F sharp, the top D, and its own finger number on every note.

Live: https://i7aket.github.io/kids-piano/
