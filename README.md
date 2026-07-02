# Ninja Skills – TryHackMe Writeup

This repository contains my writeup for the **Ninja Skills** room on TryHackMe.

The room focuses on using Linux commands to locate files across the system and identify information such as group ownership, IP addresses, SHA1 hashes, line counts, numeric owner IDs, and file permissions.

[View the full PDF writeup](./ninja-skills-tryhackme-writeup.pdf)

## Commands Used

The following Linux commands were used during the investigation:

- `find` – locate the listed files across the machine
- `ls -la` – review file permissions, owners, and group ownership
- `grep` – search file contents for an IPv4 address
- `sha1sum` – calculate SHA1 hashes
- `wc -l` – count the number of lines in each file
- `stat` – identify numeric file owner IDs

## Final Answers

| Question | Answer |
|---|---|
| Files owned by the `best-group` group | `D8B3 v2Vb` |
| File containing an IP address | `oiMO` |
| File with SHA1 hash `9d54da7584015647ba052173b84d45e8007eba94` | `c4ZX` |
| File containing 230 lines | `bny0` |
| File owned by user ID `502` | `X1Uy` |
| File executable by everyone | `8V2L` |

## Note

Eleven of the twelve listed filenames were found during the file search. The only filename not returned by the search command was `bny0`. This was relevant when identifying the file associated with the 230-line question.

## Disclaimer

This writeup was created for educational and portfolio purposes only. All testing was performed in the relevant lab environment.

© 2026 Osman Dhaqane. All rights reserved.
