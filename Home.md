**These set of 3 utilities enable a non-technical user to generate a complete electronic (fakebook) type songbook, i.e. chords and lyrics.**

**Steps:**

1. Make ChordPro -encoded songs using your text editor.

2. Use gparsnip to create a song's chord over lyric web page (along with other misc. versions of the original file).

3. Use scripts to combine all the song info into one large database (csv).

4. Use gparsley to generate a table of contents of all your songs.

5. If necessary, you can use gturnip to change the key of a song or make stylistic chord substitutions (like CM7 --> CMaj7).

**What makes my ChordPro parser/generator different from the roughly 100 other similar projects out there?**

1. Quality.  Better than commercial-grade.  How do I know?  I tested them and found bugs.

2. Tested.  After my extensive testplan and over 100 complicated song conversion, my program is solid!

3. Features.  Some features unique to this project over others:

  A. Table of Contents Generator (gparsley)

  B. Subtitle auto-generator

  C. Auto-hypemation of lyric words, when necessary.

  D. Meta-tags geared for quality fakebook formatting:

     {c:}, {gc:}, {soh}/{eoh} (headings), #st-comment, {metronome:}, etc. etc.
