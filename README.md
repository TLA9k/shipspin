# shipspin

**A low-poly, PS2-era anti-grav racer swaying in your terminal.**

It is a small software 3D renderer: about 730 lines of plain Python 3 with no extra packages. It builds the ship from
triangles, lights them, sorts them with a depth buffer and draws the result with coloured characters.

```text
                                  .:   |
                                   :*+ |||
                          .         *%#@|||#
                           :=*        ###@@@###
                            +#@@@@#=======#@@@###
                 -=          %%%@@00#=======##@@@###
                  *+|||     ===%%%O0000#======##@@@###
                   ##|||##=======%%OO0000O===  ########
                   ###@||###=======%%OOOOOO#     #######
                    ####@@@###========OO%%O%##        ###
                      ####@@@##=======%%%%%%%##
                       ####@@@###       %%#%%%%#
                         ####@@@###         ##%%
                           ####@####
                             ########
                               ######
                                   ##

```

In the terminal it is animated and in colour.

## Use it

You need Python 3 and a terminal with full colour support (kitty, foot, Alacritty, WezTerm or Konsole).

```bash
./shipspin                          # fullscreen, any key quits
./shipspin --inline 18 --seconds 3  # a 3 second greeting in 18 rows
./shipspin --still                  # one picture, then exit
./shipspin --full-spin              # spin all the way round
```

`shipgreet` shows the ship next to [fastfetch](https://github.com/fastfetch-cli/fastfetch) system info, as a greeting
when a terminal opens. Keep both files in the same folder.

## Details

- **Two ship models.** A detailed one for big windows, and a chunkier one that takes over when the ship is drawn small.
- **A texture per part.** Wings, canopy, rockets and fins use different characters, so they stay readable when tiny.
- **It never turns side-on by default.** From the side the shape became unreadable, so it sways between two good angles.
- **It cleans up after itself.** The cursor and terminal settings are restored when it stops, also after Ctrl+C.

Made by JT.
