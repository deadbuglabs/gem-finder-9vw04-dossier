# Gem Finder 9vw04 — Dossier and Letter to the Author

Work by Trevor — @deadbuglabz, Deadbug Labs — on the 9vw04 Bitcoin puzzle by @GemfinderOfX (announced 21 December 2024).

**Read it where you like:**

- **Google Doc (letter):** https://docs.google.com/document/d/1mttssDUcPDp3GwGjh7KC_OuzUZ1vZp2Ux4lbe9_t3wI/edit?usp=drivesdk
- **Full lead dossier (web):** https://deadbuglabs.github.io/gem-finder-9vw04-dossier/dossier.html
- **Essay PDF:** https://muse.ai/files/686117381258889/1164595559655522/39vjt4qz04ivnx9uls62fbpe/gem-finder-9vw04-essay.pdf
- The full dossier is also in this repo as `dossier.html`.

**Status, 6 December 2026:** unsolved. Prize 2,020,760 sats, re-verified live 9:12 p.m. CST, unmoved. Every concrete construction on file is closed; the only open lead is the author's reply. The letter below is the complete record.

---

A letter to the author  ·  Gem Finder 9vw04

# Am I close - and
where would you
point me next?

The full work on your puzzle: what I verified, every lead I tested and closed, and the one route that is still open - your reply. I am not asking for the answer. I am asking whether the road I am on is the road you built.

**To:** @GemfinderOfX

**From:** Trevor - @deadbuglabz, Deadbug Labs

**Date:** 6 December 2026

**Subject:** Your 9vw04 puzzle, announced 21 December 2024

Dear Gem Finder,

I have been working on 9vw04 properly - not guessing at it, and not skimming it. I transcribed the grid cell by cell, checked every hint you posted in order, and tested each method those hints name, in code, against your public key. Almost everything I tried came back empty, and I want you to see exactly how empty, because the pattern of what failed is itself information. If one person was really close, as you said on 21 November, I would like to know whether any part of what follows is the part they got right.

This letter is the whole dossier in one place: the verified facts first, then the hints and the path I took with each one, then the closed work with its counts, and finally the questions and next routes. Everything in it was checked the same way - a candidate counted only if the key it produced derived your compressed public key and your address exactly. Nothing else counted, however good it looked.

**Status, plainly:** unsolved. Prize re-verified live at 9:12 p.m. CST on 6 December 2026 - balance 2,020,760 sats, unmoved. No candidate I have ever generated - in well over a million tested - has matched, and no checksum-valid Wallet Import Format (WIF) string has ever been produced from characters taken from your grid. Every concrete construction on file is now closed; the only open lead left is your reply.

## The puzzle, as I verified it before testing anything

| Item | Verified value |
|---|---|

| Prize | 2,020,760 sats (0.0202076 BTC), unspent since 28 November 2024. Re-verified live at 9:12 p.m. CST on 6 December 2026 via mempool.space: funded 5,081,908 sats, spent 3,061,148 sats, tx_count 4, balance 2,020,760 sats, unmoved. |

| Address | bc1qr5mssp6snmduqp9enx4dzmcxvk7qw83lceyy2v |

| Public key | 039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b |

| Announcement | 21 December 2024, status 1870319691295764655: “Everything for the private key can be found within this message.” The key is a WIF. |

| Mask | ******9vw04********************9vw04 |

| Mask positions | 36 characters. 9vw04 occurs at positions 7-11 and 32-36 (counting from 1), 25 apart, with 26 asterisks. A WIF is 51 or 52 characters, so the mask is shorter than the thing it describes. |

### The grid is 525 digits, and only the digits carry anything

Your image is 21 rows of 50 characters: 1,050 characters, 525 letter-and-digit pairs. I extracted the digits by slicing the image into cells and clustering the templates, then checked the result against an eye reading. The two methods disagreed in exactly 1 of 525 cells - row 13, where the eye read 0 and the template read 2 - and an enlarged crop proved the template right. A second disputed cell, row 7, was settled the same way from a crop: the digit is 3. The transcription below is the one every test in this letter used.

