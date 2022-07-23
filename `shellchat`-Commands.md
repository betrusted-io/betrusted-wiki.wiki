This is a list of `shellchat` commands that are available in the stable `v0.9.9` Xous release.

### `accel`
| :warning:       | Subcommand + args          | Notes  |  
| ------------- |:-------------:| -----:|
|  | (no options)      |  returns x/y/z + ID |

### `backlight`
This command will be deprecated soon.
| :warning:       | Subcommand + args          | Notes  |  
| ------------- |:-------------:| -----:|
|  | `on`      |  backlight set to 100% |
|  | `off`      |  backlight set to 0% |
|  | `0`      |  backlight set to 0% |
|  | `1`      |  backlight set to 12.5% |
|  | `2`      |  backlight set to 37.6% |
|  | `3`      |  backlight set to 50% |
|  | `4`      |  backlight set to 76.5% |
|  | `5`      |  backlight set to 100% |

### `console`
| :warning:       | Subcommand + args          | Notes  |  
| ------------- |:-------------:| -----:|
|  | `kernel`      | direct kernel output to serial port |
|  | `log`      | direct logging output to serial port |
|  | `app`      | direct app output to serial port |

### `echo`
| :warning:       | Subcommand + args          | Notes  |  
| ------------- |:-------------:| -----:|
|  | (anything)      | repeats (anything), up to 1024 UTF-8 bytes |

### `ecup`
This command will be deprecated soon, as EC updates are automatic now.
| :warning:       | Subcommand + args          | Notes  |  
| ------------- |:-------------:| -----:|
| :x: | fw      | Update the firmware segment of the EC (do not use!) |
| :x: | gw      | Update the gateware segment of the EC (do not use!) |
| :x: | wf200      | Update the wf200 segment of the EC (do not use!) |
|  | auto      | Auto-update the EC |

### `jtag`
| :warning:       | Subcommand + args          | Notes  |  
| ------------- |:-------------:| -----:|
|  | `id`      | prints the JTAG ID code of the FPGA |
|  | `dna`      | prints the DNA of the FPGA |
|  | `efuse`      | prints the efuse (backup key) of the FPGA, if it is readable |
|  | `ir` `arg`     | sends `arg` to the JTAG `ir`. `arg` should be a binary number (e.g. `101101`) |
| :warning:  | `burn0`      | burns the "0" key to eFuse. Can lead to bricking your device. |

