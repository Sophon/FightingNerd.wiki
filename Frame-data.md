## Frame data (`fd`)

This command is the **default** one. In other words, if no supported command is given, the bot assumes `fd`.

No `fd` and explicit `fd` are identical:

<img width="586" height="614" alt="CleanShot 2026-01-23 at 10 50 12" src="https://github.com/user-attachments/assets/6c615d96-7c80-47cd-92d0-6e19c8dfdcb6" />

<img width="587" height="608" alt="CleanShot 2026-01-23 at 10 50 54" src="https://github.com/user-attachments/assets/5bdf37a8-d7c7-4324-8ca9-62643e910f72" />


Frame data consists of two queries:

1. character name
2. move input / move name

### Character name
- must have <u>**no spaces**</u>
- if the character name has multiple words, use the game specific `alias` command
<img width="408" height="801" alt="CleanShot 2026-01-23 at 10 52 45" src="https://github.com/user-attachments/assets/48ea850a-ab79-49ef-88c9-942d39710c3f" />

- sometimes, multiple characters from different games share **the same name**:
   - output error displays which game the character match was in:
   
<img width="450" height="412" alt="CleanShot 2026-01-23 at 11 00 54" src="https://github.com/user-attachments/assets/c3e465ca-8494-478e-947d-712d20601460" />

   - or the match is the correct character in the wrong game:

<img width="368" height="611" alt="CleanShot 2026-01-23 at 11 04 37" src="https://github.com/user-attachments/assets/1a131130-0d3f-4494-a98b-c86c265d0b80" />


- for both cases, we can use the game-specific `fd` variant:

<img width="414" height="304" alt="CleanShot 2026-01-23 at 11 05 05" src="https://github.com/user-attachments/assets/53fec7d2-0289-4508-b338-76d72db2d354" />
<img width="496" height="667" alt="CleanShot 2026-01-23 at 11 06 09" src="https://github.com/user-attachments/assets/6c35a91b-3d34-4c3b-935c-03bd7a7d044f" />

### Move
- must have <u>**no spaces**</u>
- various games have various input conventions
   - some common conventions are: numpad, SNK, Tekken etc
<img width="528" height="598" alt="CleanShot 2026-01-23 at 10 56 08" src="https://github.com/user-attachments/assets/b422e570-3f9e-46d0-814b-c8dda22a532f" />
<img width="400" height="612" alt="CleanShot 2026-01-23 at 10 57 51" src="https://github.com/user-attachments/assets/11c46ba8-91b7-4b25-aa6c-be51cb8305c9" />
<img width="374" height="414" alt="CleanShot 2026-01-23 at 10 56 49" src="https://github.com/user-attachments/assets/35b0dd36-bb40-4146-abb6-f0435f845d7d" />

- it's also possible to use the move's name; but the name must match exactly
<img width="509" height="645" alt="CleanShot 2026-01-23 at 10 58 43" src="https://github.com/user-attachments/assets/e6d63a89-0712-4a2d-b04c-55526c0b4f6f" />

