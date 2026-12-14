# Bootleg RP web images

These are the pictures the plugins send to picture slots with `sendUIEffectImageURL`. Upload the whole `BootlegWebImages` folder to your web host and keep the folder names. A picture's address is then your host, the folder and the file name, for example:

`https://your-host/BootlegWebImages/police/ico_folder_r_36.png`

Each player's game downloads a picture once and keeps it.

| Folder | What the pictures are for |
|---|---|
| `blackjack` | The four suits for the cards and the four chip colours. See *Pictures the plugin sends* in that package's `PATHS.md`. |
| `holdem` | The same for Hold'em. The suits match blackjack's, but the chips are different files. |
| `housing` | `log_*` for the icon on each log and sale-history line (`_Icon`). `picker_door` and `picker_box` for the head of the door and storage picker. |
| `invoices` | `ico_fine` and `ico_bill`, with `_late` for overdue ones. Size 36 goes on the rows (`FI_Row_{i}_Icon`) and 46 on the open bill (`FI_D_Icon`). |
| `police` | Cases by colour (`ico_folder`, `_r`, `_a`, `_b`, `_g`), warrants (`ico_warn`, `ico_warn_r`), cars (`ico_car`, `ico_car_r` for a BOLO), properties (`ico_door`), fines and invoices (`ico_fine`, `ico_bill`, with `_r` for overdue), people (`wav` on duty, `wav_off` off duty), recent work (`ico_clock`), and the picker heads (`ico_book`, `ico_star`, `ico_home`, `ico_shield`). |
| `wheel` | The 78 white action drawings for the action wheel's slices. |

In the police pictures, the number at the end of a name is the slot size it was drawn for: 46 for the big pictures and pop-ups, 36 for list rows and 30 for small rows. Where a size is missing, send the next size up.

The staff panel and the other UIs have nothing to host, because their pictures are built into their prefabs.