```
9382054196270315874936287 0459362704813620491578263
1970485362179405283614795 2836270495103682179402538
6407195286394170365281942 7036853047216502973148631
5297406835192746318025974 8631527049631852706394158
2740683152790463185274039 6158274963052874130692517
4083651279840352641730529 6182473950615287403962147
3058162479385026147935026 4813752960471385260426937
0521483659720481357962415 0364827036295174802635924
1730568194273605148276309 5214703682159473602581473
2609531487026315947520638 1427306519832574603817259
6403127406581936257403286
```

The letters are a fixed 26-letter cycle - TUVWYZROBMJKHLXQNPACDEFGIS - repeating with zero mismatches in 525 pairs. A cycle that never varies carries no information: any construction built from the letters alone is a function of position, not of a secret. Colour is the same story. Measured cell by cell, colour is decided entirely by the letter: O is grey, M and G are blue, N is lavender, the remaining letters are white, and the digits are pink. So the grid’s entire information content is its 525 digits.

Those digits are not random, and they are not a constant. No digit repeats within a distance of three - at the first three lags the match rate is exactly zero, which for random digits would happen with probability around one in 10^24. Digits tend to come back after about ten steps: the return gap averages 9.98, and the match rate at lags around 10, 20 and 29 runs at 0.15 to 0.21 against 0.10 for chance. The string is not the digits of pi, e, a square root, or a logarithm, and no linear recurrence fits it. It reads as digits generated to look random - drawn with a no-repeat rule and a pull back toward recent digits. That matters for how I read your puzzle: filler like that points away from “the digits are the key, read directly” and toward “the digits select or transform something.” I tested both readings. Both are covered below.

## I followed every hint in the order you gave it

You said every word is a clue and everything you wrote has a reason. I took that literally, and worked the hints as instructions rather than decoration.

| When | What you said | What I did with it |
|---|---|---|

| 21 Dec 2024 | “Everything for the private key can be found within this message.” | Treated the post, the grid and your later hints as one message. Nothing outside it ever survived checking. |

| 22 Dec 2024, 4 Jan, 13 Jan 2025 | “I don’t really like rainbows” - later confirmed as “a hit” | Read it three ways: rainbow tables, excluding the rainbow-coloured cells, and the word itself as key material. All three tested; see page 4. |

| 1-2 Jan 2025 | “All the clues are in the post”; all five characters of 9vw04 “appear 2 times in the private key example” | Built the mask literally, then under every substitute character the WIF alphabet allows. See page 5. |

| 4 Jan 2025 | “Sometimes you just need to look in the mirror” | Mirrored, reversed and rotated streams, then Atbash - the mirror cipher - in both of its forms. Closed 6 December; see page 7. |

| 5 Jan 2025 | “The small thing everybody has overlooked so far” | Hunted for a single misread cell, a single overlooked character, a hidden file detail. The transcription is correct and the images carry no hidden data; see page 4. |

| 9 Jan 2025 | “Nope just your Brian”; “the spelling is incorrect on purpose” | Read “Brian” as a hand-solvable puzzle - no heavy machinery in the decode itself - and tested the Brian-to-brain letter swap as a mapping. |

| 13 Jan 2025 | Daniel Shanks, creator of baby-step giant-step: “trust me that’s very important here” | Ran baby-step giant-step (BSGS) everywhere a range or a stride could be justified, and built the small, hand-sized discrete-log version your “just your Brian” hint suggests. See page 5. |

| 1 Mar 2026 | “Every Nth character has something to say” - a fixed-interval skip cipher | Swept every interval, every offset, twenty reading orders. See page 4. |

| 16 Nov 2026 | The repeated character is a zero, “not an ‘o’, and yes it appears as is in the WIF” | Tested the zero, the letter o, and every other reading the WIF alphabet permits, at every position. |

