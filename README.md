# Lili and the golden doors

![Chloe, Kay and Ben in front of a castle in the clouds](cover.jpg)

**A magical adventure, brought to you by Kay!**

Five monster kings have locked the golden doors. Explore the gardens in the sky, find the golden keys, beat the kings and help Lili get back to her family.

This is a free browser game for children in grades 2 to 4. It works on computers, tablets and phones, with nothing to install.

## Play the game

**https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/**

You can also download `index.html` and open it in a browser. The game works without internet.

![Stage 4, the Snowy cloud garden, and stage 5, the Crystal castle garden](gameplay.jpg)

## How to play

1. **Explore!** Run around the sky garden.
2. **Fight!** Throw things at the monsters. Throws aim at the nearest monster.
3. **Search!** Peek inside the bushes. One hides the golden key, in a new place every time.
4. **Win!** Beat the monster king and open the golden door.

| Action | Computer | Phone or tablet |
|---|---|---|
| Walk | Arrow keys | Arrow pad |
| Throw | A (hold to keep throwing) | A button (hold to keep throwing) |
| Pause | P or Esc | Pause button |
| Sound on or off | M | Sound button |

## The five stages

| Stage | Garden | King | Hits per monster | Hits to beat the king | Watch out for |
|---|---|---|---|---|---|
| 1 | Morning garden | King Grumblepuff | 1 | 12 | One ball at a time |
| 2 | Sunset orchard | King Wobblejam | 2 | 20 | Three balls at a time, and monsters hiding in bushes |
| 3 | Moonlight garden | King Stormhorn | 2 | 28 | Balls in all directions |
| 4 | Snowy cloud garden | King Frostbite | 3 | 36 | Cold balls that make Lili slow |
| 5 | Crystal castle garden | King Emberwing | 3 | 46 | A fast dash after he stops and shakes |

## Help along the way

- **Mia**, Lili's friend, flies in at random times to help.
- A **golden butterfly** shows the way if the key is hard to find.
- **Hearts** drop from some monsters and bushes.
- If Lili loses all her hearts, the stage starts again with one extra heart.
- Lili starts stage 4 with at least 6 hearts and stage 5 with at least 7.

Beaten monsters turn into flowers. After the last door there is a picture story about Lili and her family.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game: code, drawings, sounds, fonts and cover picture |
| `cover.jpg`, `gameplay.jpg` | Pictures for this page only |
| `README.md` | This page |

## Put it online with GitHub Pages

1. Upload all the files to a public repository.
2. Open **Settings**, then **Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Choose the **main** branch and the **/ (root)** folder, then save.
5. After a few minutes, open the link and add it to the "Play the game" part above.

## Change the game

Open `index.html` in a text editor and search for these words:

| Search for | What you can change |
|---|---|
| `const STAGES` | Stage names, colours, number of monsters and bushes, speed and strength |
| `const LILI` | Lili's hair, skin, dress and shoes |
| `const TIPS` | The hint before each stage |
| `const STORY` | The words of the family story |

The game is plain HTML, CSS and JavaScript, with no build step. Characters and gardens are drawn by code on a canvas, and the sounds are made with the Web Audio API.

## Privacy

The game has no ads and no accounts, and it collects no personal information. It saves only the stage reached and the sound setting, in the player's own browser.

## Credits

- Brought to you by **Kay**, with **Chloe** and **Ben** on the cover.
- Fonts: [Andika](https://fonts.google.com/specimen/Andika) and [Baloo 2](https://fonts.google.com/specimen/Baloo+2), both under the SIL Open Font License.
