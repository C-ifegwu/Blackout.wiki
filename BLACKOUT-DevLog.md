Welcome to the Blackout wiki!
BLACKOUT DevLog

Team: Eseosa Kay-Uwagboe Pascal and Chibueze Victor Ifegwu
Repo: github.com/C-ifegwu/Blackout

BLACKOUT is a VR game set in a Lagos neighbourhood during a total blackout. You can’t see anything. You send out a sonar ping, and for a moment the echo outlines the streets, stalls and walls around you. Using sound alone, you have to find your way through the market and back streets to the radio tower and bring the power back before dawn. This log covers the project from the first idea to the public build.

7 Nov 2026: Kickoff, the idea and splitting the work

Posted by Eseosa

The idea started with something every Nigerian knows: NEPA takes light, and suddenly your own street feels like a strange place. We wanted a VR game where darkness isn’t just a look, it’s the actual challenge. That gave us the core mechanic: you can’t see, so you have to listen.

We split the work into three tracks:

Track 1, Experience and Accessibility (Victor): menus, captions, comfort settings, Quest build pipeline
Track 2, World and Sonar: the city layout and how the ping reveals it
Track 3, Puzzles and Monsters: relays to restore, things in the dark to avoid

The most useful thing we did that day was agree on shared hooks before writing any code: one GameSettings file, one captions file, and one CityController.PowerOn event that everything listens to. That meant we could work separately without breaking each other’s work.

Reflection: Splitting by track rather than by feature meant we each owned something complete. The risk was that the pieces wouldn’t fit together at the end, which is why we fixed the shared hooks up front.



8 Nov 2026: Repo up, Track 1 complete

Posted by Victor

Set up the repo and the Unity 6 project today. It uses URP, with OpenXR configured for Quest (commits 424befa, 18cc7b7).

Track 1 went in as one big push (a9f09b7):

World-space UI so menus work in the headset, not just on a flat screen
Captions for every sound and voice line, with direction hints
Comfort settings: snap/smooth turn, vignette, brightness, reduce flashing, high contrast
Game flow states (title → playing → paused → end)
Quest 2 build tooling plus a headset test sheet (a55f71b)

Added UI sounds from Kenney’s CC0 packs and a licence table to track every asset (5185f3d, 6a8ffed).

Reflection: Accessibility is a lot easier to build in on day one than to bolt on at the end. Because the game is about sound, captions with direction (“left”, “behind you”) are essential, not optional. Deaf and hard-of-hearing players need to be able to play too.


12 Nov 2026: First playable, city, sonar and monsters

Posted by Victor

Got the first playable version together (d62810b):

City block layout with a relay route that leads to the radio tower
Sonar ping that reveals geometry around the player
Monsters with three settings: Normal, Gentle, Off (so anxious players can still finish)
Lantern you can cover to hide from monsters
“Beat the Dawn” timed mode
City relight sequence when the last relay is fixed

Reflection: Getting it playable end to end mattered more than making it pretty. Once you could walk from start to tower, we could see what was actually fun and what wasn’t.


12 Nov 2026: Integration, two projects become one

Posted by Eseosa

This was the hardest day. Victor had a solid playable base, and I had been building the look and the story separately: the sonar reveal shader, the night market and the characters Kemi and Baba Tunde. We needed one game, not two.

We decided to keep Victor’s systems (relays, monsters, lantern, dawn mode) as the base and fold my work on top:

A custom Reveal shader where the ping travels outwards as a ring and lights edges as it passes
The night market as a winding route through stalls
Kemi and Baba Tunde’s story told through voice and captions along the way

I also restructured the project to keep it clean: a flat folder layout, everything cut down to 12 scripts using events (observer pattern) so they don’t depend on each other directly, and the placeholder shapes replaced with CC0 Poly Haven models, textures and real recorded audio. Merged through pull requests #1 and #2.

Reflection: The shared hooks from 7 Nov paid off here. Because both halves already used GameSettings, the same captions file and PowerOn, the merge was mostly moving pieces into place rather than rewriting them.


13 Nov 2026: Voices, fixes and playtesting

Posted by Eseosa

Morning was about getting it feeling right:

Added 20 voice lines and a narrator using Nigerian English voices, so the city sounds like Lagos
Fixed menu clicks not registering in VR (the UI input module was on the old input system)
Fixed an audio bug and added a caption panel toggle
Removed jumping, because it wasn’t needed and caused comfort issues

Then we playtested, and the main feedback was clear: it was too easy to see. Ambient light and constant sound echoes meant you barely needed the ping. So we:

Made the world much darker
Made sound sources echo only when the ping reaches them, so you have to ping to find your way
Expanded the city with new maze districts to the north and south, so the route to the tower is longer
Fixed Quest controllers not showing by turning on the Touch, Touch Plus and Touch Pro interaction profiles

Commits 46315e7 to e231713.

Reflection: Playtesting showed that we had been making the core mechanic optional. Making the world darker felt risky, but it made the ping the most important thing you do, which was the whole idea from day one.