| 21 Nov 2026 | “1 person was really close”; “technically not ‘correct’”; “not taking things at face value” | Took the concession seriously: the mask as a picture of the format, not a literal substring. That is now my leading reading - and it is one of my questions to you. |

| 24 Nov 2026 | The rainbow table photograph with a plate marked #; “the main thing is utility of the repeated hints”; “a little bit of understanding with math would be helpful” | Viewed at full size: a rainbow-coloured table, the furniture, with a plate. Wordplay for rainbow tables and hashing, not data. The arithmetic readings were run over the grid. |

| 27 Nov 2026 | BINGO reaction to solver1998: the 0 in 9vw04 may stand for one decimal character. Confirmed live by direct read of your with_replies timeline 6 Dec, 8:55 and 9:05 p.m. CST: status 2126384850781475133, 27 Nov 12:37 p.m., no text, Larry David BINGO GIF, 8 replies, 1 like, 994 views. | Expanded the target from 9vw14 alone to the full family 9vw14 to 9vw94 and re-swept everything. See page 7. |

Two images closed as wordplay once looked at: the rainbow video is 60 frames of one static rainbow over clouds, and the 1 March spiral carries no text. The readings they point to were tested on the grid itself.

## Closed work I: streams, skips, ciphers and encodings

The largest family was your March hint: a skip cipher, taking every Nth character. A plain skip over the mixed stream cannot even spell 9vw04 - with an odd interval the output alternates digit and letter, and with an even interval it is all one kind, while 9vw04 is digit, letter, letter, digit, digit - so I swept the digit stream, the letter stream and the pair stream separately, in twenty reading orders: row-major, column-major, each reversed, rows reversed, rotated 180 degrees, snake rows and columns, spiral in and out in both directions, and both diagonals.

- **Skip cipher, exhausted.** Intervals 2 to 1,050, every starting offset: 5,943,010 skip sequences, 198,404 windows screened. Earlier passes had only covered intervals up to 59 and outputs of WIF length; this sweep closed the long-output intervals too. Zero checksum-valid WIFs, zero anchors.

- **Mirror readings.** 23 mirrored streams, 34,427 windows, skips to 59, plus the mirror streams inside the full sweep above. Your own words mirrored - tweet text reversed by word and by character, hashed - also produced nothing.

- **Colour and letter selections.** Every colour class alone and in combination, every single letter’s digits, parity classes, rows and columns as numbers, row and column combinations, and blocks of 13, 26 and 52 digits: 5,182 candidates in one pass, 29,425 windows in another, 1,095 more under the corrected non-rainbow extraction. None matched. This also closes the “exclude the rainbow” reading: the non-rainbow cells, extracted properly, do not hold the key.

- **Hashes and brainwallets.** SHA-256, double SHA-256 and SHA-512 of the grid, the tweet text, hint words, phrases from the post, your handle, and 462 sixty-four-character windows of the digit string: over 1,000 candidates in the first pass, thousands more as phrase-and-grid combinations later. None matched. The tweet text hashed as true UTF-8 bytes is now a completed test in its own right: 90 candidates across two runs - 72 candidates (24 texts by 3 hashes) plus 18 candidates hashing the exact posted bytes (curly apostrophe U+2019, ≈ U+2248, the arrow U+2B07 U+FE0F) as true UTF-8 - 0 hits. See page 8.

- **Caesar, Vigenere and the alliance’s ideas.** All 26 Caesar shifts on letters and all 10 on digits (93,002 windows). Vigenere with 16 keywords taken from the puzzle itself, encrypting and decrypting, over letters, digits and the mixed stream (26,817 windows). A solver’s cyclic mapping from the alliance chat turned out to be a clean +16 rotation on a 36-symbol alphabet - I verified his three examples, then tested all 36 rotations. Square and matrix reshapes of the stream - 25 by 42, 42 by 25, 30 by 35, 35 by 30 - read every way (14,765 windows). Pascal’s triangle and Fibonacci intervals, walks steered by colour as compass directions, and spiral walks at Fibonacci steps: 15,135 candidates. All zero.

