Track files are the main user-facing file format of the game. They are used to store the tracks that are playable in the game, as well as user-created tracks.

**All values are little endian unless stated otherwise.**
## File Header
The header is **32 bytes** long.
| Offset | Length | Example Bytes | [Data ID](# "An abstract ID to make parts of a file easier to discuss and refer to.") | Description |
|:-:|-|-|-|-|
| **0x00** | 12 bytes | `4C 45 47 4F 20 4D 4F 54 4F 00 00 00` | legoHeader | "LEGO MOTO" null terminated string with 2 bytes of null padding |
| **0x0C** | 4 bytes | `05 00 00 00` | trkVersion | Track file version as a 32-bit int. Crashes vanilla if not set to **5**. |
| **0x10** | 4 bytes | `28 00 01 00` | trkFilesize | Track filesize as a 32-bit int. |
| **0x14** | 4 bytes | `01 00 00 00` | [trkSize](#track-size) | Track size as a 32-bit int. Also determines what mode the map is available in. |
| **0x18** | 4 bytes | `02 00 00 00` | [trkTheme](#track-theme) | Track theme as a 32-bit int. |
| **0x1C** | 4 bytes | `00 00 00 00` | [trkTime](#track-time) | Track time of day as a 32-bit int. |

### Track Size
| Value | Mode |
|:-:|-|
| **0** | Multiplayer [small, 8x8] |
| **1** | Singleplayer [big, 16x16] |

### Track Theme
| Value | Theme |
|:-:|-|
| **0** | Jungle |
| **1** | Ice |
| **2** | Desert |
| **3** | City |

### Track Time
| Value | Time |
|:-:|-|
| **0** | Day |
| **1** | Night |