- **Forensics.** All three images - the grid, the table, the Shanks meme - have no hidden data: no metadata beyond a standard colour profile, nothing after the end of the JPEG data, no readable strings, and least-significant-bit planes that are ordinary JPEG noise. The “small overlooked thing” is not in the files, and it is not a misread cell.

- **The other public work.** The one public repository for your address generates demonstration WIFs from colours; I re-implemented its methods without running its code and tested 1,764 candidates. Its grid is corrupted - 545 digits against your 525, diverging at the eighth digit - and its two claimed results contradict themselves. It is not a near miss; it is noise.

One number runs through all of this and I want to put it to you directly, because it is the strongest result I have: across roughly 700,000 WIF-length windows screened from grid-derived characters, **not one was ever checksum-valid**. A correct stream should eventually produce valid windows. Its complete absence says the stream or the mapping that makes your WIF has not been found yet - by me, and, as far as the public record shows, by anyone.

## Closed work II: the mask, the ranges and the discrete log

### The mask cannot be literal - so I tested every way it could be nearly literal

A WIF is written in Base58, an alphabet with no 0 and no capital O. So 9vw04 cannot appear in a WIF as written, and neither can 9vwO4. You confirmed the character is a zero, confirmed it appears as it is, and then conceded the claim is “technically not correct” and that the puzzle is about not taking things at face value. I treated those three statements as one clue and tested every substitute the alphabet allows - Q, o, D and 8 in place of the 0 - at your positions 7-11 and 32-36, then at the complement positions, then, in a dedicated sweep, at *every* placement a pair of anchors 25 apart can occupy in a 51- or 52-character WIF: 727,408 anchor candidates over twelve streams and eight mappings. Zero were checksum-valid. The grid’s characters cannot fill a WIF around that anchor at any offset. That is why my leading reading is now that the mask shows the *shape* of the answer - a motif, twice, 25 apart - rather than its literal characters.

### Shanks, taken seriously and taken by hand

Baby-step giant-step needs a range, and no range has ever been published - by you or by anyone. Within that limit I ran everything a range could honestly be built from. The key is not small: a direct scan to 5,000,000 found nothing, and BSGS excludes everything below 10^12. It is not within 2^39 either side of any grid-derived integer - the digit string as a decimal, as hex, reversed, or as a colour number. It is not a multiple of any grid stride - the digit string, the letter groups, 26, 525 - with a quotient below 2^40, in 26 separate strided searches, including searches offset from the digit string and the combined letter groups. Ten “low-word” searches, keyed on the bottom 160 bits of the grid numbers, also missed.

Your “just your Brian” hint suggests the intended discrete log is small enough to do by hand, so I built that version too. I factored all 21 row numbers - none is prime - and solved the discrete logs their small factors allow: 934 problems in the decimal version, 604 solved, every solution tested as a key, a skip interval and an offset. The letter and colour version solved 5,251 more. The only prime that appears as a leading digit segment is 93,820,541, from the first eight digits, and its solutions were tested too. Nothing held. The one piece left unbuilt is a discrete log modulo the rows’ large prime factors with a solution at or above 10^12 - that needs a full search to about 2^41, and a solution that size would no longer be a hand calculation in any case.

### Your two signatures, and how the digits were made

Your address has spent twice, in October 2021 and November 2024. The two signatures use different randomness - there is no reuse to exploit - and I verified both signatures against your public key, so the arithmetic path is sound. The signing secret is not small (scanned to 5,000,000), not grid-derived (63 candidates tried), and not below 10^12 by BSGS. The key is also not the signatures’ own values, nor any sum, difference or exclusive-or of them.

Finally, the generation story. If your 525 digits were produced by a seeded random generator, the seed might be recoverable. I fitted the standard generators - Python’s Mersenne Twister to seed 10,000,000, the common linear generators, xorshift, Java’s generator, NumPy’s PCG64, and the JavaScript, Rust and Go generators - under three different versions of the no-repeat rule. The best any of them managed was a match of seven leading digits, which is exactly what chance predicts for that many seeds. No seeded generator on that list made your digits.

## How the dead ends moved the search - the thinking, in order

Read as a list, the closed work looks like brute force. It was not. Each attempt was chosen because the one before it had failed in a specific way, and each failure narrowed what the answer could still be.

### First thought: the digits are the key, read directly

The simplest reading of “everything is in this message” is that the 525 digits encode the key themselves - as a decimal number, in chunks, hashed. I tried it first because it needs no extra parameter. It failed completely, and the digit statistics explained why: a string generated with a no-repeat rule is not how anyone writes down a key. *Lesson: the digits are material a method acts on, not the key.*

### Second thought: a method selects the key - so find the method in the hints

Your hints name methods, so I followed them literally and in order: every Nth character (the skip), look in the mirror, exclude the rainbows. The skip was the most promising because you named it last and most specifically - but a plain skip cannot even spell the motif, which forced the sweep onto separate digit, letter and pair streams, and then onto every reading order a grid admits. When 5.9 million sequences produced not one valid WIF, the failure stopped being about the interval. *Lesson: if every interval and every order fails, either the mapping after selection is wrong, or there is no selection. Test the mappings next, not more intervals.*

### Third thought: the mapping is the missing step

So the same streams went through Caesar, Vigenere, Atbash, the alliance’s +16 rotation, letter-to-Base58 maps and colour orders. This is where the checksum fact emerged: zero valid WIFs, ever, from grid characters - across 700,000 tries, even accident should have produced some. *Lesson: the problem is upstream of the mapping. Something about the source - the anchor, the frame, or the stream’s identity - is assumed wrongly.*

### Fourth thought: question the anchor everyone is anchored on

That forced the mask itself under the microscope. The Base58 paradox - no 0, no O - had been treated as a quirk; treated as evidence, it says the anchor cannot be literal, and your own “technically not correct” agrees. Testing every substitute at every placement was not pedantry: it was the only way to know whether the anchor was wrong in its character, its position, or its existence. It was wrong in its existence, at least for every stream I have. *Lesson: drop the anchor as a requirement. Search anchor-free - which is exactly what a range search is.*

### Fifth thought: if there is no anchor, there must be a range

That is why Shanks became the main line: BSGS intervals, strides, low-word slabs, and then - because “just your Brian” says the intended version is hand-sized - the small discrete logs. Each range was built from a grid number, because an invented range proves nothing. All missed, informatively: *the key does not live near any number the grid obviously names.* Either the range is named somewhere unrecognised, or BSGS is a metaphor for a two-part construction. The combined-half versions were built and missed too.

### Sixth thought: check the assumptions underneath everything

Two background assumptions could have poisoned every run: a misread grid, and a too-narrow target. Both turned out to be live risks in opposite ways. The grid survived re-extraction and crops - solid. The target did not: the BINGO reading showed every gate, mine included, had silently assumed the digit 1. Widening to all nine motifs and re-sweeping was the cheapest high-value run in the whole hunt, and it still returned zero - which is why I now trust the zero. *Lesson: what remains is not a bigger search. It is a missing fact.*

That is the honest shape of it: direct encoding, selection, mapping, anchor, range, generation - six ideas, each killed by a test its predecessor made necessary, not by a hunch. The seventh idea is the one I cannot generate from inside the grid. It has to come from you, or from the one solver you called close.

## The last sweep: your BINGO widened the target ninefold

On 27 November a solver proposed that the 0 in 9vw04 stands for a single decimal character, and asked how 9vw04 could appear in a WIF when the grid has no lowercase letters. You answered with a BINGO reaction and nothing else after 24 November. I read that as confirmation, and it exposed a real blind spot in all of my earlier work - mine and, I suspect, everyone’s: every gate and every sieve had only ever accepted 9vw14, the digit 1 in that position. A correct key carrying 9vw24 through 9vw94 would have been thrown away silently.

The arithmetic is exact. Writing each motif as a Base58 number, the nine targets are 101,054,563 plus 58 at a time:

| Motif | Residue mod 58^5 | Motif | Residue | Motif | Residue |
|---|---|---|---|---|---|

| 9vw14 | 101,054,563 | 9vw24 | 101,054,621 | 9vw34 | 101,054,679 |

| 9vw44 | 101,054,737 | 9vw54 | 101,054,795 | 9vw64 | 101,054,853 |

| 9vw74 | 101,054,911 | 9vw84 | 101,054,969 | 9vw94 | 101,055,027 |

On 6 December I closed that blind spot and the three leads that were still open with it. All four runs finished the same day, all with zero hits:

- **The nine-residue re-sweep.** 331,549 candidates in 5.6 seconds - the full digit string and its reverse, the digit string with the one disputed-style variant at pair 158, the string with the four special letters removed, both definitions of the combined special-letter stream, all rows, columns and 210 row pairs, windows of 48 to 52 digits, bit-slices of the whole number, hashes and modular reductions - screened against all nine residues and against a slot gate widened to accept 9vw1 through 9vw9. Zero sieve passes, zero gate passes, zero public-key matches. I sanity-checked the gate on 20,000 random keys first, so the zero is real.

- **Atbash, both mirrors.** Your 4 January mirror hint, paired with a solver’s 1 December observation that Atbash was the one cipher she had not tried. Both forms - each letter replaced by its alphabetical opposite, and each position reflected inside your 26-letter cycle itself - over twelve reading orders: 70,752 WIF windows, 240 skip sequences, 34,200 numbers. Zero of everything.

- **Variable-step walks - the “three types of jumps.”** Instead of a fixed interval, walks that step by the digit they are standing on, by that digit plus one, forward and backward, stopping or wrapping, plus mirrored walks and fixed, paired and alternating jump patterns: 196,875 walks, 332,157 distinct candidates checked against your public key. Zero.

- **Samar’s range-plus-offset theory.** From the alliance chat, 5 December: the 36-character mask is only about 186 bits in Base36, far short of a 256-bit key, so what you posted is a range plus an offset, not the key. I built it exactly as stated - 110 Base36 anchors (every uniform fill, the block bounds, the midpoint, shifted 50-character frames, grid-derived fills) combined with 226 offsets from the grid and from hashes of your clue phrases, added and subtracted: 49,610 candidates, each checked against all nine residues, the widened gate, and your public key directly. Zero.

A combined script re-ran the re-sweep and the Atbash variants together - 72,271 further candidates, zero - so the merged space is closed as well. Two further leads were closed the same evening, after those four runs. They are on the next page.

## The last sweep, part two: the Kryo video and the exact tweet bytes

After the four runs above, two leads were still on file. Both were closed that same evening, 6 December, with zero hits. With them, every concrete construction on file is closed.

### The KryoTutorias video, in full

The video is KryoTutorias, 3 January 2025, 6 minutes 8 seconds, 3,014 views, on youtube.com/watch?v=ZVqCO1ZCHus. I pulled it twice, independently: the full Portuguese transcript (292 timed cues), all 22 comments including nested replies, and 720p frames. Every method he shows was tested in code against your public key.

- **Diagonal alignment.** 1,619 private-key candidates, 197 WIF windows screened. Zero hits. His repeated-column observations are real but are the triangular truncation of the aligned grid, not a pattern in the key.

- **The missing-digit claim - refuted.** Every one of the 21 rows contains all 10 digits; no digit is missing in any row. “66” occurs 0 times in the digit string.

- **The Lorenzogamer1988 hidden message.** Hash-tested as given, with no derivation supplied by its author. Zero hits.

- **Caesar - cifra_personalizada.** 1,222 candidates, 47 WIF strings. A first run used a misread texto with digits 0/3 and V/W swapped; the correct texto is the plain 25-letter cycle “TUVWYZROBMJKHLXQNPACDEFGI”, and the reproduction is CXDYYEVPKSLRHOYVVWELGKHOP. Zero hits.

- **Vigenere - with a correction.** A first run used password “9vw04”. The on-screen Senha field at 05:42, in a 720p frame, actually reads “abc”. Re-run with “abc”: cycle-26 encrypt TVXWZBRPDMKMHMZQORADFEGIIT, decrypt TTTWXXRNZMIIHKVQMNABBEEEIR. Zero hits.

- **Full-grid per-cell Caesar.** Every letter shifted by its own paired digit, forward and backward, row-major and column-major: 19,384 WIF windows screened, 0 sieve passes, 0 gate passes, 0 valid WIFs.

- **Image hashes.** MD5 of puzzle.jpg is 890a0c58acdd3d5fe67e3afe028d7462 - exactly the value in his terminal. His image file is byte-identical to ours, so no difference in the grid explains a difference in result. Hex-character ideas from his notes (positions unspecified; the canonical construction was tested, 8 candidates) and the mystery notes string 1B53T6U2V7W0Y4Z9R5O1B4, which matches no grid reading, also produced nothing.

Combined Kryo total: 1,619 + 1,222 + 59 = **2,900 private-key candidates, 197 + 47 WIF strings plus 19,384 WIF windows, 0 hits**. In a December 2025 comment Kryo himself calls the challenge “pura enrolacao” - pure stalling - and points to bitcoinpuzzles.io; he claims no closeness anywhere in the video or the comments. The “really close” attribution therefore rests solely on your 12 January 2025 reply to the video share - a strong inference, not an author-confirmed naming of Kryo.

### The tweet text as true UTF-8 bytes

The last untested construction on file was hashing the tweet text as its exact posted bytes. That is now done: 24 texts by 3 hashes (SHA-256, double-SHA-256, SHA-512[:32]) = 72 candidates, plus 18 candidates hashing the exact posted bytes - curly apostrophe U+2019, ≈ U+2248, arrow U+2B07 U+FE0F - as true UTF-8. **90 candidates in total, 0 hits.**

What is left needs information only you, or one other solver, can supply. That is the rest of this letter.

## What is left, and what I am asking you

I am not writing to report a crack, and I am not writing to ask you to hand over the key. I am writing because the remaining routes all run through a fact only you hold, and because you have answered precise questions before - the zero, the BINGO - with a single word or a single image that changed the work. Five questions, each answerable that briefly, would do it again.

### Five questions

- **1. Is the mask a picture of the format, or a literal anchor?** My tests say the grid’s characters cannot fill a WIF around 9vw04 - or Q, o, D, 8 in its place - at any position, in any stream I have. If the mask is a format demonstration, as your “technically not correct” suggests, say so, and the anchor hunt ends for everyone still running it.

- **2. Was the close person KryoTutorias, and close in what?** The dive on his video is now complete: full Portuguese transcript, 292 timed cues, all 22 comments including nested replies, and 720p frames, and every method he shows was tested computationally - 2,900 candidates, 0 hits. He claims no closeness anywhere and, in December 2025, calls the challenge “pure stalling”. You replied to his video share on 12 January 2025 - “He’s close ngl” - and said on 21 November that one person was really close. ByteBoss asked you at the time whether “close” meant how he read the grid or what he did with the characters, and you never answered. That distinction is the whole fork in my work: reading order, or transformation. Which part of what he showed was close?

- **3. Does the first character question have an answer?** The alliance has had a question open since before 5 December: does the WIF’s masked first section begin with K or with L - the compressed-WIF alternatives? A one-letter answer prunes half the remaining frame.

- **4. Is there a range, and does a hint name it?** Every BSGS run I can justify is done and empty. If Shanks is “very important,” the range it works over has to come from somewhere in the message. Is the range in the post, in a hint, or in the grid - and have I already computed the number that names it without recognising it?

- **5. Is the stream geometric at all?** I have exhausted rows, columns, snakes, spirals, diagonals, mirrors, colour orders, letter orders and digit-value orders, plus walks driven by the digits themselves. If the WIF is hidden in a single post, as one of your hint readings suggests, is the sequence the grid at all - or is it the text of a post, read in a way whose first character can be 5, K or L? My post-text sweeps found no window that can even begin a WIF, which is why I ask rather than assume.

## Possible next routes, in the order I will take them

- **Your reply.** Highest value by a wide margin. Any one of the five answers above re-opens a concrete, testable construction the same day.

- **The KryoTutorias route - closed.** Transcript and comments pulled in full, every method he shows tested computationally in full: 2,900 candidates, 197 + 47 WIF strings plus 19,384 WIF windows, 0 hits. He denies closeness himself and calls the challenge pure stalling. This route is closed unless you name the part you called close - that is question 2.

- **The alliance record, kept current.** The full chat history - 134 messages, 7 September to 5 December 2026, with no earlier messages in existence - has been read and every lead in it tested. I will keep watching it, and your profile, on the running monitor; your 27 November BINGO was found via that running monitor, confirmed live by direct read of your with_replies timeline, and it changed the sieve within hours. The 15-minute hint monitor and the puzzle-hunt watch are still running.

- **The large-factor discrete log.** The only unbuilt construction left: discrete logs modulo the row numbers’ large prime factors, for solutions at or above 10^12. It is expensive and, on your “just your Brian” hint, probably not the intended path - so it waits behind the three routes above unless you point at it.

- **Nothing unbounded.** I will not grind a 2^256 search, brute-force WIF space, or run BSGS without a justified range. Those are not routes; they are noise, and they would not honour the puzzle you built.

You wrote in February: “The Bitcoin is still there. All the clues are too. Grind.” I have ground - the counts in this letter are the grinding, and I will keep going on the routes above. What I am asking for is not less grinding. It is one steer, in the style you have given steers before, so the next million candidates are aimed at the lock you actually built.

Thank you for a puzzle that has survived this much honest work.

Yours, still solving,

**Trevor**

@deadbuglabz  ·  Deadbug Labs

Working notes, scripts and logs for every count in this letter are kept in the project record and are available to you on request. No private key is included in this letter, and none was found in preparing it.

## Postscript: the reply check, 6 December 2026

Checked at 8:55 p.m. CST on 6 December 2026. As of that check, @GemfinderOfX has **not** replied to the @deadbuglabz post: it stands at 0 replies, 0 reposts, 0 likes and 31 views.

Re-checked at 9:05 p.m. CST the same evening: still no reply - 0 replies, 0 reposts, 0 likes, 34 views. The @deadbuglabz post is status 2129742262250951086, posted 6 December at 6:58 p.m. CST.

The prize was re-verified at 9:12 p.m. CST: balance 2,020,760 sats (0.0202076 BTC), funded 5,081,908 sats, spent 3,061,148 sats, tx_count 4, unmoved since 28 November 2024.

The BINGO GIF was confirmed live by direct read of the author’s with_replies timeline at 8:55 p.m. and 9:05 p.m. CST: status 2126384850781475133, 27 November 2026, reply to solver1998, no text, Larry David BINGO GIF, 8 replies, 1 like, 994 views. Cloud browsers still return HTTP 403 on x.com; the device browser reads it fine.

The original 9vw04 announcement post was re-checked live at 11:09 p.m. CST on 6 December 2026 and is LIVE (39.8K views, 131 replies) — the 8:55 p.m. “This post is unavailable” reading was a thread-view artifact, so the @deadbuglabz reply is NOT orphaned. A second reply was posted at 10:30 p.m. CST under the author’s 5 December $pls post (status 2129795571020091838), also unanswered.

The author’s only puzzle-related activity since 27 November is the BINGO GIF reply to solver1998. He has not answered solver1998’s follow-ups of 28 November or 1 December, or anyone else in that thread. His other posts since 27 November - a 5 December meme-coin post, a 5 December Bitcoin post, a 5 December reply to Ansem, and a 30 November quote - are all non-puzzle.
